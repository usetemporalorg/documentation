---
description: What a tokenised-equity lending protocol needs from its chain, how Robinhood Chain delivers on each need, and the three missing pieces Temporal supplies on its own.
---

# Why Temporal runs on Robinhood Chain

For securities-backed lending, a chain has to pass three tests. Holders must keep the collateral in their own wallets as a standard ERC-20. A regulated entity has to back it. And Chainlink has to price it. Robinhood Chain passes all three. It also has something rivals cannot replicate, which is that the broker issuing the collateral is the same broker distributing it to holders. The detail is below.

## Requirement by requirement

These findings draw on documentation published by Robinhood and on material from the Arbitrum Foundation.

### Assets and oracles

| Topic | What Robinhood Chain has | Why Temporal cares |
| --- | --- | --- |
| Native RWAs | **Stock Tokens**: ERC-20s with 18 decimals, issued by Robinhood Assets (Jersey) Ltd, each backed 1:1 by a share held in US custody, and distributed in 120+ countries | The collateral comes straight from a listed broker |
| Corporate actions | ERC-8056 `uiMultiplier()` reinvests dividends and turns splits into a shares-per-token ratio | Collateral compounds by itself and no dividend escapes the escrow |
| Oracles | 24/5 Chainlink Data Feeds; v11 RWA schema Data Streams carrying a `marketStatus` field; the Sequencer Uptime Feed; CCIP; every price already includes the multiplier | Production-quality prices from the first day |
| Stablecoins | USDG from Paxos, MiCA-regulated and native, also the asset Robinhood Earn lends via Morpho; USDe is live; USDC via CCTP is *unconfirmed* | The loan currency |
| Compliance in the token | **None**: Stock Tokens have no allowlist and no transfer hook. Robinhood applies eligibility in its own interface and at KYC-gated issuance and redemption | Temporal enforces eligibility itself at its entry points |

### Network and tooling

| Topic | What Robinhood Chain has | Why Temporal cares |
| --- | --- | --- |
| Architecture | Its own Arbitrum Nitro (Orbit) chain, run in rollup mode. Settlement is on Ethereum, data goes to blobs, and canonical withdrawals take 7 days | Ethereum security and unmodified Arbitrum tooling |
| Maturity | Chain ID 4663, mainnet since 1 July 2026. TVL was around $540M in mid-August 2026, with reports ranging from $536M up to $1.4B | Real users and real assets on a live network |
| Building | EVM-equivalent and permissionless. Solidity or Vyper through Foundry or Hardhat, and Stylus for Rust and WASM | Shipping needs nobody's approval. Signature checks are written in Solidity today; Stylus is available if a cheaper batch verifier is wanted |
| Performance and fees | About 250 ms blocks, or 100 ms with preconfirmations. Median transaction cost is about $0.001, paid in ETH | Originations and liquidations are fast, and filling twenty offers in one go stays cheap |
| Sequencing | A single sequencer run by Robinhood, first come first served, with sanctions screening. Censored transactions get in through the L1 delayed inbox after 24 hours | Temporal is designed to ride out a full day offline, and Chainlink's uptime feed tells it whether the sequencer is up |
| Account abstraction | EIP-7702 on ArbOS 40, with ERC-4337 EntryPoint versions v0.6 through v0.8, with Alchemy Gas Manager and ZeroDev | Onboarding without gas, approve plus borrow in one batch, offer signatures through EIP-1271 |
| DeFi already deployed | Morpho Blue, Uniswap v2, v3 and v4, 1inch, Lighter, Arcus | A place for idle capital to wait and liquidity for auctions to clear against |
| Ecosystem funding | Robinhood pays 10% of net chain revenue to the Arbitrum DAO and put $1M behind Arbitrum Open House 2026 | Builders can apply for grants and audit subsidies |

## How the other options compare

* **Solana.** Tokenised stocks there (Kamino, Jupiter Lend) sit in pooled markets under tight caps, and third-party issuers create them, not the broker whose clients hold the shares.
* **Base.** On 24 August 2026 Coinbase brought tokenised stocks to Base. These are recent, and no lending infrastructure has grown up around them yet.
* **Ethereum mainnet.** DeFi is deepest here, but there are no native broker-issued equities, and gas makes a syndicate of twenty lenders uneconomic.

No other chain has the assets, the price feeds, the loan currency, low fees and account abstraction together, with the issuing broker's distribution behind them.

## What Temporal adds

A fair assessment also lists what the chain lacks. There are three gaps, and Temporal covers all of them.

1. Nothing on the chain limits who may hold a Stock Token. Temporal's [permission registry](../architecture/eligibility.md) does that work.
2. The chain gives users no protection during a sequencer halt. Temporal provides the delayed-inbox path and a grace period before any liquidation, as set out in [Sequencer outages](../risk/sequencer.md).
3. The chain does nothing about the price gap that opens while markets are closed. Temporal applies session-dependent haircuts, explained in [How Temporal prices collateral](../risk/pricing.md).
