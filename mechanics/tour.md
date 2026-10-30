---
description: Who takes part in Temporal, which objects the hub tracks, and the route each loan travels from a signed request to repayment, rollover or auction.
---

# A walk through the system

Temporal has no lending pool. Lenders do not pour USDG into a common balance, and the price of credit does not come off a utilisation curve. What the protocol has instead is a public book where signed messages are posted, one hub contract that converts those messages into loans, and a handful of roles. Every action by every role lands on chain, and the public [Explorer](../guides/explorer.md) at `/platform/explorer` lets anyone look through it.

## What the hub keeps track of

The contracts deal in five kinds of object.

**Borrow request.** A signed statement from the borrower describing the loan they want. Relayers store it, targeted offers point to it by its hash, and the hub consumes that hash once the request is filled.

**Lend offer.** EIP-712 typed data of type `LendOffer`, signed by a lender. [Offers, requests and origination](offers-and-origination.md) goes through it field by field.

**Market.** The tuple `(collateralToken, loanToken, oracle, ltvConfig)`. No market can affect another. A given Stock Token may appear in several markets, each with its own loan asset and parameters, and trouble in one never leaks into the rest.

**Loan.** The record the hub creates at origination, made of one borrower, one collateral escrow and one or more slices.

**Slice.** One lender's share of a loan, held as a slice token. [Syndicates and lender slices](syndicates.md) explains how the shares are worked out.

## Roles

| Role     | Permission needed                                                                                                 | What they do                                                                                                                                                                            |
| -------- | ----------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Borrower | `BORROWER` in the `PermissionRegistry`                                                                            | Owns Stock Tokens. Signs borrow requests, sends the origination transaction, repays, adds collateral and opens rollovers.                                                                 |
| Lender   | `LENDER_PROFESSIONAL` for now, or `LENDER_RETAIL` where local rules allow it                                      | Signs standing or targeted offers, holds slice tokens and receives repayment in proportion to principal. Can opt into parked capital and into liquidation in kind.                       |
| Keeper   | `LIQUIDATOR` is required only to buy collateral at auction; opening an auction and every other keeper job need no role | Opens liquidation auctions, accepts rollover offers on behalf of lenders who delegate, sends margin alerts and moves parked capital between vault and wallet as needed. Earns a share of every penalty.           |
| Relayer  | `RELAYER` is required only to submit a transaction on someone else's behalf                                       | Keeps and serves signed offers, checks them against chain state and suggests fills. Open for anyone to run.                                                                             |

## From request to close

```mermaid
flowchart LR
  Bo[Borrower] -->|1 request signed| Book[(Relayer book)]
  Le[Lenders] -->|2 offers signed| Book
  Book -->|3 syndicate proposed| Bo
  Bo -->|4 originate with request, offers, signatures| Hub[CreditHub]
  Hub -->|role checks| Reg[PermissionRegistry]
  Hub -->|price, session, staleness| Grd[OracleGuard]
  Hub -->|lock collateral| Esc[(Collateral)]
  Hub -->|pull USDG| Le
  Hub -->|net principal| Bo
  Hub -->|mint| Sl[SliceNote tokens]
  Bo -->|5 repay, or openRefinance ahead of maturity| Hub
  Kp[Keeper] -->|6 startAuction when HF drops below 1.0| Auc[LiquidationAuction]
```

1. **Request.** The borrower signs a request listing the collateral token and amount, the principal, the APR ceiling, the term in days (7, 14, 30 or 90), and a fill deadline, known as the launch window: once it lapses, the request can no longer be filled.
2. **Offers.** Lenders reply with offers signed off chain. A targeted offer names one request. A standing offer names a token or a whole tier and waits for any request whose terms fit.
3. **Matching.** A relayer collects offers for the borrower until they cover the principal. A relayer holding the `RELAYER` role can also submit the origination transaction itself, carrying the borrower's request signature.
4. **Origination.** The rest is a single `originate` call. The hub verifies all signatures and roles, prices the collateral through the guard (applying a closed-market haircut when the session requires it), checks LTV against the tier ceiling, records every offer, pulls USDG from each lender, escrows the collateral and mints one slice token per fill.
5. **The term.** Starting in that block, interest accrues every second, and each slice earns the fixed APR chosen by its lender. The borrower may repay at any time, though interest for the minimum interest period is owed no matter how early the loan is closed. Before maturity the borrower may instead open a rollover auction, which on chain is a call to `openRefinance`.
6. **Liquidation.** Once the health factor drops below 1.0, anyone can call `startAuction` to put the collateral up for Dutch auction. Proceeds are distributed in a fixed sequence: the keeper takes its share of the penalty, lenders recover what they are owed, lenders then receive their own share of the penalty, the protocol takes its share, and whatever is left goes back to the borrower.

Each of these steps emits an event. The only thing kept off chain is the collection of unfilled offers, and that is public anyway: it consists of signed messages anyone can verify, and the indexer mirrors it.

## What the design guarantees

* The protocol never holds lender funds ahead of a match. USDG moves directly from lender to borrower inside the origination transaction.
* No loan opens without a usable price. The roadmap holds the one planned exception, negotiated Tier D loans, open only to professional lenders and with no automatic liquidation.
* Losses stay with the loan, and the slice, that produced them. Nothing is socialised across other loans.
* Repayment cannot be paused, and neither can the return of collateral once the debt is paid. No guardian and no governance key can block either.

## Where to read next

* [Loan states](loan-states.md) covers every status change and the flight log.
* [Health factor and auctions](health-and-auctions.md) goes into the health factor and the liquidation process.
* [The contract set](../architecture/contracts.md) explains each piece deployed on chain.
