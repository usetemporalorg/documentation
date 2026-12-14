---
description: The Temporal markets running on Robinhood Chain now, the ones whose first light is next, and the evidence each needs before it opens.
---

# Roadmap: markets and features to come

Temporal's first light was deliberately small: only the most liquid collateral, conservative LTVs, a public dollar cap on each token, plus a risk page anyone could read from day one. Every step after that is run as a separate mission. Every market below has its own first light. None of them opens before the previous stage has a repayment and liquidation record strong enough to justify the next move.

## Running now

| Area | Today |
| --- | --- |
| Collateral | Stock Tokens in two tiers: Tier A for mega-caps and indices, Tier B for large single-name caps. They back USDG loans on Robinhood Chain |
| Loan structure | Fixed rate; a fixed term of 7 to 90 days, offered as 7, 14, 30 or 90; loans funded by syndicates large or small |
| Offers | EIP-712 offers, standing or targeted, free to sign and free to cancel, on a public book you can view and export |
| Loan lifecycle | Adding collateral, repaying in full or in part, rolling over by auction before maturity, and Dutch auction liquidation with an in-kind option and a closed-market opt-out |
| Idle capital | Unmatched USDG may sit in a whitelisted Morpho vault by opt-in, and is withdrawn at origination exactly when needed |
| Risk controls | Per-token exposure caps, oracle move caps, pauses for corporate actions, session-aware haircuts, bounded floors when markets are closed, and a grace period after a sequencer outage |
| Who can take part | Professional lenders, and verified professional and business borrowers in eligible jurisdictions |
| Transparency | Open-source contracts and services; Telemetry, our public risk page with live readouts; oracle status; the governance log; and the Explorer, where any loan can be looked up |

## Next in line

The table lists markets and capabilities that are still closed, with the scope of each and the condition it waits on.

| Next first light | Scope | Gate |
| --- | --- | --- |
| Long-tail Tier C | All Stock Tokens with a live Chainlink feed, opened market by market, with lenders opting in token by token | A track record of auction outcomes and sufficient DEX depth in Tiers A and B |
| Negotiated Tier D loans | Professional-only bilateral loans on tokens with no live oracle, which can default only at maturity | Demand from professionals and a legal review per token |
| Tranched slices, senior and junior | Optional tranching inside a syndicate on the Centrifuge DROP/TIN pattern | Its own audit of the waterfall |
| Treasury and fund tokens | USDY, JTRSY and BUIDL-class funds bridged in and priced at NAV, each in an isolated market with LTVs from 85% to 92% | Issuer allowlisting of the escrow, plus bridge liquidity |
| Retail lenders | Turning on the `LENDER_RETAIL` role jurisdiction by jurisdiction | A licensing path in each one |
| Slice token secondary market | Eligible lenders trading slices among themselves on the platform | None further, since on-chain transfers already only go to eligible holders |
| Governance module | An on-chain module takes over parameter control from the foundation multisig, with the timelock kept and repayment still impossible to pause | Design review, then an audit |
| Additional settlement assets | USDC or USDe markets next to USDG | Confirmed bridged liquidity and a vault for parked capital |

## Raising a token's cap

Each collateral token has a dollar exposure cap. Raising one is a timelocked change like any other, and the governance log publishes the rationale with the evidence behind it: DEX depth, repayment history, and auction prices measured against the oracle. See the [tier and LTV tables](../collateral/tiers-and-ltv.md) and [the parameter change process](../transparency/parameter-changes.md).

## Building supply and demand

* **Lenders first.** Family offices, market makers and credit funds that already operate on Morpho and Robinhood Chain post standing offers on every Tier A and Tier B token, so borrowers never meet an empty book.
* **Borrowers.** Stock Token holders who want USDG without selling, beginning with native DEX traders on Robinhood Chain.
* **Reach.** A dApp listing in Robinhood Wallet, builder programmes run by Arbitrum and Chainlink, and joint marketing with Paxos around USDG.
