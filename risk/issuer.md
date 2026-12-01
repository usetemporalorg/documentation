---
description: A Stock Token gives its holder a debt claim on Robinhood Assets (Jersey) Ltd, not ownership of a share. This page breaks that issuer exposure into parts and shows where Temporal prices, watches and caps each one.
---

# The Stock Token issuer

Between the collateral in a Temporal loan and the stock it tracks there is always a gap. Legally the token is a debt security in tokenised form. Robinhood Assets (Jersey) Ltd issues it, and what it references is a share kept in US custody. Temporal treats that gap as a risk in its own right. The controls for it are separate from the market-risk controls on [How Temporal prices collateral](pricing.md).

## Four ways the issuer can matter

**Insolvency.** Should the issuer fail, holders become creditors with a claim against the shares in custody. They might recover only part of the value, or recover it late, or both.

**Freezing and restriction.** The issuer's terms permit it to suspend, freeze or restrict tokens in particular defined cases. Applied to escrowed tokens, that would leave the collateral stuck.

**Redemption.** Primary-market redemption with the issuer needs KYC. Temporal never depends on it. It gets value back through secondary-market auction prices.

**Regulators.** A regulator could force a change to the issuer's terms, strike countries off the eligible list, or stop new issuance entirely.

## What a lender actually holds

A lender in a Stock Token loan is ultimately backed not by the share but by a claim against the custody arrangements of a regulated broker. If a lender prefers stock over USDG at the end, they can enable `selfLiquidate` and receive the collateral in kind, with the issuer claim attached. Together, tier LTVs and caps express how much the protocol thinks that claim should be marked down. Any lender who is more conservative can set a lower `maxLtvBps` on their offer.

## Controls in place

### Tier LTVs carry an issuer discount

A prime broker lending against the real share could in theory reach 80% or more. Tier A stops at 55%. The bulk of the gap is a discount for liquidity and for the issuer, sized so that a large markdown on the issuer is absorbed before any slice loses money. The figures for each tier are in [Collateral tiers and LTV limits](../collateral/tiers-and-ltv.md).

### Bytecode review before First light

The published documentation for Stock Tokens shows no on-chain freeze function. Temporal verifies that itself. Before First light in each market, someone reads the token's deployed bytecode looking for a role that could pause, freeze, blacklist or force transfers. Telemetry, which is the public risk page, lists the finding beside that market. If a role like that does exist, the tier LTV and exposure cap for the token are set with it in mind.

### Proof of reserve on Telemetry

Where custody is backed by a Chainlink Proof-of-Reserve feed or a similar attestation, Telemetry shows it next to the Stock Token market it covers. Markets without such a feed say so plainly rather than leaving a blank.

### Caps for each token and for the issuer as a whole

Each token's configuration holds an `exposureCap`, the maximum principal that may be outstanding against it. Since one issuer stands behind every Stock Token, Telemetry also publishes the sum, which is how much Temporal has exposed to Robinhood Assets (Jersey) Ltd in total. A protocol-wide limit on that total is on the roadmap as a possible future parameter.

### Markets stay isolated

No market leans on another. An issuer event, whether it hits one Stock Token or all of them, has no route into a market backed by a bridged treasury token.
