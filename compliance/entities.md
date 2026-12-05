---
description: Temporal Labs builds and runs the platform; Temporal Foundation holds governance and the contracts. Why the two are kept apart, and how parameter control passes from a multisig to on-chain governance.
---

# Temporal Labs and Temporal Foundation

Temporal has two legal entities behind it with separate jobs. The design lets the protocol keep running even if one of them disappeared.

## Division of roles

| | Temporal Foundation | Temporal Labs, the operating company |
| --- | --- | --- |
| Holds | The immutable contracts and protocol governance | The platform, along with the reference relayer and the indexer and keeper software |
| Responsible for | The timelocked multisig that controls parameters, until a governance module takes over | Daily off-chain operations |
| People and licensing | Has no employees and holds no licences | Employs the team and is licensed wherever that is required |

## Why keep them apart

* The contracts are immutable and hold custody of nothing. Housing them in a foundation separates governance from the commercial interests of the company that builds the software.
* The front end faces users directly and in some jurisdictions needs a licence. The operating company carries that, and separating it limits the regulatory exposure that reaches the protocol.
* Everything is open source. If the operating company closed, anyone could stand up their own relayer, indexer and front end, and the contracts would carry on unchanged.

## How governance evolves

**Today.** Parameter changes are made by the foundation multisig through a timelock, and each proposal is published with its rationale.

**Next.** Parameter control moves to a governance module. Four guarantees survive the transition: the timelock remains, rationales are still published, user funds stay out of reach, and nothing acquires the ability to pause repayment.

## The $TEMPORAL token

$TEMPORAL is deployed on Robinhood Chain, and its address is listed on the website. Supply is fixed; governance has no power to mint. For the full change process, see [How parameters change](../transparency/parameter-changes.md).
