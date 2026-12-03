---
description: Robinhood Chain has one sequencer ordering its transactions. Here is how that sequencer can fail and the four safeguards that let Temporal users repay, add collateral and cancel offers through every failure.
---

# Sequencer outages

When the chain underneath a loan goes quiet, borrowers and lenders still need control of it. Robinhood Chain runs on Arbitrum Nitro as a rollup, and Robinhood is the operator of its only sequencer, a normal arrangement for an L2 today. The ways that arrangement can break are well known, and Temporal is built to carry on through each one.

## What can go wrong

| Failure | Effect on users |
| --- | --- |
| The sequencer is down | No transaction reaches the L2 until it returns, even though stocks go on trading. |
| The sequencer censors | Particular transactions, a repayment for example, never get included. |
| L1 finality is slow | Withdrawals to Ethereum take the standard 7 days. L2 loans are unaffected. |
| The chain's configuration changes | A new DA mode, a different validator set, or enabling Timeboost or BoLD could shift the ordering and finality assumptions Temporal depends on. |

## Safeguard 1: an hour of grace after recovery

`OracleGuard` consumes Chainlink's L2 Sequencer Uptime Feed, set with `setSequencerFeed`. A reading of 1 means down and 0 means up, and `startedAt` marks when the current state began. After the sequencer recovers, quotes carry the `sequencerGrace` flag for `sequencerGrace` seconds, which is one hour in the deployed loan parameters. No auction can open and no loan can originate in that hour, because a price nobody could trade against during the outage is not a fair basis for liquidation. Borrowers use the hour to add collateral or repay. A sequencer that is still down also counts as grace, as does an uptime round with no usable start time. A broken feed therefore errs towards blocking liquidations, not permitting them.

## Safeguard 2: forced inclusion through the delayed inbox

On Ethereum, Arbitrum runs a delayed inbox through which all state-changing functions can be reached. When the sequencer has left such a transaction out for 24 hours, anyone can force it in. In practice:

* a borrower's `repay` cannot be blocked by a censoring sequencer,
* a lender can always invalidate an offer nonce via `cancel` or `cancelWord`, regardless of the sequencer,
* a borrower who sees an outage coming can send `addCollateral` through L1 in advance.

Combined with the grace window, that is a path users can actually depend on rather than a theoretical fallback.

## Safeguard 3: timestamps rather than block numbers

On Arbitrum-stack chains `block.number` gives an L1-derived number, not the L2's own block height. Interest accrual, expiry and auction timing are therefore all driven by `block.timestamp`, and nothing reads `block.number`. Should a real L2 block height ever be required, `ArbSys.arbBlockNumber()` would supply it. No contract calls it today.

## Safeguard 4: tight calldata

The L1 data portion of a transaction's cost depends on how well its calldata compresses. Temporal packs its offer structs tightly, and 64-byte compact signatures are accepted whenever the signer can produce them. An `originate` that bundles twenty offers stays cheap as a result.

## Watching the chain's configuration

Two settings on Robinhood Chain matter here: Timeboost (an express lane for ordering) and BoLD (permissionless validation). They influence which liquidator reaches an auction first and how fast a force-included transaction becomes final. Temporal monitors both. If Timeboost goes live, Temporal will review the auction design to check that the express lane cannot be used as a routine way to front-run keepers, and any resulting change will go into the governance log. Current chain values are on [Network parameters](../chain/parameters.md).
