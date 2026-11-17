---
description: How a collateral tier sets three limits on every loan, the current values for Tiers A to D, and what it takes for a token to change tier.
---

# Collateral tiers and LTV limits

Every token Temporal accepts belongs to a tier, and that tier hands each loan three numbers. One is the borrowing ceiling at origination. Another is the LTV at which the loan becomes eligible for a liquidation auction. The third is the haircut that lowers both while the underlying market is shut. Tier placement depends on two inputs only, liquidity depth and oracle quality. A stock's ticker, its issuer's brand and its popularity have no bearing.

## Current settings

| Tier | Max LTV, market open | Liquidation LTV | Closed-market haircut | Contract tier id |
| --- | --- | --- | --- | --- |
| A | 55% | 70% | 10 pts | 1 |
| B | 45% | 60% | 10 pts | 2 |
| C | 30% | 45% | 15 pts | 3 |
| D | Negotiated with the lender; 25% or lower is our recommendation | None. Default can only happen at maturity | Not applicable | Not configured |

| Tier | Which tokens | Comments |
| --- | --- | --- |
| A | The SPY and QQQ index products alongside the mega-caps NVDA, AAPL and MSFT | No pools on Robinhood Chain run deeper |
| B | Large-cap single names, about the hundred most liquid on DEXs | |
| C | Every other token that has a live Chainlink feed | Each lender opts in per token |
| D | Tokens with no live oracle, for instance private-company tokens where they are still offered (such as ones tied to OpenAI or SpaceX) | No automatic liquidation. On the roadmap and open only to professional lenders |

{% hint style="info" %}
The numbers above come straight from `RiskConfig.tierConfig` and are the ones in force. Changing them requires the timelock, a published rationale and a new line in the governance log. The steps are on [Changing parameters](../transparency/parameter-changes.md).
{% endhint %}

`RiskConfig` refuses any tier whose max LTV exceeds its liquidation LTV, whose liquidation LTV exceeds 100 percent, or whose haircut is larger than its max LTV. A haircut therefore can never push a limit under zero.

## What each number does

**Max LTV** caps a new loan. The hub expresses requested principal over collateral value in basis points and reverts with `LtvTooHigh` if the result is above the ceiling. Each lend offer also carries a `maxLtvBps` of its own, and it fills only requests at or under that figure. A lender can ask for less leverage than the tier permits. A lender can never get more.

**Liquidation LTV** is where the health factor hits 1.0. The distance from max LTV up to this point is the room a borrower has, first until a warning goes out and then until an auction can begin. [Health factor and liquidation auctions](../mechanics/health-and-auctions.md) explains the sequence.

**The closed-market haircut** is subtracted from both limits above whenever the price is out of date or comes from a session where the market was shut. Take a Tier A loan opened at 55% late on a Friday. Over the weekend it can be liquidated at 60%, down from 70%. New loans work the same way, so Tier A borrowing tops out at 45% while the market is shut. While the market is trading, an out-of-date price is not haircut at all; it blocks origination outright. [How Temporal prices collateral](../risk/pricing.md) has the complete rules.

## Caps on total exposure

A tier governs leverage within one loan. A cap governs how big a single token can get across the book. `TokenConfig.exposureCap` sets the maximum principal outstanding against one collateral token summed over every loan, and a request that would breach it reverts with `ExposureCapExceeded`. Caps start small. They are sized against the DEX depth a token has actually shown and the way its past auctions cleared, and they grow as the liquidation history lengthens. For every token, Telemetry shows the cap next to the portion already in use.

## Changing a token's tier

A token's tier is one field in its `TokenConfig` inside `RiskConfig`. A review looks at:

* the stability of the token's DEX depth on chain over time,
* the Chainlink feed: how often it updates, whether the token is covered by Data Streams, and its deviation threshold,
* how near past auctions cleared to the oracle price,
* corporate actions and other issuer events.

New loans pick up the new tier the moment the batch is executed. Open loans hold on to their rate and term. The liquidation threshold is a different matter. The hub reads the token's current tier each time it computes a health factor, so a lower threshold reaches open loans as soon as the change lands. The timelock delay is the notice period. Demotions are announced in public ahead of time, which gives borrowers room to top up collateral.

## Tier D: lending with no price feed

Tier D covers tokens with no live feed, which in practice means tokens linked to private companies. A loan against one is a bilateral arrangement between professionals. Without a price there is nothing to trigger a liquidation, so there is no automatic one. Recovery happens only at maturity: once the grace window ends with the loan still unpaid, the collateral goes to the lenders. Tier D sits on the roadmap, is limited to `LENDER_PROFESSIONAL`, and will get full documentation when its market opens.
