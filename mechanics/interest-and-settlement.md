---
description: Per-second simple interest on each slice, the three-day minimum, and what a full or partial repayment does to each slice, the escrowed collateral and the protocol's cut.
---

# Interest, repayment and settlement

## Debt in two parts

A Temporal loan's debt is outstanding principal plus accrued interest, summed across every slice. `debtOf(loanId)` returns both figures brought up to the current second. It is a view call and changes no state. Rates are fixed when a slice is minted and never move after that: no utilisation curve, no compounding, no later adjustment by anyone. Slices with different APRs each accrue separately.

## The accrual formula

The `InterestMath` library computes simple interest:

```
interest = principal × aprBps × elapsed / (10_000 × 31_536_000)
```

`elapsed` counts seconds from the slice's `lastAccrual` stamp up to `block.timestamp`, using a 365-day year. All multiplications happen before the single division, so there is exactly one rounding step and it rounds down. Time is measured in seconds, never in blocks: Arbitrum-stack chains derive block numbers from L1, so they do not reflect local time.

## Minimum interest: three days

At mint, each slice records `minInterest`, the interest its APR would earn on its principal over the risk config's `minInterestPeriod` of 3 days. What the borrower owes on a slice is the larger of accrued interest and that minimum, less interest already settled. Repay on day one and the lender still collects three days. The point is to keep standing offers from becoming free intraday liquidity, and to pay lenders for leaving them up.

## `repay` handles both cases

Full and partial repayments use the same function, `repay(loanId, amount)`. The hub accrues every slice, adds up the total owed and clips `amount` to it, so overpaying cannot happen. Only the clipped amount is pulled from the caller in USDG. Interest is settled before principal.

A loan can be repaid while it is Active or Defaulted. In practice that means any time during the term, during the grace period after maturity, and after a failed rollover. It cannot be repaid while a rollover auction or a liquidation auction is running, or once the loan is closed. The full set of states is on [the loan states page](loan-states.md).

No pause touches `repay`. The guardian can stop new originations and liquidations; that is the extent of its switches.

### Full repayment, step by step

1. Interest is allocated to slices by their share of interest due, and principal by their share of outstanding principal.
2. Each lender receives principal and interest, less the protocol's 10% interest share, which is sent to the FeeVault.
3. Every slice token is burned and its slice record deleted.
4. The loan's status becomes Repaid and all escrowed collateral returns to the borrower.
5. The hub emits `LoanRepaid(loanId, interest, principal)`.

For a slice with the park flag on, the payout goes into the vault, not the lender's wallet. See [Capital parked between fills](parked-capital.md).

### Partial repayment

Paying less than the total still clears interest first and principal second, with the same slice allocation. Collateral stays in escrow. Debt goes down while collateral is unchanged, so LTV drops and the health factor rises. The event is `LoanPartiallyRepaid(loanId, interest, principal)`. After a health factor warning, this is one of the borrower's two fixes. The other is `addCollateral`.

## If the sequencer stops

When the sequencer halts or censors, a borrower can still reach the chain by posting `repay` to Arbitrum's delayed inbox on L1, where inclusion is forced after 24 hours. After the sequencer comes back, liquidations stay shut for one hour, and that window is what makes the route practical. More on the [sequencer outage page](../risk/sequencer.md).

## Worked example

A 20,000 USDG loan is funded by three slices. The borrower repays in full on day 30.

| Slice | APR | Principal | 30 days of interest |
| --- | --- | --- | --- |
| 1 | 8.50% | 5,000 | 34.93 |
| 2 | 8.90% | 10,000 | 73.15 |
| 3 | 9.00% | 5,000 | 36.99 |
| Total | | 20,000 | 145.07 |

The borrower pays 20,145.07 USDG. The FeeVault takes 10% of the interest, which is 14.51 USDG. Each lender receives principal plus 90% of their slice's interest: slice 2's lender gets 10,065.83, while slices 1 and 3 get 5,031.44 and 5,033.29. Collateral leaves escrow in that same transaction.
