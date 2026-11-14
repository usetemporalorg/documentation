---
description: The Robinhood Chain protocols and services Temporal plugs into, grouped by the stage of a loan where they appear, and what Temporal depends on each of them for.
---

# Partners and infrastructure on Robinhood Chain

When Temporal went live, a lot of what a lending market needs was already running on Robinhood Chain. Temporal plugs into it rather than rebuilding it. The integrations below are grouped by where they touch a loan: in the path from origination to liquidation, on the user's end, and behind the scenes.

## In the loan path

### Chainlink: prices and market status

Data Feeds and Data Streams publish equity prices 24/5, already adjusted for the multiplier. After an outage, the Sequencer Uptime Feed starts the grace period. ACE and CCID could later sit behind the permission registry, once they reach general availability on chain 4663. Details are on [How Temporal prices collateral](../risk/pricing.md).

### Paxos: the loan currency

USDG is native to the chain and regulated under MiCA. Loans are denominated, funded and settled in it. Joint marketing with Paxos forms part of how Temporal plans to reach users. Read [The loan currency: USDG](../collateral/usdg.md).

### Morpho Blue: idle funds and auction bidders

Morpho powers Robinhood Earn and holds roughly $80M to $90M of RWA deposits here. Lender USDG with no match yet waits in a Morpho USDG vault on the whitelist, and it comes out the moment a loan originates. Liquidators and arbitrageurs already active on Morpho are natural bidders in Temporal's liquidation auctions.

Morpho and Temporal are not rivals. Morpho provides variable-rate loans on deep, liquid collateral. Temporal provides fixed, negotiated rates on long-tail collateral. [Idle capital between fills](../mechanics/parked-capital.md) explains more.

### Uniswap and 1inch: DEX depth

Uniswap v2, v3 and v4 run on the chain, as does 1inch. A Stock Token's DEX depth helps set both its exposure cap and its tier, and the arbitrageurs trading those pools are expected to be the keenest bidders in liquidation auctions.

## On the user's end

### Smart accounts

Both ERC-4337 entry points and EIP-7702 are supported on the chain, with infrastructure from Alchemy Gas Manager and ZeroDev. The Temporal platform signs through Privy, which provides sign-in, embedded wallets and gasless EIP-712 signatures, so posting an offer costs a lender no gas. Approve and borrow can go in one user operation, and smart accounts sign via EIP-1271. More on [Platform architecture](../architecture/platform.md).

### Robinhood Wallet

Borrowers mostly use this wallet. The platform deep-links into it, and a listing in its dApp directory is one of the distribution goals.

### TRM Labs

TRM covers sanctions and AML checks, and it does so at two separate layers. At the sequencer it screens the whole chain. Separately, the KYC provider behind Temporal's attestations screens each user when a credential is first issued and on every renewal.

## Behind the scenes

### Blockscout

In the Explorer every loan has a flight log, its history of events, and each entry links to the matching Blockscout transaction. [Using the Explorer](../guides/explorer.md) walks through it.

### Indexers for the Explorer and keepers

The Explorer gets its loans, slices and events from a Supabase registry run by the platform. For keeper bots and dashboards that read chain 4663 themselves, Temporal has evaluated two indexers: Envio HyperIndex, and Ponder, a self-hosted TypeScript option. The details are on [Off-chain services](../architecture/services.md).

### Arbitrum

Since Robinhood Chain is built as an Orbit chain on Arbitrum, Temporal qualifies for three programmes: Chainlink BUILD, audit subsidies from the Arbitrum Foundation, and the buildathon track of Arbitrum Open House 2026. Temporal intends to apply for all three.
