---
description: How OracleGuard converts Chainlink data into the one price the hub and the liquidation auction use, after classifying the trading session and checking for staleness, pauses and outsized moves.
---

# How Temporal prices collateral

Neither the hub nor the liquidation auction talks to Chainlink directly. Both ask `OracleGuard`. The guard reads the feed, decides which session the market is in, runs its checks, and returns a quote with flags set. Staleness and pauses do not make a quote revert; they show up as flags, and the caller decides how to react.

## Where prices come from

| Input | Delivery | Used for |
| --- | --- | --- |
| Chainlink **Data Feeds**, 24/5 | Push. An update lands on chain when the heartbeat or deviation threshold is reached. | Health factor, warnings, and LTV at origination. |
| Chainlink **Data Streams**, RWA schema v11 | Pull. The auction buyer submits a signed report, which the stream adapter verifies on chain through the VerifierProxy. The report includes `marketStatus`. | The price at which a liquidation auction settles. |
| The **Sequencer Uptime Feed** from Chainlink | Push. | The post-outage grace window, covered on [Sequencer outages](sequencer.md). |
| ERC-8056 `uiMultiplier()` | Read directly from the Stock Token contract. | Share-based accounting and the Explorer display. Chainlink's answer already includes the multiplier, so `OracleGuard` only passes it along for reference and never applies it. |

Running Feeds and Streams side by side gives a free cross-check. If a stream report and the feed disagree beyond the tolerance, which the deployment sets at 2%, the report is rejected and the auction purchase reverts.

## What a quote contains

`quote(collateralToken)` returns the price in loan-token units together with the session, `updatedAt`, `paused`, `stale`, `sequencerGrace` and the ERC-8056 multiplier. `refresh` returns the same quote and additionally writes a move-cap checkpoint. Per token, `feedConfig` exposes the configuration, `checkpoint` exposes the pause flag along with the newest checkpoint, and `hasStream` tells you whether a Data Streams adapter is attached. The Explorer and Telemetry both show these values live for each token.

## Trading sessions

Regular exchange hours come to about 32 a week, a little more with extended hours, and for the remainder the market is closed. `OracleGuard` labels each quote **regular**, **extended** or **closed**. With a market-status source configured, the label follows Chainlink's status codes: 5 is closed, 2 is extended, any other code is regular. Without one, the guard falls back to a fixed schedule. Weekends count as closed. On weekdays, regular runs from 14:30 to 21:00 UTC, and extended starts at 09:00 and ends at 01:00 the following day. A schedule cannot know about exchange holidays, so every production token gets a status source.

Each session has its own staleness limit. In the deployment:

| Session | Oldest acceptable price | What applies |
| --- | --- | --- |
| Regular | 1 hour | Tier LTVs unchanged. |
| Extended | 2 hours | Tier LTVs unchanged. |
| Closed | 4 days | The tier's closed-market haircut is taken off both max LTV and liquidation LTV. |

The haircut exists because Monday's open can be a long way from Friday's close. Liquidation LTV drops too, so a loan that looks safe on Friday afternoon needs extra headroom for the weekend. The platform warns borrowers near the threshold before the market closes, not after it reopens.

## The checks, one by one

| Condition | Outcome |
| --- | --- |
| The answer is zero or negative, the timestamp is zero or in the future, or rescaling leaves a price of zero | `quote` reverts. |
| During a regular or extended session, `updatedAt` has aged past the staleness limit | No origination, and no auction can open. The health factor applies the closed-market haircut. |
| During a closed session, `updatedAt` has aged past the staleness limit | Expected. Origination proceeds with the haircut, the health factor applies it as well, and the auction floor uses the closed-session ratio. |
| `refresh` finds a move beyond the 25% cap relative to any checkpoint recorded in the past hour | The market is paused. Origination and new auctions stop until governance has reviewed it and called `resume`. Repayment needs no price and continues. |
| `oraclePaused()` on the token returns true, or governance has called `pause` | The market stays paused while the flag is set. A token raising it usually means a corporate action is under way. Origination and liquidation stop; repayment does not. |
| A stream report is outside tolerance relative to the feed, or older than the session's staleness limit | The auction purchase reverts. |

## The escrowed token is the only thing priced

A market's configuration names the feed for precisely the token that sits in escrow. Wrappers, vault shares and token-to-token exchange rates are never price sources. The rule answers the July 2026 wGOOGLx incident at Edel Finance. In that case the underlying's oracle was correct, but a wrapper's rate had been pumped 78 times and taken as collateral value. [Precedents and the rules they produced](precedents.md) covers what happened.

## Changing a feed's configuration

`configureFeed` sets, for one collateral token: the feed, the loan token, three staleness limits (one for each session), the move cap and its window, the stream-report tolerance, and optionally sources for market status, pause, multiplier and stream. The owner of `RiskConfig` is the only caller allowed, and each call emits `FeedConfigured`. Feed changes are logged in the governance log with their rationale, the same as any other risk parameter.
