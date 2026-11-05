---
description: Why every Temporal loan is built from lender slices, what a slice token records, and how repayments, rollover money and auction proceeds are divided among them.
---

# Slices, slice tokens and multi-lender loans

Temporal has no separate "syndicated" product. A loan funded by one lender is a syndicate of one. A borrower's request gets filled by one offer or by several, each fill becomes its own slice, and each slice keeps the APR its lender set. Syndication is just how every loan is put together.

## What `originate` creates

Each fill produces a slice record plus one token minted from `SliceNote`. That contract is an ERC-721 collection called "Temporal Slice Note", symbol `TMSN`. Token id and slice id are the same number, and the `SliceCreated` event reports both. A lender whose two offers both land in the same request holds two separate slices.

### Fields on a slice

* Loan id. The collateral token and the loan token follow from it.
* Lender.
* Outstanding principal.
* The slice's own `aprBps`.
* Minimum interest, owed however early the loan closes.
* Interest booked to date, interest paid to date, and the last accrual timestamp.
* Three flag bits copied over from the offer: `parkIdle`, `selfLiquidate` and `noClosedMarketLiquidation`.

Each slice accrues at its own rate. Payouts from repayment, rollover and auction are all worked out slice by slice. Because repayment and liquidation iterate over every slice, the risk config caps a loan at 32 slices; without a cap, a syndicate could outgrow what a single block can process.

## Moving a slice to a new holder

You can transfer a slice token as long as the recipient clears the `PermissionRegistry` lender check. On transfer, the token contract tells the hub, the hub points all later payouts at the new holder, and `SliceTransferred` is emitted. That one rule lets positions trade hands while eligibility stays intact.

## Why every loan works this way

* **Small tickets add up.** Twenty lenders at 10,000 USDG apiece can together supply 200,000 USDG secured by tokenised NVDA.
* **No single balance sheet sets the limit.** Borrowing capacity comes from the offers on the book.
* **Each lender owns their own risk.** There is no pool and no shared bad-debt fund on Temporal. Price a slice at 8.5% and you hold that slice: its interest, any shortfall on it, and nothing beyond it.

## How money is divided

Call the slice principals \(P_1\) to \(P_n\), and their sum \(P\).

* Slice \(i\) accrues interest linearly, second by second, and never less than one minimum interest period's worth:

  ```
  elapsed × apr_i × P_i / 365 days
  ```

* A repayment pays interest first and principal second. Interest is allocated by what each slice is owed in interest; principal is allocated by each slice's remaining principal. So when a partial payment \(R\) comes in, slice \(i\) loses \(P_i / P \times R\) of principal. Lenders receive principal plus interest, less the protocol's interest share.
* On a cleared rollover, incoming funds repay the outgoing slices in full and those slices are retired. The new lenders get new slices.
* Auction proceeds follow a fixed order. The keeper takes its penalty share first. Lender claims come next, followed by the lender portion of the penalty and then the protocol portion. Whatever remains, together with unsold collateral, returns to the borrower. Inside the lender tranche, each slice is paid in proportion to the principal and interest it is owed, measured against total debt, so no slice can collect more than its claim plus its piece of the penalty. A shortfall stays with the slices that suffered it.

The borrower's effective rate is the principal-weighted average of the slice rates.

## Full fill or no loan

Origination is atomic. Offers must sum to exactly the requested amount. Too little reverts with `UnderFilled`; an offer past full coverage reverts with `OverFilled`. If the book is too thin, nothing gets written and the borrower can request a smaller amount or wait for more offers. Adding slices to a live loan is on the roadmap.

## Worked example: one call, twenty lenders

A borrower wants 200,000 USDG and pledges 2,500 NVDA tokens, worth about 441,000 USDG, for an LTV of 45.4%. The relayer gathers twenty standing offers, each for 10,000 USDG, priced between 8.2% and 9.0%. In a single `originate` call the 2,500 NVDA go into escrow, 10,000 USDG is collected from each lender (out of the Morpho vault where a lender has parked capital), and twenty slice tokens are minted. Net of the origination fee, 199,500 USDG reaches the borrower.

Assume a blended rate of 8.6%. Paying everything back after 30 days costs roughly 1,414 USDG of interest. It is allocated across the twenty slices by principal and each slice's APR, and the protocol keeps a 10% share of interest.

## On the roadmap: tranched syndicates

The next protocol release adds tranches inside a syndicate, based on Centrifuge's DROP/TIN structure. Junior slices take auction shortfalls first and are paid a higher rate in return; senior slices are repaid ahead of them. Lenders pick per offer, so anyone who stays out sees nothing change. The new waterfall gets its own audit before release.
