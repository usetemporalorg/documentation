---
description: How Temporal earns, what those fees come to on a sizeable book, and the charges it chooses not to levy.
---

# How Temporal makes money

## Things Temporal does not charge for

Starting with what is free makes the rest easier to follow.

* **Spreads.** The lender names a rate, the borrower accepts it, and settlement happens at that rate to the decimal. Nobody sits in the middle of a peer-to-peer match, so there is no margin for the protocol to take.
* **Order flow.** Signed offers sit in a public book that anyone can read or export in full, at no cost.
* **Data.** Both the indexer and the Explorer, where every Temporal loan is public, are open source and cost nothing to use.

Revenue is earned at four moments where the protocol is doing real work: opening a loan, settling interest, auctioning collateral and rolling a maturing loan into a new term.

## Fee summary

| Fee | Paid by | Starting rate |
| --- | --- | --- |
| Origination | Borrower | 0.25% of the principal |
| Interest share | Lender, deducted from the payout | 10% of the interest paid |
| Cut of the liquidation penalty | Defaulted borrower, through the penalty | The penalty is three points: two go to the protocol and lenders together, one to the keeper |
| Rollover | Borrower | 0.10% of the principal |
| Cut of parked-capital yield (roadmap) | Lender | 5% of yield |

The contract parameters behind each rate, and the exact settlement order, are on [Fees the protocol charges](../mechanics/fees.md).

## Who pays, and why

The rule is that a fee lands on the party who benefits from the work it pays for.

* **Borrowers** pay origination. The loan, and the liquidity that funds it, exist because they asked for them.
* **Lenders** pay the interest share. It moves in line with the return the market delivered and is deducted only at the point the lender is paid. Principal is never charged.
* **Borrowers** pay the rollover fee. A rollover auction removes the maturity cliff, and the borrower is the one protected by that.
* **Defaulted borrowers** pay the liquidation penalty. The three-way split rewards a fast keeper and makes lenders whole for the disruption.

## A worked example

Suppose the outstanding book averages 50M USDG, with a typical loan of 30 days and an average rate of 8% APR. With thirty-day terms, the whole book is replaced twelve times in a year.

| Line | Calculation | Annual income (USDG) |
| --- | --- | --- |
| Origination | 0.25% on 50M, turned over twelve times | about 1.5M |
| Interest share | 8% interest on 50M, of which 10% | about 0.4M |
| **Total, liquidations excluded** | | **about 1.9M** |

Liquidation penalties would come on top and are not counted here. Fixed costs (operations, the bug bounty and audits) are met once the outstanding book reaches somewhere between 30M and 40M USDG.

## $TEMPORAL

$TEMPORAL is Temporal's protocol token on Robinhood Chain; the website lists its contract address. Supply is capped at 1 billion and the contract has no mint function. The token runs alongside the fee model and does not stand in for it. No revenue on this page is paid out as token emissions, and none of it depends on emissions. Take the token away and the fees stay exactly as they are. Part of fee revenue funds buybacks of $TEMPORAL.

## Spending

Revenue covers day-to-day operations, the bug bounty and audits, with a portion set aside for $TEMPORAL buybacks. Once parameter control passes to the governance module, governance will decide how revenue is divided. For the legal entities see [Foundation and operating company](../compliance/entities.md); for the change process see [How parameters change](../transparency/parameter-changes.md).
