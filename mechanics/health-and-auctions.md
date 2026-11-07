---
description: The health factor on a Temporal loan, the falling-price collateral sale run by LiquidationAuction, and the special rules for closed markets and sequencer outages.
---

# Health factor and liquidation

## Measuring health

`healthFactor(loanId)` on the hub returns:

```
HF = collateralValue × liquidationLtvBps / 10_000 / debt
```

* `collateralValue`: escrowed tokens times the `OracleGuard` price, in USDG.
* `liquidationLtvBps`: the tier's liquidation LTV, which is separate from the max LTV used at origination. When the quote is stale or came from a closed session, the closed-market haircut is subtracted from it.
* `debt`: principal plus interest due across all slices, to the second.

Two thresholds matter:

| Level | Below | What happens |
| --- | --- | --- |
| Warning | 1.10 | Keepers and the platform notify the borrower. A top-up or a partial repayment raises the number. |
| Liquidation | 1.00 | `startAuction(loanId)` becomes callable by anyone. |

A low health factor is one route to auction; there are two others that ignore health entirely. A Defaulted loan (its rollover auction failed) can be auctioned, and so can a loan still Active after both maturity and its 24-hour grace window have passed.

## Opening an auction

`startAuction` is permissionless, and the caller is recorded as keeper. In order, it:

1. pulls a fresh price through `OracleGuard`, which writes a move-cap checkpoint;
2. checks that the loan qualifies for auction;
3. sets the loan to Liquidating and cancels any live rollover;
4. in a closed session, separates out the slices whose lenders opted out;
5. settles in-kind slices;
6. if no collateral is left to sell, finalizes with zero proceeds; otherwise stores the price schedule and emits `AuctionStarted`.

It reverts when the token is paused, when the sequencer grace period is still running, when the feed is stale during market hours, or when liquidations are paused.

## The descending price

| Setting | Price effect | Role |
| --- | --- | --- |
| `startPremiumBps` = 300 | quote × 1.03 | Opening price |
| `floorBpsRegular` = 7000 | quote × 0.70 | Floor during regular or extended hours |
| `floorBpsClosed` = 8500 | quote × 0.85 | Floor during a market closure |
| `duration` | 45 minutes, linear decline | Auction window |
| `penaltyBps` = 300 | debt plus a 3% penalty | Proceeds target |

`currentPrice(loanId)` drops across the window to the floor and holds there until someone buys or the auction restarts.

### Buying collateral

`buy(loanId, collateralAmount, streamReport)` is restricted to the LIQUIDATOR role. The buyer sends USDG to the hub and takes collateral out of escrow at the current price, in one purchase or many. Two limits clip every purchase: the collateral still in escrow, and the cost of whatever is left of the target. An auction can therefore never raise more than debt plus penalty. Tokens with a Data Streams adapter need a signed report attached to the call, and the sale only executes once the guard has checked it. The price paid still comes from the schedule, and the schedule always comes from Chainlink Data Feeds. Once proceeds hit the target or escrow is empty, the hub finalizes the auction.

### Repricing a stalled auction

When the window runs out short of target, any caller can use `restart(loanId)`. It rebuilds the whole schedule (opening price, floor, target, window) from a fresh quote. Anything already raised is kept, and the original keeper keeps the keeper share. Pausing liquidations stops `buy` and `restart` as well as new auctions. After an unpause, a restart sets a new schedule, so nobody can buy at prices set before the pause.

### Auction, not AMM

Pooled lenders usually liquidate by swapping through AMM pools. For individual Stock Tokens those pools are shallow, and dumping collateral into one would move the price well past what the penalty covers. A quoted price that steps down lets anyone with an opinion on fair value bid: the loan's own lenders, Robinhood's authorised participants, DEX arbitrageurs, and liquidity providers on Uniswap or Morpho.

## The penalty and the payout waterfall

The penalty is 3% of debt (`penaltyBps` = 300). The keeper gets one third of it, one point, through `keeperShareBps` = 3334. `lenderPenaltyShareBps` = 5000 divides the other two points evenly between lenders and protocol.

`finalizeLiquidation` distributes proceeds in this order, each step capped at what is left:

1. keeper: one point;
2. lenders: principal and interest claims, split by each slice's share of debt;
3. lenders: one penalty point;
4. protocol: one penalty point;
5. borrower: any remainder.

The 10% interest share is charged only on interest the auction actually brings in. The FeeVault receives it alongside the protocol's penalty point. Any collateral nobody bought is handed back to the borrower. Settled is always the final status, whether or not lenders were made whole. Shortfall is borne by slices pro rata to size, and, when roadmap tranching ships, by junior slices first. No other loan is touched. `LiquidationFinalized` closes the record.

## Settling in kind

When the lender's offer set `selfLiquidate`, the slice is paid in collateral, not sale proceeds, at the checkpointed quote. `settleInKind` turns the slice's full claim, principal and interest, into tokens at that price. The amount is capped at the slice's principal-weighted share of escrow, so the collateral behind the other slices is safe. No interest share applies. Anything above the cap is written off when the slice closes, and the slice exits before the sale begins. This is for lenders who prefer to end up holding the stock.

## Closed-market rules

Equity markets shut overnight and over weekends, and Monday can open a long way from Friday's close. Three rules apply whenever the session is flagged closed, and also whenever the feed's `updatedAt` exceeds the staleness limit for the session:

* **Haircut.** Each tier has a reduction of 10 to 15 points, applied to the liquidation LTV inside the health factor and to the origination ceiling.
* **Higher floor.** Auctions can still start, but the floor is lifted to 0.85 × quote in place of 0.70, so a weekend sale cannot be predatory.
* **Lender opt-out.** Slices whose lenders set `noClosedMarketLiquidation` are kept out of auctions begun during a closure. Those slices, with collateral matching their principal weight, move into a newly created Active loan for the same borrower, keeping the original dates. The auction then sells only what backs the remaining slices. If every slice opted out, the auction has no collateral to offer, so `startAuction` reverts with `NoClosedMarketLiquidation` until the market reopens.

## Sequencer recovery

`OracleGuard` watches Chainlink's L2 Sequencer Uptime Feed. For one hour after the sequencer recovers (`sequencerGrace`), neither originations nor auctions can start. Borrowers get that hour to add collateral, directly or via transactions they queued through the L1 delayed inbox during the outage. Full detail is on the [sequencer outage page](../risk/sequencer.md).

## Prices the guard refuses

Nothing above runs on a price `OracleGuard` rejects. It refuses:

* any answer at or below zero;
* an `updatedAt` past the current session's staleness limit;
* a move greater than 25% between checkpoints, which halts the market pending manual review;
* any token whose issuer contract reports `oraclePaused()` as true, meaning a corporate action is in progress.

The [pricing page](../risk/pricing.md) goes deeper on each check.

## Worked example

A Tier A loan (liquidation LTV 70%) has 250 NVDA in escrow against debt, interest included, of 20,000 USDG.

| NVDA price | Collateral value | HF | State |
| --- | --- | --- | --- |
| 176.40 | 44,100 | 1.54 | healthy |
| 125.00 | 31,250 | 1.09 | warning |
| 114.00 | 28,500 | 0.9975 | auctionable |

The keeper opens the auction at 117.42 (114 × 1.03). Target is 20,600 and floor is 79.80. A liquidator bids on all 250 tokens once the price reaches 113.00. The bid is trimmed to target, so they pay 20,600 USDG for 182.30 NVDA. On close the keeper receives about 200 USDG, the slices 20,000, lenders about 200 more as their penalty point, and roughly 200 goes to the FeeVault. The 67.70 unsold NVDA return to the borrower.

Suppose the valuation happens on a Saturday instead. With a 10-point haircut the liquidation LTV drops to 60%. Keeping HF above 1.0 now needs 33,333 of collateral value, the auction trigger moves up to NVDA at 133.33, and the floor sits at 113.33.
