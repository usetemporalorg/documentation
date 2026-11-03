---
description: The six statuses a loan can hold in the hub, the calls that move it between them, and the events that make up its flight log.
---

# The life of a loan, status by status

The hub stores a `LoanStatus` for every loan. `None` just means no such loan exists. Beyond that there are six possible values: `Active`, `Refinancing`, `Defaulted`, `Liquidating`, `Settled` and `Repaid`, and a loan is always in exactly one of them. Every move from one status to another happens in one transaction and is announced by one event, so a loan's full history can be rebuilt from the chain with nothing else. The Explorer presents that history as the flight log: the loan's events in order, each with a Blockscout link.

## Before there is a loan

An unfilled borrow request is nothing but a signed message sitting in the relayer book, and no collateral has moved and the chain holds no record of it. There are two ways for it to die before turning into a loan:

* The launch window (the fill deadline) passes. From then on `originate` rejects it with `RequestExpired`, and offers that target its hash no longer have anything to fill.
* The borrower calls `cancelRequest`. This marks the digest as used, so no relayer can submit the request later, and emits `RequestCancelled`.

A fill marks the very same digest as used, which is why a request can never produce more than one loan.

## Status diagram

```mermaid
stateDiagram-v2
  [*] --> Active : originate() opens the loan
  Active --> Active : partial repay(), addCollateral()
  Active --> Repaid : repay() pays off all debt
  Active --> Refinancing : openRefinance() before maturity
  Refinancing --> Active : target reached, clearRefinance() installs the new syndicate
  Refinancing --> Active : borrower withdraws, cancelRefinance()
  Refinancing --> Defaulted : window ends short of target, fail()
  Defaulted --> Defaulted : partial repay(), addCollateral()
  Defaulted --> Repaid : repay() pays off all debt
  Active --> Liquidating : startAuction(), HF under 1.0 or past maturity plus grace
  Refinancing --> Liquidating : startAuction(), after the rollover is cancelled
  Defaulted --> Liquidating : startAuction(), no health check
  Liquidating --> Liquidating : buy(), restart()
  Liquidating --> Settled : target reached or escrow empty, finalizeLiquidation()
  Repaid --> [*]
  Settled --> [*]
```

## What each status means

| Status        | Repayable?        | Situation                                                                                                                                                                         |
| ------------- | ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Active`      | Yes               | Collateral is escrowed, the principal is with the borrower, and every slice accrues interest. A loan stays here for its entire term, through the 24-hour grace window after maturity, and for however long it takes after that for an auction to begin. |
| `Refinancing` | No                | A rollover auction is running. Current slices keep accruing until new lenders fund the target or the borrower withdraws.                                                          |
| `Defaulted`   | Yes               | A rollover window closed short of its target, and everyone who had accepted was refunded. The one difference from `Active` is that a liquidation auction may begin whatever the health factor. |
| `Liquidating` | No                | A Dutch auction is selling the collateral, or the auction is paused until it restarts from a fresh quote.                                                                         |
| `Settled`     | Closed            | The auction has ended and the hub has distributed the waterfall: keeper share first, then lender claims, then both penalty shares, and lastly any surplus and leftover collateral to the borrower. |
| `Repaid`      | Closed            | The debt is fully cleared, collateral has gone back to the borrower, and every slice token has been burned.                                                                       |

### Grace has no status of its own

Hitting maturity changes nothing in storage. For 24 hours after `maturity` the loan is still `Active` and can still be repaid. After that, `startAuction` accepts it without checking health, just as it would a `Defaulted` loan.

## Three endings for one loan

```mermaid
sequenceDiagram
  participant Bo as Borrower
  participant Le as Lenders
  participant Rel as Relayer
  participant Hub as CreditHub
  participant Reg as PermissionRegistry
  participant Grd as OracleGuard
  participant Kp as Keeper
  participant LA as LiquidationAuction
  participant RM as RolloverMarket

  Bo->>Rel: signs request: 20,000 USDG against 250 NVDA, 9.00% max, 30 days
  Le->>Rel: sign offers: 5,000 at 8.50%, 10,000 at 8.90%, 5,000 at 9.00%
  Rel-->>Bo: syndicate that fills the request
  Bo->>Hub: originate(request, borrowerSignature, offers, signatures)
  Hub->>Reg: requireRole(borrower, BORROWER), requireLender(each maker)
  Hub->>Grd: refresh(NVDA) for price, session, staleness
  Hub->>Hub: check offers and LTV, record fills, pull USDG, escrow 250 NVDA, mint 3 slices
  Hub-->>Bo: 20,000 USDG less origination fee
  alt Repaid
    Bo->>Hub: repay(loanId, amount)
    Hub-->>Le: per slice, principal and interest net of protocol share
    Hub-->>Bo: collateral returned from escrow
  else Health factor under 1.0
    Kp->>LA: startAuction(loanId)
    LA->>LA: price falls from 3% above quote to the floor over 45 minutes
    LA->>Hub: finalizeLiquidation(loanId, proceeds, keeper)
    Hub-->>Le: amounts owed and lenders' penalty share
    Hub-->>Bo: surplus and any unsold collateral
  else Rolled before maturity
    Bo->>RM: openRefinance(loanId)
    RM->>Hub: clearRefinance once acceptances cover debt plus fee
  end
```

## The calls behind each move

**`originate`** is the sole way to create a loan, and it is all or nothing. If a single offer fails to verify, if any lender's USDG does not arrive, or if the collateral does not reach escrow, the entire call reverts. [Offers, requests and origination](offers-and-origination.md) lists each check in order.

**`repay`** may come from any address while the loan is `Active` or `Defaulted`. Payments go to interest before principal and are divided pro rata across slices. A minimum interest period of 3 days applies, and that interest is owed even when the loan closes sooner. When a payment clears all remaining debt, the loan moves to `Repaid`. The numbers are worked through in [Interest, repayment and settlement](interest-and-settlement.md).

**`addCollateral`** is also callable by anyone, in every status that allows repayment and during a running rollover too, so a borrower can shore up the health factor ahead of time. It is the expected response to a warning alert, which is sent when the health factor falls under 1.10. The hub emits `CollateralAdded`.

**`openRefinance`** lives on `RolloverMarket`. The borrower alone may call it, and only while the loan is `Active` and maturity has not arrived. [Maturity, grace and rollover](maturity-and-rollover.md) describes the auction.

**`startAuction`** lives on `LiquidationAuction`. Anyone may call it, and whoever does becomes the keeper. Eligible loans are those whose HF has slipped below 1.0, those that are `Defaulted`, and `Active` loans past maturity plus the grace window. If the stock market is closed at the time of the call, it first carves out any slices whose lenders opted out of closed-market liquidation into a fresh `Active` loan and reports this with `LoanSplit`. [Health factor and auctions](health-and-auctions.md) covers the sale itself.

## Reading the flight log

All loan events carry the loan id. By phase:

* creation and ownership: `LoanOriginated`, `SliceCreated`, `SliceTransferred`
* collateral and repayment: `CollateralAdded`, `LoanPartiallyRepaid`, `LoanRepaid`
* rollover: `RefinanceStarted`, `RefinanceCleared`, `RefinanceCancelled`, `LoanDefaulted`
* liquidation: `LiquidationStarted`, `LoanSplit`, `InKindLiquidation`, `LiquidationFinalized`

Keepers and indexers follow loans from these events alone, with no need to query contract storage. The Explorer turns them into the flight log, one row each, every row linked to its Blockscout transaction. [The contract set](../architecture/contracts.md) documents each event's parameters.
