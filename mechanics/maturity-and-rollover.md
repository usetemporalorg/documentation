---
description: "What happens at the end of a Temporal term: a rollover auction with a climbing rate, started by openRefinance, a 24-hour grace period, and default if no lender funds the roll."
---

# Maturity, grace and the rollover auction

A fixed term ends on a fixed date. In many lending designs, a borrower with a perfectly sound position can lose it on that date just because the cash is not ready. Temporal offers two outs: a rollover auction before maturity and a grace period after it. The rollover uses the Blend design and prices only one thing, the rate. No oracle, keeper judgment or governance vote is involved. If no lender will take the loan at any rate below the cap, the market has spoken and the loan heads to liquidation.

## Rolling over before maturity

### Opening the auction

The borrower calls `openRefinance(loanId)` on `RolloverMarket`. The hub verifies that the caller is the borrower, that `maturity` has not yet passed, and that the loan is Active. A loan already in its grace period cannot roll. Status flips to Refinancing and `RefinanceOpened` records the opening rate, the cap and the end time.

### The rate schedule

* Opening rate: the loan's blended APR, i.e. the principal-weighted average rate of its live slices.
* The rate then climbs in a straight line to the opening rate plus `capSpreadBps`. By default `RiskConfig` sets that spread at 400 basis points, reached over four hours.
* `currentRate(loanId)` returns the rate at any moment.

### Funding the roll

A lender funds part or all of a rollover with `accept(loanId, offer, signature)`, passing in a lend offer they have signed. The rate in that offer (`aprBps`) cannot exceed the live rate. The slice is booked at the current rate, not the offer's number, so lenders joining at different times hold different rates. The offer must also fit the loan:

* it is a lend offer;
* its collateral field names either this loan's collateral token or, as a wildcard, that token's tier sentinel address;
* its term and loan token equal the loan's;
* its `maxLtvBps` is not below the loan's current LTV;
* its `requestId` is zero or equals this loan's rollover key;
* its maker holds a lender role.

An acceptance fills the lesser of the offer's remaining capacity and the amount the auction still needs to reach target. USDG moves at acceptance, from the maker's wallet or, if the offer is park-flagged, from the parked vault. The auction contract holds it until the auction clears or unwinds.

Anyone may submit an acceptance. So a lender can sign at their minimum acceptable rate and let a keeper or relayer post it when the climbing rate gets there. Current lenders often roll their own slices this way.

### Clearing

`target(loanId)` equals principal, plus interest due at that moment, plus a refinance fee of 0.10% of principal. Interest keeps accruing, so the target creeps up during the window. Whichever `accept` call lifts accepted funds to the target clears the auction:

1. The auction calls `clearRefinance` on the hub, handing over the USDG.
2. Old slices are paid in full (principal plus interest, less the 10% share) and their slice tokens burned.
3. The borrower pays the refinance fee into the FeeVault. All fees are listed on the [fees page](fees.md).
4. A new term of the same length starts at the clearing block. Principal becomes the previous debt plus the fee; the borrower pays neither from their wallet.
5. Each acceptor is minted a new slice token at the rate they came in at.
6. The health factor is tested on the new principal. A result under 1.0 reverts everything with `Unhealthy`.

Collateral stays in escrow throughout. While the auction runs, the borrower can call `addCollateral` to lift the health factor before that final test. `repay` is unavailable until the auction clears or is withdrawn.

### Shortfall or cancellation

If the window ends under target, anyone can call `fail(loanId)`. All acceptors are refunded, the capacity they had used is restored on their offers, and the loan is marked Defaulted by the hub. A Defaulted loan can still be repaid or topped up, but its collateral is auctionable at any health factor.

Until it clears, the borrower can withdraw a rollover with `cancelRefinance(loanId)`, even with acceptances already in. Acceptors get their USDG back and the loan returns to Active on its original terms. A liquidation auction opening mid-rollover cancels the rollover the same way.

```mermaid
sequenceDiagram
  participant B as Borrower
  participant R as RolloverMarket
  participant D as CreditHub
  participant L0 as Outgoing lenders
  participant L1 as Incoming lenders

  B->>R: openRefinance(loanId)
  Note over R: rate rises from blended APR to cap across 4 h
  L1->>R: accept(loanId, offer, sig)
  R->>D: consumeOffer, auction holds the USDG
  Note over R: accepted >= debt + fee
  R->>D: clearRefinance(loanId, slices, term, fee)
  D-->>L0: principal + interest minus share, tokens burned
  D-->>L1: new slice tokens, new maturity
  Note over D: collateral stays in escrow throughout
```

## The 24-hour grace period

When `block.timestamp` passes `maturity`, a 24-hour grace period starts (`graceWindow` in `RiskConfig`). Within it:

* the borrower can still `repay` and recover the collateral;
* every slice keeps accruing at its own APR;
* a health factor under 1.0 still makes the loan liquidatable, the same as during the term.

When grace runs out on an unpaid loan, the loan is past grace. It stays Active, `isPastGrace(loanId)` on `LiquidationAuction` returns true, and anyone can open an auction on it whatever its health factor. Until someone does, the borrower can still repay. What follows is covered on the [liquidation auction page](health-and-auctions.md).

## Worked example

Take a 20,000 USDG loan three days from maturity, blended rate 8.825%. The borrower opens a rollover; its rate would reach 12.825% after four hours. About 35 minutes in, the rate is 9.4%. Two current lenders and one new lender accept and together cover a target of 20,150.56 USDG: 20,000 principal, 130.56 interest for 27 days, and the 20 USDG fee. Outgoing slices collect their 27 days of interest. Three new slice tokens are minted, carrying 20,150.56 in principal between them at 9.4% over a new 30-day term. Collateral never leaves escrow.
