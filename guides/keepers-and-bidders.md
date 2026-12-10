---
description: What the reference keeper does, how collateral auctions are triggered and bought, and the limits the contracts place on each participant.
---

# Keepers, liquidators and auction bidders

Temporal's auctions have no privileged operator. Anyone can run the open-source tooling to trigger auctions, buy collateral, submit rollover acceptances that lenders have delegated, and alert borrowers. Rewards for all of this are paid on-chain by the contracts themselves.

## Who does what

| Participant | Work | Paid with |
| --- | --- | --- |
| Keeper | Triggers `startAuction` on loans that qualify, sends alerts, and submits rollover acceptances for lenders who handed that task over | About 1 point of the 3 percent penalty, for being the one to trigger |
| Liquidator | Buys auctioned collateral at the Dutch auction price | The gap between fair value and purchase price |
| Arbitrageur | Picks up auctioned collateral and hedges or sells it elsewhere | The same gap |

Anyone may trigger. Ending up with the collateral, by buying it or by receiving it in kind, needs the `LIQUIDATOR` attestation.

## Reference keeper

There is a reference keeper written in TypeScript. Give it one private key; it holds no other state. It pulls data from the public indexer, sends its own transactions, and loops through the following:

1. Subscribe to the indexer's loan stream.
2. Work out every active loan's health factor with `OracleGuard.quote()` for the current session.
3. If a loan drops under 1.10, fire the borrower's registered alerts.
4. If it drops under 1.00, or the loan is in Defaulted, send `startAuction(loanId)`, provided the quote reports `sequencerGrace` as false.
5. For each lender who delegated acceptance, monitor open rollover auctions, and when the climbing rate meets a lender's limit, submit the acceptance that lender pre-signed.

Run as many copies as you want. Whichever `startAuction` gets included first counts as the keeper and collects the share.

## Buying in an auction

1. Watch for `AuctionStarted`.
2. Query `currentPrice(loanId)`. It opens at 1.03 times the oracle price and falls in a straight line to the floor across roughly 45 minutes. In the regular session the floor sits at 0.70 times the oracle price. Should the window end without the target being reached, the price holds at the floor until someone buys or the schedule resets off a fresh quote.
3. Get the latest Chainlink Data Streams report covering the token being sold.
4. Call `buy(loanId, collateralAmount, streamReport)`. The contract checks the report and reverts when stream and feed are further apart than the permitted tolerance. You can buy part of the lot. The auction closes once proceeds reach the target or the escrow is empty.

When the market is closed, the floor has a lower bound of 0.85 times oracle, and slices flagged `noClosedMarketLiquidation` are carved out into their own loan before any auction begins.

## Ordering

The Robinhood Chain sequencer processes transactions first come, first served. If Timeboost is switched on in future, paying for the express lane might decide whose `startAuction` or `buy` gets in first. If that happens, the auction design will be revisited and any resulting change published. More on this in [When the sequencer stops](../risk/sequencer.md).

## Limits on keepers

A keeper has no way to:

* liquidate a healthy loan, since `startAuction` reverts unless the on-chain conditions hold,
* choose the price, because the curve and floor are `RiskConfig` parameters,
* do anything in the grace period after a sequencer outage,
* receive collateral without the eligibility attestation,
* open or buy into an auction while the guardian has paused liquidations.
