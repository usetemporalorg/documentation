---
description: Which Temporal contract or off-chain service owns each job, how they call one another, and exactly how far trust extends to anything running off Robinhood Chain.
---

# System map

Think of Temporal as a core and a shell. The core is a short list of contracts on Robinhood Chain (chain ID 4663), and none of them can be upgraded. The shell is a ring of open-source services that anyone is free to host. Money and rules are held by the core alone. The shell has a narrower purpose: it makes chain state faster to look up and easier to act on. Ground control is a fair comparison. It watches the flight and relays messages, but it never flies the craft.

```mermaid
flowchart LR
  subgraph People
    BW[Borrower<br/>Robinhood Wallet or any EVM wallet<br/>4337 or 7702]
    LW[Lender]
    KP[Keepers, liquidators]
  end

  subgraph Ground[Off-chain services]
    UI[Platform, Next.js]
    RLY[Relayer<br/>signed EIP-712 book]
    IX[Indexer<br/>Ponder or Envio]
    ID[KYC provider<br/>writes EAS attestations]
    BOT[Alerts and keeper bots]
  end

  subgraph RH[Robinhood Chain, 4663]
    HUB[CreditHub<br/>the hub, immutable]
    REG[PermissionRegistry]
    PX[OracleGuard<br/>Chainlink Feeds, Streams<br/>sequencer uptime]
    LA[LiquidationAuction]
    RM[RolloverMarket]
    SN[SliceNote, ERC-721]
    RES[ReserveAdapter<br/>Morpho Blue USDG vault]
    RC[RiskConfig<br/>timelocked multisig]
    STK[(Stock Tokens<br/>ERC-20, ERC-8056)]
    USD[(USDG)]
    LINK[(Chainlink)]
    MORPHO[(Morpho Blue)]
  end

  BW --> UI --> RLY
  LW --> UI
  UI --> IX
  ID --> REG
  RLY --> HUB
  BW --> HUB
  KP --> LA
  HUB --> REG
  HUB --> PX --> LINK
  HUB --> SN
  HUB --> STK
  HUB --> USD
  HUB --> RES --> MORPHO
  HUB --> LA
  HUB --> RM
  RC --> HUB
  IX --> HUB
  BOT --> IX
```

## Following the diagram

An arrow means one side calls the other or sends it data. A borrower can reach the hub along two routes. One goes through the platform and on through the relayer; the other is a direct call from the borrower's own wallet. Lenders only ever sign. Their signature reaches the chain in the hands of the relayer or of the borrower. Keepers talk to `LiquidationAuction`, not to the hub, because only the two auction contracts may call the hub's liquidation hooks.

Looking out from the hub: it asks `PermissionRegistry` about roles, `OracleGuard` about prices and `RiskConfig` about every tunable setting. It mints slice tokens through `SliceNote`, keeps Stock Tokens in escrow and moves USDG. When a lender has chosen to park idle capital, the hub draws that money out of the Morpho vault by way of `ReserveAdapter`. On the off-chain side, the indexer only reads events, and the keeper bots get their picture of the world from the indexer.

## What you have to trust

There are five assumptions, and that is the whole list.

* **Prices come from Chainlink.** `OracleGuard` vets each one, and no contract uses a price the guard has not accepted.
* **Eligibility comes from registered attestation issuers.** `RiskConfig` keeps the issuer list. What an issuer says about a wallet is the one thing the contracts accept without proof.
* **Parameters come from a timelocked multisig.** That is the limit of its power. It cannot reach user funds, replace code or stop a borrower from repaying.
* **The relayer does not need to be honest.** At origination the hub verifies every offer again on-chain. A bad relayer could sit on offers. It could not invent or edit them.
* **The platform does not need to be honest either.** It shows public data and calls public contracts, nothing more.

## Contracts on Robinhood Chain

| Contract | Its job |
| --- | --- |
| `CreditHub` | Verifies offers, escrows collateral, disburses principal, keeps the books for loans and slices, processes repayment |
| `QuoteBook` | EIP-712 hashing, ECDSA and EIP-1271 signer recovery, nonce bitmaps, partial-fill tracking |
| `PermissionRegistry` | Turns attestations into simple yes/no answers about roles, with expiry and jurisdiction rules applied |
| `OracleGuard` | Prices aware of the trading session, guarded against staleness, pauses, multipliers and sequencer outages |
| `LiquidationAuction` | Dutch auction of seized collateral, in-kind settlement for lenders who chose it, and the penalty split |
| `RolloverMarket` | At maturity, runs a rising-rate auction that refinances the loan for another term |
| `SliceNote` | One ERC-721 per lender slice, transferable only to an eligible recipient |
| `ReserveAdapter` | Deposits lender USDG into one whitelisted Morpho vault and pulls it back out when a fill needs it |
| `RiskConfig` | All tunable parameters, owned by the timelocked multisig, each write logged as an event |
| `FeeVault` | Collects origination fees, the interest share, penalties and rollover fees |

Function-level detail and the interfaces integrators call are in [The contract set](contracts.md).

## Services around the contracts

| Service | What it does |
| --- | --- |
| Relayer | Validates the signed book of offers and requests, shares it, and proposes matches |
| Indexer | Replays events to rebuild loans, slices, auctions and parameters, feeding the Explorer and the bots |
| Keepers | Raise alerts, start auctions, rebalance reserve capital, submit rollover acceptances |
| KYC service | Runs identity, sanctions and residency screening, then writes the attestation; personal data never goes on-chain |
| Platform | Dashboards for both sides of a loan, the Explorer, Telemetry, and a log of governance changes |

[Off-chain services](services.md) goes through each of these in depth.

## Rules that never bend

* Contracts are not upgraded in place. An improved version arrives as a fresh deployment, and each open loan lives out its term on the deployment that created it.
* Apart from the loan records themselves, the parameter set in `RiskConfig` is the only state that can change. Every change waits out the timelock and is then emitted as an on-chain event.
* The emergency pause reaches two actions and no others: originating a loan and liquidating one. Repaying, and taking back collateral after repayment, are never pausable.
