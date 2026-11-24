---
description: The relayer, indexer, keeper bots, KYC provider and platform that surround Temporal's contracts. Outside operators can run any of them, and none can move a loan.
---

# The off-chain layer

Switch off everything on this page and every loan carries on exactly as before. That is by design. The contracts hold the money and the record of truth; the services below just help people read that record and react to it sooner. Each service is open source, open to any operator, or powerless, and most are all three. Picture instruments on a dashboard: useful to watch, but not connected to the steering.

## Relayer

What the relayer publishes is the open book: signed lend offers and borrow requests that have not yet become loans.

| | |
| --- | --- |
| Shape | Stateless, with REST and WebSocket APIs |
| Holds | Signed lend offers and borrow requests |
| Checks | The signature, expiry and nonce state; whether the maker has enough balance and allowance (or enough reserve sitting in the vault); eligibility of both sides; matching term and tokens |
| Offers | Filtered views (token, tier, term, APR, LTV) and, for each request, a proposed syndicate |
| Power | None. The hub verifies every offer again on-chain at origination. |
| Who runs it | Temporal Labs operates one instance, and anyone else may run theirs. The book is nothing but signed messages, so it can be rebuilt from scratch at any time. |

The API:

```
POST   /v1/offers                  post a signed lend offer
DELETE /v1/offers/:hash            soft delete; only the on-chain nonce cancel is binding
GET    /v1/offers?token=&tier=&term=&maxApr=&minLtv=
POST   /v1/requests                post a borrow request
GET    /v1/requests/:id/matches    proposed syndicate for a given request
GET    /v1/book/export             full dump of all live offers and requests
WS     /v1/stream                  live feed of changes to offers and requests
```

`/v1/book/export` is a standing commitment to openness: the full book is downloadable by anyone, at any time, ready to be served from another host.

## Indexer

State in the indexer is built purely from events. Two backends are supported, self-hosted Ponder written in TypeScript or Envio HyperIndex, both reading chain 4663, and the indexer and does four jobs:

* it feeds the Explorer, Telemetry, and the dashboards for borrowers and lenders;
* it is the data source the keeper bots treat as authoritative;
* it mirrors the relayer's book, so losing a single relayer does not lose the order book;
* it exposes a GraphQL endpoint that accepts any query.

## Keeper bots

Anyone can run the keepers, which are open-source bots. Liquidation fees the protocol pays out go to whoever operates the bot that earned them.

| Bot | Fires when | Does |
| --- | --- | --- |
| Margin alert | A loan's health factor drops under 1.10 | Notifies the borrower on the channels they chose |
| Auction opener | Health factor under 1.00, or a Defaulted loan, with no sequencer grace in effect | Calls `startAuction` and earns the keeper share |
| Rollover acceptor | The rate in a rollover auction reaches a lender's limit | Submits that lender's pre-signed acceptance |
| Reserve rebalancer | Liquidity in the vault changes, or a lender changes their preference | Moves capital in or out of the vault via the adapter |
| Oracle watch | A tripped move cap, a raised pause flag, or a stale price | Relays the pause to the platform and to alert channels |

## Platform

* Next.js and viem, served at usetemporal.org on the `/platform` path.
* Sign-in runs through Privy, which issues each user an embedded wallet on Robinhood Chain. The same wallet signs EIP-712 offers and requests at zero gas cost.
* Supabase holds the loan registry and the shared order book. Row-level security is tied to the Privy user.
* There are six screens: overview, borrow, lend, positions, explorer and settings. The lend screen puts the order book and the user's own offers side by side.

No keys live in the platform and it has no approval power. Every figure it shows can be checked against the indexer or read directly from the chain. Its internals are described on the [platform page](platform.md).

## KYC and identity

Screening is done by a third-party provider along the lines of Sumsub or Persona, with a zero-knowledge option as well. The flow:

1. check identity, sanctions and residency;
2. issue an EAS attestation to the wallet, scoped to the role the user qualifies for;
3. renew or revoke it on each re-screen.

The attestation holds three fields only: role, jurisdiction class and expiry. No personal data goes on-chain. The [Eligibility page](eligibility.md) shows how contracts use it.

## Alerts

Borrowers register with the keeper service for alerts by email, webhook or wallet push, in any combination. Alerts go out for health factor warnings, approaching maturity, rollover auction activity, market pauses, and any parameter change that touches a loan they hold.
