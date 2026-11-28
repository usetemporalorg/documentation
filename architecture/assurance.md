---
description: Testing of the Temporal contracts, the outside audits, public contests and bounty program that review them, protections that remain on in production, and the hard limits on governance keys.
---

# Security and verification

The model here comes from Morpho Blue. Make the part that can never change as small as possible. Prove its properties formally. Invite outside auditors and attackers to break it. Then let exposure grow no faster than the track record justifies.

## How the code is tested

| Layer | What it covers |
| --- | --- |
| Unit and integration | 139 Foundry tests split into nine suites (`Base`, `Invariants`, `Origination`, `Repayment`, `Reserve`, `LiquidationAuction`, `OracleGuard`, `RiskConfig`, `RolloverMarket`). Between them they hit every area: opening loans, paying them back, liquidating them, rolling them over, pricing, parked capital, and governance, every path and every revert included. The suite-by-suite breakdown is in [Build and deploy](build-and-deploy.md). |
| Invariants and fuzzing | A handler takes an open loan through random repayments, collateral additions and time jumps. After each step it checks four accounting rules. Loan principal must equal the sum of its slices. Exposure per collateral token must equal outstanding principal. The hub must hold at least as much collateral as its loans record. The hub must end every transaction holding zero loan token. Fuzz cases add three more claims: a partial repayment of any amount leaves the books consistent, any lender split can be fully repaid, and liquidation frees all of a loan's exposure. Targeted tests check that interest is monotonic, that nonces and partial fills are counted correctly, that the health factor responds properly to price, and that the auction price never drops below its floor. |
| Mutation testing | Deliberate bugs are planted in the source to confirm the tests notice them. |
| Fork tests | The suite also runs on a fork of Robinhood Chain wired to the real Chainlink feeds, real USDG and real Morpho vaults. |
| Formal specs | Proven for `CreditHub` and `QuoteBook`: no principal goes out without collateral in escrow, no collateral comes out while debt is owed, and no offer fills twice. |

Every change triggers the whole stack. A release gets tagged only after everything passes.

## Outside review

* Before any contract release goes live on Robinhood Chain it receives an **independent audit**, and a **public contest** follows each audit. Reports will be linked here as they are published.
* A **bug bounty** is live, scaled to how much value the protocol holds. Findings disclosed responsibly qualify from the day they arrive.
* A release does not ship with a high or critical issue still open.

## Limits on governance

| Promise | Why it holds |
| --- | --- |
| Governance cannot touch user funds | The multisig has no control over escrowed collateral, principal owed to lenders, or reserve vault balances. |
| The core is fixed | There is no proxy and no admin on `CreditHub`, `QuoteBook`, `SliceNote`, `LiquidationAuction` or `RolloverMarket`. New versions are new deployments. |
| Everything else waits on a timelock | All tunable values are in `RiskConfig`, which a multisig controls through a timelock. A change is queued with `schedule` and carries a hash of its published rationale. After the delay it runs via `execute` and emits `ParamChanged`. Batches left unexecuted for 14 days expire. After bootstrap, the delay has a permanent floor of one hour. |
| Pausing is limited | The guardian's single power is `setPaused`, which halts **originations and liquidations**. Lifting that pause is beyond the guardian's power. Nobody can pause repayment, collateral top-ups or the release of escrow once a loan is repaid. |
| Exposure is raised gradually | Every collateral token has a cap. Caps start low and go up as liquidations and repayments accumulate a history. |
| Builds are reproducible | The bytecode can be rebuilt by anyone, and each deployment's source is verified on Blockscout. |

[How parameters change](../transparency/parameter-changes.md) shows the timelock as a user experiences it.

## Threat model

| Risk | Defence |
| --- | --- |
| Forged or replayed offers | The EIP-712 domain is bound to the hub's address and to the chain ID; makers cancel via a nonce bitmap; fills are counted per offer hash, so capacity is never spent twice |
| A relayer acting in bad faith | The chain re-verifies each offer. Withholding is possible for a relayer; tampering is not |
| Manipulated prices | Chainlink feeds and streams go through overlapping session, staleness and pause checks plus a move cap, always for the exact token in escrow. More in [pricing and sessions](../risk/pricing.md) |
| Wrapped collateral, or collateral priced off a derived rate | Not accepted. A market only reads the feed of the token actually held in escrow |
| Weekend price gaps | Haircuts while markets are closed, bounded auction floors, and per-lender opt-outs |
| Sequencer downtime or censorship | A grace window once the sequencer is back, and every call reachable via the L1 delayed inbox. More in [the sequencer page](../risk/sequencer.md) |
| The reserve vault failing | Parking is opt-in, limited to one whitelisted vault, allowance-based, and covered by the audit. More in [parked capital](../mechanics/parked-capital.md) |
| Compromised governance keys | The timelock gives everyone time to respond. Moving funds or blocking a repayment is impossible with those keys |

## Disclosing a vulnerability

Write to security@usetemporal.org rather than filing a public issue. Responsible disclosures get a reply within one business day and qualify for the bounty.
