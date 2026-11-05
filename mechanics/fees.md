---
description: Every Temporal fee as set in RiskConfig, who pays it, when the hub collects it, and where it ends up.
---

# Fee schedule

Each fee is a `RiskConfig` parameter, collected at the moment value changes hands. Fees are never baked into lender quotes, and no token emissions subsidise them.

## Current fees

| Fee | Paid by | Rate today | Parameter |
| --- | --- | --- | --- |
| Origination | Borrower | 0.25% on principal | `originationBps` = 25 |
| Interest share | Lender, out of interest | 10% of each interest payment | `interestShareBps` = 1000 |
| Refinance | Borrower | 0.10% on principal | `refinanceBps` = 10 |
| Liquidation penalty | Borrower, from auction proceeds | 3% of debt: 1 point to the keeper, 2 split between lenders and protocol | `penaltyBps` = 300 |
| Parked capital yield share | Lender | 5% of vault yield, inactive for now | `idleYieldShareBps` = 500 |

## When each fee is taken

* **Origination.** Comes off principal at disbursement and goes to the FeeVault in the same transaction.
* **Interest share.** Deducted from lender interest whenever interest is paid: on repayment, on a cleared rollover, or from interest a liquidation recovers. The rate in force at that moment applies.
* **Refinance.** Charged when a rollover auction clears and rolled into the new principal.
* **Penalty.** Paid from auction proceeds. The keeper point is paid first; the other two come after lender claims are covered.
* **Yield share.** Stored, but unused by any contract until a timelocked change enables it.

## Changing a fee

Fees can only change through `setFeeParams` or `setAuctionParams`, and both are timelocked. A queued batch carries a rationale hash, waits for the delay to pass, then executes and emits `ParamChanged`. Changes never apply to fees already collected. Origination and refinance are each one-time charges. The full procedure is on [How parameters change](../transparency/parameter-changes.md).

## Destination

Every fee goes from the hub to the `FeeVault` contract as a plain transfer. That money pays for audits, operations and the bug bounty. Only the owner of `RiskConfig` can withdraw: today that is the multisig, and later a governance module will make spending decisions.

## Order of magnitude

Assume 50M USDG outstanding on average, 30-day terms and 8% APR:

* Origination: 50M turns over 12 times a year, and 0.25% of that volume is roughly 1.5M USDG.
* Interest share: 10% of the 8% earned on 50M is roughly 0.4M USDG.

So about 1.9M USDG a year before liquidation income. [How Temporal earns](../resources/revenue.md) has the longer version.
