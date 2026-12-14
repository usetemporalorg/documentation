---
description: The path a Temporal parameter change takes through the RiskConfig timelock, what governance can set, and what it can never touch.
---

# How parameters change

Temporal's core contracts are not upgradeable. Governance can only change values held in `RiskConfig`, and every such change goes through the same four stages: it is announced, it waits out a delay, it is executed and it is logged. The one thing that skips this path is the guardian's pause.

## Scope of governance

| Governance can change | Governance can never touch |
| --- | --- |
| Tier LTVs, haircuts, exposure caps | Core contract code (no replacement, no upgrade) |
| Oracle adapters, staleness bounds, move caps | Lender principal and escrowed collateral |
| Rollover settings and auction curves | Repayment, or collateral release after repayment, by pausing either |
| Fee rates | The terms of any loan already open |
| Whitelisted vaults and approved attestation issuers | $TEMPORAL supply, which is fixed with no minting |
| An emergency stop on new originations and liquidations | Anything before the timelock delay has run out |

## Step by step

1. **Write it up.** The proposal describes the change and why it is needed, backed by backtests or by Telemetry data from the public risk page.
2. **Queue it publicly.** The owner multisig calls `schedule(calls, salt, rationale)`, where `rationale` is the hash of the published write-up. `OperationScheduled` records the batch, its earliest execution time and that hash. The log shows the value now in force, the value proposed and the reasoning.
3. **Wait.** After bootstrap, the delay is never shorter than one hour, and it always runs to the end so affected users can read the change and act. A queued batch can be dropped with `cancel`.
4. **Execute.** When the delay is up, the multisig gets a 14 day grace period to call `execute(calls, salt)`. Every setter then fires `ParamChanged(key, subject, value)`: which setting, what it applies to (an address, a token or a tier), plus the new value, ABI-encoded.
5. **Record it.** The governance log on the Explorer keeps the proposal, its rationale and the executing transaction for good.

A batch left unexecuted past its grace period lapses and must be queued again.

## What happens to open loans

* Origination and rollover fees are charged at whatever rate applies when they fall due. A later change never reaches back to a fee already paid.
* The interest share is read from `RiskConfig` at payout time, so a new rate applies to every payout after execution.
* If a tier is demoted, open loans switch to the new liquidation LTV only after a grace period, published together with the demotion. Borrowers get time to adjust.
* Oracle adapter changes take effect straight away, because they exist to fix things.

## The guardian's pause

`setPaused` is the guardian's sole power. It halts liquidations and new originations and emits `EmergencyPause`. Repayments and top-ups carry on regardless. Lifting the pause is reserved to the owner. It exists for oracle incidents, freshly discovered vulnerabilities and chain-level events, and every use is followed by a logged rationale and an incident note.

## Bootstrap and who owns `RiskConfig`

At deployment `RiskConfig` runs in bootstrap mode, letting the owner set values directly while the system is assembled. `finishBootstrap()` ends that mode, and it cannot be reopened.

The owner is a timelocked multisig held by the foundation, with signers drawn from the team and from independent parties. Ownership moves in two steps, `transferOwnership` followed by `acceptOwnership`. Further along the roadmap, the multisig hands parameter control to a governance module. The public rationale and the timelock both carry over to it; the module has no route to funds and cannot pause repayment. See [how the entities are set up](../compliance/entities.md).
