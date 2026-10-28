---
description: Eight constraints that each contract, service and screen in Temporal has to satisfy before it ships, with the reasoning behind each.
---

# Eight rules that shape Temporal

Temporal does not try to be novel for its own sake. It borrows the parts of on-chain lending that have survived real money and skips the parts that have not. From Morpho Blue it takes isolated markets, freedom to use any oracle and a core kept as small as possible. From Blend and the NFTfi family it takes offers signed off-chain and settled on-chain, and from Blend specifically it takes the auction that carries a loan into its next term. Everything is held to the eight rules below. When a proposed change conflicts with one of them, the change goes and the rule remains.

## 1. Everything is visible

Each state change emits an event. Anyone with the signed messages can rebuild the offer book, so that is public too. Four views are open without signing in: the loan registry, known on the platform as the Explorer; Telemetry, the risk page with live protocol-wide figures and the parameters currently set; the oracle status page; and the log of governance actions. Source code for the contracts, the relayer, the indexer and the keeper bots is public, and every build can be reproduced. [What you can check](../transparency/what-you-can-check.md) lists every one of these commitments.

## 2. Whoever picks the risk carries it

Each lender's slice stands on its own. Every pairing of a collateral asset with a loan asset is its own market configuration. If an asset turns out weak, a borrower turns out poor or a lender misjudges a loan, the loss stays with the party who chose that exposure. Bad debt lands on the lender who priced that loan and on no one else.

## 3. Overcollateralised, and held in escrow

Collateral must pass four tests. It must be liquid, it must have an oracle price, it must be issued on this chain, and it must be held by the escrow contract. Anything that fails is not accepted, so there are no uncollateralised loans and no off-chain collateral. A failed loan is resolved by a liquidation auction that any address can trigger. Recovery never goes through a court.

## 4. Value the actual token

Only the token in escrow gets a price. The protocol does not price wrappers, derived exchange rates or proxy assets. In July 2026, Edel Finance was drained after an attacker inflated a wrapper's exchange rate to 78 times its underlying, even though the oracle's prices stayed correct throughout. This rule on its own would have stopped that attack.

## 5. No custody before a match

An unmatched signed offer is nothing more than a message. Funds move only at origination, through an approval each party has already granted the hub. Temporal never holds a lender's unmatched capital. A lender who wants idle funds to earn can put them in a whitelisted Morpho vault under an allowance of their own choosing.

## 6. Agreed rates, fixed terms

The protocol has no utilisation curve. The borrower sets a rate ceiling, each lender sets a rate floor, and the contract creates a loan in the overlap. Terms are fixed and run from 7 to 90 days. At the end of a term, a rollover auction picks up the loan. Lenders know precisely when they get their money back, and borrowers are never suddenly repriced.

## 7. Small, frozen core; adjustable perimeter

Every loan originates in CreditHub, a single minimal contract modelled on Morpho Blue that cannot be upgraded. Anything that needs tuning lives elsewhere. RiskConfig, a separate contract under a timelocked multisig, holds the LTV tiers, haircuts, fee rates, approved attestation issuers and whitelisted vaults, and emits an event whenever one changes. The same governance owner sets, on OracleGuard, which price feed every token uses and how stale it may get. Two things can never be paused: making a repayment, and getting collateral back after repaying.

## 8. Built for Robinhood Chain specifically

Robinhood Chain runs on one sequencer. It prices equities 24/5 and reports market status along with the price. Nothing in its Stock Tokens restricts who can receive them. Temporal adapts to all three. After a sequencer outage it waits out a grace period, and it supports forced inclusion through L1. Session-based haircuts kick in whenever trading in the underlying has stopped. And because no allowlist exists at the token level, it enforces eligibility at its own boundary.
