---
description: Reference values for Robinhood Chain (chain ID 4663) that Temporal depends on, plus the token and signature standards its contracts implement, the Chainlink services in use, and how time is measured.
---

# Network parameters

This page is a reference. Every entry is something the Temporal contracts or platform depend on.

{% hint style="info" %}
Robinhood publishes RPC endpoints, explorer URLs and its own contract addresses at [docs.robinhood.com/chain](https://docs.robinhood.com/chain/). As for Temporal, its addresses come out of the deploy script and live in `contracts/deployments/4663.json`; [Build and deploy](../architecture/build-and-deploy.md) explains the process. Check any address against both places before you send funds to it.
{% endhint %}

## The chain

| Field | Value |
| --- | --- |
| Network | Robinhood Chain |
| Chain ID | 4663 |
| Status | Mainnet, live since 1 July 2026 |
| Temporal | Production deployment |

## Rollup characteristics

| Field | Value |
| --- | --- |
| Execution environment | Arbitrum Nitro on ArbOS 40, EVM-equivalent, with EIP-7702 |
| Settles to | Ethereum |
| Gas token | ETH |
| DA | Rollup mode, posting to Ethereum blobs |
| Blocks | Roughly every 250 ms |
| With preconfirmations | Roughly 100 ms |
| Median transaction fee | Roughly $0.001 |
| Canonical bridge withdrawals | 7 days |
| Sequencing | One sequencer, run by Robinhood, with sanctions screening |
| Force-inclusion path | L1 delayed inbox, after 24 hours |
| Explorer | Blockscout |

## Standards Temporal implements or reads

| Standard | Where it shows up |
| --- | --- |
| ERC-20 | USDG (6 decimals) and Stock Tokens (18 decimals) |
| ERC-8056 | The contracts read `uiMultiplier()` on Stock Tokens to track corporate actions |
| ERC-721 | Slice tokens representing lender positions, minted by `SliceNote` under the name "Temporal Slice Note" and symbol `TMSN` |
| EIP-712 | `LendOffer` and `BorrowRequest` as typed structs; the domain is `Temporal` at version `1` |
| EIP-1271 | Signatures from smart accounts, checked through `SignatureChecker` |
| ERC-4337 | User operations from smart accounts; EntryPoint versions v0.6 through v0.8 are deployed |
| EIP-7702 | An EOA delegating to smart-account code |
| ERC-20 approvals | The hub uses `safeTransferFrom` to pull principal and collateral once approved; it does not use Permit2 |
| Attestations | `CredentialRegistry`, Temporal's own EAS-style registry, behind the permission registry |

## Chainlink on chain 4663

| Product | Role in Temporal |
| --- | --- |
| Equity Data Feeds (24/5) | Origination and health factor pricing |
| Data Streams, v11 RWA schema | Auction pricing, with each report carrying market status |
| Sequencer Uptime Feed | Starts the post-outage liquidation grace period |
| CCIP | Planned, for collateral bridged in from other chains |
| ACE and CCID | Under consideration as an alternative eligibility adapter |

## Arbitrum conventions for time and calldata

| Topic | Temporal's approach |
| --- | --- |
| `block.timestamp` | The only clock the contracts use, driving auction curves, grace windows, expiry and interest accrual |
| `block.number` | Not used for timing, because Arbitrum returns the L1 block number here |
| `ArbSys.arbBlockNumber()` | Precompile for the L2 block height; the contracts have no need for it and do not call it |
| Calldata | The L1 data share dominates the fee, so offer and request structs use small packed integers (16, 32 and 40-bit fields) |
