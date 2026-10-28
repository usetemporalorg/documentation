---
description: Every term the docs and the platform rely on, defined once and grouped by which part of the system it describes.
---

# Glossary

Standard finance vocabulary keeps its usual meaning throughout. The platform also coins five labels for particular screens and records, and those sit in the final section, after the mechanics. When a term maps to a contract, that contract is named in the entry.

## Matching borrowers and lenders

| Term | Meaning |
| --- | --- |
| **Borrow request** | What a borrower asks for, posted on-chain or handed to a relayer. It names the collateral token and amount, how much principal is wanted, the APR ceiling, how long the loan lasts, and a launch window. |
| **Offer** | Terms one party is willing to accept, signed as EIP-712 data. Lenders produce lend offers; on the borrower's side the borrow request plays this role. Placing or withdrawing an offer is free. |
| **Standing offer** | A lend offer that is not bound to a particular request. It rests against one collateral token or a whole tier, much like a limit order resting on a book. |
| **Targeted offer** | A lend offer aimed at a single borrow request and no other. |
| **Origination** | The single transaction in which CreditHub matches offers to a request, takes the collateral into escrow, mints slice tokens and moves each lender's principal to the borrower. Any page that says settlement is referring to this step. |
| **Market** | The boundary that contains risk: one collateral token paired with one loan token, valued by that token's oracle and capped by its tier's LTV settings. Whatever happens in one market stays there. |

## Lenders, slices and helpers

| Term | Meaning |
| --- | --- |
| **Syndicate** | All the lenders whose offers together filled one borrow request, each holding a pro-rata slice. |
| **Slice** | One lender's portion of a loan, embodied in a slice token. |
| **Slice token** | An ERC-721 that the SliceNote contract mints for each slice at origination, in the "Temporal Slice Note" collection under the symbol `TMSN`. It stores the start time, APR and principal, and it represents the slice's entitlement to the collateral. Transfers are allowed only to addresses the permission registry knows as lenders. |
| **Parked capital** | Also called idle capital: approved USDG belonging to a lender that has not yet been matched to any request. If the lender opts in, ReserveAdapter deposits it into a Morpho Blue vault on the whitelist until it is needed. |
| **Keeper** | A bot that anyone can operate without permission. Keepers open auctions, send alerts, bid in rollovers and move parked capital around. |

## Prices, sessions and health

| Term | Meaning |
| --- | --- |
| **LTV** | Loan-to-value, which is principal over collateral value at the oracle price. |
| **Max LTV** | The ceiling on LTV for a loan being originated, configured per tier and per session. |
| **Liquidation LTV** | Once a loan's LTV goes past this level, it can be liquidated. |
| **Health factor (HF)** | Computed in the contracts as `value × liqLtv / debt`: collateral value times liquidation LTV, over debt. The platform alerts the borrower when it falls under 1.10, and any address can begin a liquidation once it falls under 1.00. |
| **Session** | What the oracle says about the underlying equity market, which is one of closed, extended hours or regular hours. |
| **Closed-market haircut** | A cut to the effective LTV limits that is in force whenever the Chainlink feed shows the market closed or the price stale. |

## Ending a loan

| Term | Meaning |
| --- | --- |
| **Grace window** | 24 hours following maturity in which the borrower can still repay. A loan is treated as defaulted only after this window ends. |
| **Rollover auction** | How a loan moves into a new term. Approaching maturity, the rate on offer climbs in a straight line from the current rate toward a cap. Whichever lenders accept first become the new holders, and the outgoing lenders are paid back. RolloverMarket runs it, and it is opened by calling `openRefinance`. |
| **Dutch auction** | How collateral from an unhealthy or defaulted loan is sold. The price opens above the oracle quote and falls in a straight line to a floor; the first buyer willing to pay the current price gets the collateral. LiquidationAuction runs it. |

## Assets, chain and governance

| Term | Meaning |
| --- | --- |
| **Stock Token** | An ERC-20 issued by Robinhood Assets (Jersey) Ltd. In legal terms it is a tokenized debt security, backed one to one by shares held in US custody. |
| **`uiMultiplier()`** | An ERC-8056 view giving the number of shares behind one Stock Token. Splits and reinvested dividends show up through it. |
| **`oraclePaused()`** | A flag raised around corporate actions, readable from the token itself or from a wrapper over its Chainlink feed. While it is raised, the token can back no new borrows and cannot be liquidated. |
| **USDG** | Paxos Global Dollar, the single currency in which loans are both denominated and settled. |
| **RiskConfig** | The timelocked contract that stores all adjustable parameters, emitting an event for every change. |
| **Sequencer Uptime Feed** | Chainlink's feed telling contracts whether the L2 sequencer is running. Temporal checks it so that liquidations hold off for a grace period after an outage. |
| **Delayed inbox** | A contract of the Arbitrum stack, deployed on L1, that forces inclusion of a transaction once 24 hours have passed if the sequencer is down or censoring. |

## Eligibility

| Term | Meaning |
| --- | --- |
| **Permission registry** | PermissionRegistry verifies roles backed by attestations wherever eligibility matters: at origination, when a rollover offer is accepted, and when a slice token is transferred. |
| **Attestation** | An on-chain record from an approved KYC provider, modelled on Ethereum Attestation Service attestations, stating that a wallet satisfies a role's requirements. It carries an expiry date and a jurisdiction class and holds no personally identifying data. |

## Platform names

Five of the platform's screens and records carry names of their own. You will see them in the platform's menus and page headings and across these docs.

| Term | Meaning |
| --- | --- |
| **Explorer** | Found at `/platform/explorer`, this public view lists every loan and needs no sign-in. The [Explorer guide](../guides/explorer.md) walks through it. |
| **Telemetry** | The public risk page and the live data on it: protocol-wide statistics, how exposure is concentrated across collateral tokens, and the parameters in force right now. |
| **Flight log** | One loan's history of events, from origination through collateral top-ups, repayments and rollover auctions to a liquidation if one happens. Every entry links to its transaction on Blockscout. |
| **Launch window** | The deadline for filling a borrow request. Once it has passed, no offer can fill the request. |
| **First light** | The moment the platform opened to the public, and from then on the public opening of each new market. |
