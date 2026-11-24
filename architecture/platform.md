---
description: How usetemporal.org/platform is built, from its six routes and the Privy-to-Supabase bridge to its tables, typed-data signatures, on-chain settlement and the visual design system.
---

# How the platform works

One app at usetemporal.org/platform does two jobs: it is Temporal's reference front-end, and it is also its relayer. Nothing on screen is hardcoded. Every market, price, parameter, request, offer, loan and event is read from Supabase on each render, which means you always see the live book rather than a snapshot.

The stack:

* Next.js 16 (App Router) on React 19, written in TypeScript, styled with Tailwind CSS 4;
* Privy for sign-in;
* Supabase (Postgres) for the loan registry and the shared order book;
* viem for typed-data hashing and settlement.

Visually the pages are light and unhurried, and every page is laid out around the numbers it exists to show.

## Pages

| Path | Access | What it shows |
| --- | --- | --- |
| `/platform` | Public | Telemetry: outstanding principal, available capacity versus demand, liquidations; a markets table listing each tier's limits, price and a live indicative rate; open requests |
| `/platform/borrow` | Signed in | A new-request form (collateral, principal, rate ceiling, term, plus a launch window in hours) that calculates LTV, health factor and origination fee as you type; your requests, each with its current book coverage; the settle action |
| `/platform/lend` | Public, more after sign-in | The requests still open; a form to post a standing or targeted offer, flags included; your offers with remaining capacity and a cancel control |
| `/platform/positions` | Signed in | As a borrower: your loans with debt, accrued interest and health factor, plus repay and top-up actions. As a lender: your slices with principal, APR, accrued interest, health and maturity date |
| `/platform/explorer` | Public | The Explorer: the loan registry, each loan's syndicate and flight log, concentration per token against its exposure cap, and current parameters |
| `/platform/settings` | Signed in | Profile, and the attestation for each role issued to your wallet |

### Vocabulary

A few names recur across the app. **Telemetry** is the set of live protocol figures. The **Explorer** is a public view of every loan that anyone can open. A **flight log** is one loan's event history, and each entry links to the matching transaction on Blockscout. How long a borrow request has to fill is its **launch window**. [Reading the Explorer](../guides/explorer.md) gives a walkthrough.

## Accounts

Sign-in is through Privy, by email, Google or any EVM wallet. A user who arrives with no wallet is given an embedded Robinhood Chain wallet, which from then on signs every request and offer they make.

## Bridging Privy and Supabase

The two services have no shared notion of a user, so a server route sits between them.

1. **Public reads go direct.** The browser loads the book, markets, prices, parameters, loans, slices and events itself, using nothing but the anon key.
2. **User actions go through the route.** Loading a profile or its attestations, posting a request or an offer, a cancel, a settle, a repayment or a top-up: each is sent as a `POST` to `/api/platform/db`, carrying the Privy access token in the `Authorization` header.
3. **The route verifies, then acts.** It checks the token with `@privy-io/server-auth` and answers 401 for a missing or invalid token and 400 for an unknown operation. `src/lib/platform/ops.ts` validates the arguments. The operation then runs through a Supabase client holding the service-role key, which forwards the user id it has just verified as the `x-temporal-actor` header. In the schema, `app_user_id()` honours that header only when the caller's JWT has the `service_role` role, so each `security definer` function checks ownership against the genuine user.

The browser never sees the service-role key. If an anon or publishable key is configured where the service-role key belongs, the route refuses to start. Anonymous reads stay bounded by row-level security, and all writes still pass through database functions that apply the rules.

## Database schema

`supabase/schema.sql` has a table for each on-chain structure:

| Table | On-chain counterpart | Writer |
| --- | --- | --- |
| `profiles` | None | The user, for their own row only |
| `markets` | `RiskConfig` settings for each token and each tier | Service role |
| `oracle_prices` | `OracleGuard.quote()`. Append-only; the `market_latest_prices` view gives the newest row per market | Service role, via a keeper or scheduled job |
| `protocol_params` | `RiskConfig` parameters, plus contract addresses under `deployment` | Service role |
| `attestations` | `CredentialRegistry` | Service role, in its capacity as KYC issuer |
| `borrow_requests` | Requests in the relayer's book | Borrowers, via the API route |
| `offers` | Offers in the relayer's book, one signed EIP-712 message per row | Lenders, via the API route |
| `loans`, `slices`, `loan_events` | `CreditHub` state | Database functions only |

The eight keys in `protocol_params` are `deployment`, `chain`, `tiers`, `terms`, `loan`, `fees`, `auction` and `refinance`. Telemetry reads the `protocol_stats` view. `has_role(wallet, role)` answers eligibility questions from the mirrored attestations.

Every state change is a `security definer` function:

* `settle_request` converts a fully covered request into a loan;
* `record_repayment` records a repayment and `record_collateral_added` a collateral top-up;
* `cancel_offer` and `cancel_request` pull entries from the book;
* `loan_debt()` calculates what is owed.

With the transitions living in the database, they can apply the very checks `CreditHub` applies on-chain: expiry, term, APR ceiling, tier or token scope, remaining capacity, minimum fill and full coverage.

## Signing requests and offers

Both are EIP-712 typed data, with `BorrowRequest` and `LendOffer` as primary types. Struct definitions and domain (name `Temporal`, version `1`, the chain id, `CreditHub` as verifying contract) match `contracts/src/libraries/QuoteHash.sol` exactly. As a result the hub, or any relayer, can verify a stored message later, and that is why each signature is saved together with its typed-data hash. A standing offer for a whole tier puts the tier marker `address(uint160(tier))` in its collateral token field. Flag bits are `SELF_LIQUIDATE` = 1, `NO_CLOSED_MARKET_LIQUIDATION` = 2 and `PARK_IDLE` = 4. Privy's `signTypedData` produces the signatures, gas-free.

## Settling on-chain

The `deployment` row of `protocol_params` holds the contract addresses, copied from `contracts/deployments/4663.json`, under the keys `chainId`, `CreditHub`, `LiquidationAuction`, `RolloverMarket`, `OracleGuard`, `PermissionRegistry` and `SliceNote`. When a `CreditHub` address is present, settling a request submits a real `originate` transaction via viem's `writeContract`, which the Privy wallet of that user signs, and the loan row stores the transaction hash. When it is missing, the match is only recorded in the book, and the panel says so. Matching is greedy by APR, cheapest first, using the rules in the relayer documentation. Further detail: [Off-chain services](services.md), plus [Offers, requests and origination](../mechanics/offers-and-origination.md).

## Visual design

The website and the app share one design system and feel like a single product.

### Typography

There are two typefaces. **Instrument Serif** is the display face, set only in its regular weight, and it appears in the wordmark and in page headings. **Figtree** covers the rest, from subheadings and labels to buttons, tables and body text. All figures (amounts, addresses, hashes, countdowns), the big numbers on cards among them, are set in Figtree with tabular numerals. Those numbers are why each screen exists, so they get the steadiest treatment.

### Colour

**Accent.** One accent only: Mulberry (`#8b2f6b`). A darker Mulberry (`#6e2254`) handles hover and pressed states, and see-through Mulberry tints supply focus rings, hairlines and gentle fills.

**Atmosphere.** Orchid (`#c4569a`), Blush (`#f2cddd`) and Apricot (`#fbe3cf`) are decorative and never signal anything. You will find them in the dusk gradient, the call-to-action panel, progress bars and the washes behind content.

**Surfaces.** Backgrounds stay warm and gentle. Porcelain (`#f8f5f2`) sits behind every page and cards are White. Linen (`#f2ede8`) and Linen 2 (`#e9e2db`) fill nested blocks and tinted areas. Seam (`#e6dfd8`) draws borders and rules.

**Text.** Four steps, darkest to lightest: Night (`#1f1824`) for headings and important copy, Smoke (`#5d5461`) for body text, Ash (`#998f9a`) for secondary labels, Pewter (`#cbc2c9`) for the faintest marks.

**Meaning.** Three colours are reserved for status: Fern (`#34905c`) marks healthy figures, Saffron (`#d8901f`) flags warnings and margin calls, and Scarlet (`#d4443f`) signals liquidations and losses.

### Shape and depth

Buttons are sentence-case pills, and the primary button has a soft Mulberry glow. A card is a white panel rounded at 24 px, outlined by a Seam hairline and resting on one long, very faint shadow. Blocks nested in a card are Linen with 16 px corners, and inputs use 12 px. Headline figures live in KPI cards, in the display face. A badge is a small pill; there are five tones (`mulberry | saffron | fern | scarlet | muted`), and each pairs a pale tint with text in the same hue.

### Navigation

The platform header is translucent glass that blurs the content scrolling under it. A pill-shaped nav sits on a Linen track in its centre, and the active page appears as a raised white pill. On phones that nav moves down into a blurred bar fixed along the screen's lower edge. It carries Overview, Borrow, Lend and Positions, the four pages people use daily. Explorer and Settings are then reached from icon buttons in the header.

### Motion

Motion is slow and restrained. Soft clouds of Blush and Apricot drift slowly behind sections. Hovering a card lifts it by a few pixels, and content fades upward as the page loads. There is no bouncing or flashing, and all animation stops for visitors who have asked for reduced motion.

Both apps draw on four shared primitives, `.card`, `.surface`, `.btn` and `.input`, all living in `src/app/globals.css`. The wider identity is covered in [Brand and channels](../resources/brand.md).

## Configuration

`supabase/README.md` and the root `.env.example` explain setup. Variables come in three groups:

* **Privy:** `PRIVY_APP_SECRET`, `NEXT_PUBLIC_PRIVY_APP_ID`.
* **Supabase:** `NEXT_PUBLIC_SUPABASE_URL`, the server-side `SUPABASE_SERVICE_ROLE_KEY`, and the browser-side `NEXT_PUBLIC_SUPABASE_ANON_KEY`.
* **Chain:** `NEXT_PUBLIC_CHAIN_ID=4663`, alongside variables for the chain's name, its RPC URL and its block explorer.

If a public variable is missing, the platform displays a setup notice that names it instead of failing silently.
