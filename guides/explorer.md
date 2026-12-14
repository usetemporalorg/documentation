---
description: "How to read the Explorer, Temporal's public loan record, and the views beside it: Telemetry, oracles, the book and governance."
---

# Reading the Explorer

Go to `/platform/explorer`. There is no sign-in and no wallet prompt. Every loan Temporal has originated is in there, and every event on every loan points to the on-chain transaction behind it. If you want to test the transparency commitments rather than take them on trust, this is the place.

## The top line

Four figures sit at the head of the page:

* total originated, with a loan count,
* outstanding principal, with the number of active loans,
* participants, broken down into lenders and borrowers,
* bad debt, with the number of liquidations.

## The loan table

"All loans" lists everything. Filter by status: active, refinancing, liquidating, repaid, settled or defaulted. Columns cover the borrower address as it appears on-chain, principal, collateral, health factor, blended APR, number of slices, maturity and status.

Select a row to see the full loan:

* collateral expressed as token units and also as shares (the conversion uses the ERC-8056 multiplier),
* oracle price when the loan opened, next to the price now,
* principal, blended APR, interest accrued so far, term and maturity,
* health factor and the running session, and also what the health factor would be under the closed-market haircut,
* **Syndicate**: one line per slice, giving the lender address, principal, APR and any flags set (in-kind, no-closed, idle),
* **Flight log**: the loan's history in order, from origination through any top-ups, partial repayments, rollover auctions and liquidation, each entry linked to Blockscout.

## Telemetry

Where a loan record zooms in on one position, Telemetry zooms out to the book as a whole and reports its risk:

* LTV spread across all active loans.
* Per-token concentration, and how exposed the book is in total to the issuer of the Stock Tokens. The "Exposure by collateral" panel charts each token's outstanding principal against its exposure cap.
* A bad debt ledger, which should sit at zero.
* Each liquidation, with the auction's realised price shown next to the oracle price at the time.
* Rollover outcomes: clearing rate and how long each one ran.

## Oracles

Per token: the live Chainlink price and session, `updatedAt` and its staleness measured against the bound, the `uiMultiplier()` reading, whether `oraclePaused()` is set, sequencer uptime, plus any active market pause with its reason.

## Book

A copy of the open requests and standing offers held by the relayer. You can export the whole thing.

## Governance

A list of every `RiskConfig` proposal and execution. Each entry names the parameter, the value before and after, the reason given, when the timelock started and when the change went live. Current values appear in the "In force" panel: terms on offer, origination fee, interest share, refinance fee, grace window, minimum interest period, penalty, auction start and floor, the refinancing cap, the chain, and the `CreditHub` address.

## Under the hood

It is a Next.js front-end over the public indexer, and both codebases are open. There is no private database behind any figure. Everything is computed from signed messages and chain events, so an independent indexer and explorer would arrive at identical numbers.

## The point of it

People can trust a lending market only as far as they can verify it from outside. Lenders can go through past liquidations before they post an offer. Borrowers can look at what others really paid. And anyone can compare the live parameters with the published ones. The full list of commitments is on [What anyone can check](../transparency/what-you-can-check.md).
