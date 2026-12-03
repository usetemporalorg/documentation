---
description: Temporal's material risks ranked by severity, the control that answers each, the limits the protocol sets on itself, and where its protections end.
---

# Risk register

Temporal makes two commitments. To lenders: the collateral behind a loan is worth more than the debt. To borrowers: if a liquidation happens, it follows published rules and nothing else. Each mechanism in the protocol serves one of those two commitments, and the register below records what could undermine them. The largest items each get a page of their own: [pricing](pricing.md), [the sequencer](sequencer.md), [the issuer](issuer.md), and the [earlier failures](precedents.md) that shaped the design.

## Limits Temporal sets on itself

The scope is deliberately tight. Currently:

* Collateral must be a Tier A or Tier B token.
* Each token has a published dollar cap on outstanding principal, and every cap starts small.
* Lending is restricted to professionals. Borrowing is restricted to verified businesses and verified professionals.
* Anyone can open Telemetry, the public risk page. It shows the LTV distribution, exposure concentration by token, bad debt (the target is zero) and each individual liquidation with its clearing price next to the oracle price at the time.

A cap goes up only after repayments and liquidations have produced a track record that supports it. Data first, growth second.

## The register

| Risk | Severity | Control |
| --- | --- | --- |
| Exposure to the issuer of Stock Tokens, a Jersey company whose debt instrument carries freeze rights | High | Tier LTVs include a discount for it. Deployed bytecode is inspected for freeze roles before a market opens. Telemetry shows proof of reserve where a feed exists. Every token has its own concentration cap. More on [the issuer page](issuer.md). |
| Prices gapping over a weekend (Friday close to Monday open) or any other closed session | High | Session-dependent haircuts, a bounded auction floor while the market is shut, the option for lenders to opt out, and conservative tier LTVs. More on [the pricing page](pricing.md). |
| Shallow DEX liquidity in a particular stock | High | Collateral is sold through a Dutch auction instead of being dumped into a DEX pool, and lenders can choose to receive it in kind. Caps are sized to the on-chain depth actually observed. |
| A regulator reclassifying what lenders hold in some jurisdiction | High | Lending is limited to professionals. Restricted regions are geo-fenced on the website. The eligibility module is swappable, so tighter rules can be applied without a redeploy. See [Where eligibility is enforced](../compliance/boundary.md). |
| The single sequencer stopping or censoring | Medium | Grace time keyed to the uptime feed, and the ability to reach every function through Arbitrum's delayed inbox on Ethereum. More on [the sequencer page](sequencer.md). |
| An oracle failing or being manipulated | Medium | Chainlink Feeds checked against Streams, a staleness limit for each session, a move cap that pauses the market, `oraclePaused` halting it, and prices taken only for the escrowed token, never for a wrapper. |
| A bug in the contracts | Medium | A small, formally verified immutable core, two audits plus a public contest, a bug bounty, and caps raised in stages. See [Assurance](../architecture/assurance.md). |
| Too few lenders and a thin book | Medium | Standing offers, yield on idle funds, and professional lenders recruited before each market opens. |
| The chain's activity shifting towards memecoins rather than RWAs | Medium | Concentrate on the Stock Token and RWA holders already on the chain (more than $100M in value), and grow alongside Robinhood's tokenisation roadmap. |
| Pooled lending protocols beginning to take individual stocks as collateral | Low to Medium | Fixed terms, isolated positions, long-tail coverage and syndication are structural, and a pool cannot copy them. Temporal integrates with pooled markets rather than fighting them directly. |

## Where protection stops

Temporal is as direct about its limits as about its safeguards.

* A lender who misprices a slice loses on that slice. The market is working as designed when that happens.
* A borrower who disregards warnings is liquidated at whatever the auction clears. That can be under the oracle price, and when the market is closed it often is.
* An issuer failure can cause real losses. Conservative LTVs shrink them; they do not remove them.
* Tier D, planned for tokens without a live feed, has no liquidation of any kind. Recovery there depends on the borrower paying back or the lender claiming the collateral at maturity.

## Changing a risk parameter

Risk parameters cover tier LTVs, closed-market haircuts, staleness limits per session, move caps, the shape of the auction curve, the split of the liquidation penalty, per-token caps, and the oracle and vault whitelists. All of them go through one process:

1. Someone drafts the proposal, writes down why, and backtests it on historical prices where the data exists.
2. It sits in public for the whole timelock period.
3. It is executed on chain, which emits an event.
4. It is added to the public governance log.

[How parameters change](../transparency/parameter-changes.md) sets out the complete procedure.
