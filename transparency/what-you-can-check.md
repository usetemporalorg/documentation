---
description: Eight things about Temporal you can confirm from public data alone, and which contract or service backs each one.
---

# What anyone can check

Temporal's first commitment is solvency. The second is that you should never have to believe the first without proof. Every figure the platform shows can be rebuilt by an outsider from public data, and contracts and open services enforce that, not a policy document.

Two pages make it concrete. The Explorer at /platform/explorer is Temporal's public view of every loan. Telemetry, the public risk page, carries live statistics, concentration and the parameters now in force.

## Eight commitments

| # | Commitment | What you see | Enforced by |
| --- | --- | --- | --- |
| 1 | Each state change emits an event | Originations, repayments, rollovers, auction openings and settlements, and parameter changes all produce events, each linked from the Explorer to the matching Blockscout transaction | Every write to `CreditHub`, `LiquidationAuction`, `RolloverMarket` or `RiskConfig` emits an event; the indexer and Explorer publish those events |
| 2 | The loan book is public | For every live loan: collateral, LTV, rate, term, health, syndicate size, and what the oracle price was when it opened | Loan and slice records in `CreditHub`, passed to the Explorer by the indexer |
| 3 | Risk statistics are public | Protocol-wide LTV distribution, concentration per issuer and per token, a ledger of bad debt that should read zero, and every liquidation's realised price next to the oracle price | Telemetry, computed by the indexer from on-chain events |
| 4 | Oracle and reserve data are visible | Per token: live Chainlink price, session, staleness, multiplier and pause flag, with issuer reserves where a feed exists | `OracleGuard.quote()` and the issuer's proof-of-reserve feed |
| 5 | Parameter changes are logged before they apply | Every proposal and execution appears in the log, with its reasoning, ahead of taking effect | `RiskConfig`: `OperationScheduled` carries the rationale hash, and execution emits `ParamChanged` |
| 6 | The code is public | Keeper bots, indexer, relayer and contracts, all with reproducible builds | Public repositories under permissive licences, bytecode verified on Blockscout |
| 7 | Order flow is public | Run your own relayer and you see identical offers; you can also export the complete off-chain book | Every offer is an EIP-712 signature scoped to the `QuoteBook` domain; the relayer exports the book |
| 8 | Nothing is held before a match | Funds move only at origination, and neither repayment nor the withdrawal that follows can be paused by anyone | `CreditHub.originate` pulls funds via Permit2 or an existing approval; there is no pause switch on `repay` or on escrow release |

## Two inputs, nothing else

On-chain events and signed offers are the entire input. An outsider holding just those two can recompute every number on Telemetry and the Explorer. No private database sits behind either page. Should Temporal Labs vanish overnight, pointing the open-source indexer at the chain would reproduce both pages exactly.

## What stays private

Only two things are hidden:

* The personal data behind an attestation, which stays with the KYC provider and never goes on-chain.
* Who actually controls a wallet. You see addresses and nothing more.

All other loan details are public by design.

## Periodic risk reports

Next on the transparency roadmap, alongside the live pages, is a regular risk report. Each report will walk through incidents, parameter changes, liquidations, open exposure and how auctions fared against oracle prices, with every item linked to its on-chain evidence.
