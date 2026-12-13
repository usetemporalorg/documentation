---
description: Short, direct answers to the questions people ask most about Temporal.
---

# FAQ

## Collateral and borrowing

**Which assets count as collateral?**
Robinhood Stock Tokens in Tier A and Tier B, with tiers assigned by liquidity. The roadmap adds long-tail Stock Tokens next, then fund shares and tokenized treasuries. Details are on the [tiers page](../collateral/tiers-and-ltv.md).

**What currency is the loan in?**
USDG, Paxos's Global Dollar.

**Who decides the rate?**
Nobody on their own. The borrower's request names the top APR they are willing to pay, and each lender's offer names the lowest APR they will take. Where those overlap, the hub opens the loan, and the rate stays fixed for the full term.

**Can I repay ahead of schedule?**
Yes, though interest is always charged for at least 3 days. That 3-day minimum interest period applies even if you repay sooner.

**What happens as maturity approaches?**
Pick one of three outcomes. Repay in full. Open a rollover auction where lenders bid to extend the loan. Or do nothing, and the loan defaults and its collateral is sold in a liquidation auction. Each route is covered in [Maturity, grace and rollover](../mechanics/maturity-and-rollover.md).

**Do closed stock markets change anything?**
Yes. A closed-market haircut applies, pulling your effective liquidation LTV lower, and auction floors are bounded. Look at your closed-market health factor ahead of the Friday close.

## Lending
**Does posting an offer cost gas?**
No. Offers are signed messages, not transactions. Gas comes due at origination and is paid by the borrower, or for them through account abstraction.

**What do I hold once I am filled?**
A slice token: an ERC-721 representing your share of the loan. It can be sent to any eligible address.

**How much does Temporal keep?**
A tenth of your interest, 10%, taken from each payout. Principal is never touched.

**Can I lose principal?**
Yes, on your own slices, if a liquidation auction brings in less than you are owed. Slices are isolated, so a loan you did not fund can never cost you anything.

## Failure scenarios

**What if a price feed goes wrong?**
`OracleGuard` handles it. Zero prices revert. Stale prices and paused markets are flagged, and the hub will not originate or liquidate on them. A move larger than the configured cap pauses the market. Where a Data Streams adapter exists, the stream price is checked against the Data Feed. Pricing always comes from a feed for the exact token sitting in escrow, not a wrapper. See the [pricing page](../risk/pricing.md).

**What if the sequencer halts?**
Once it is back, liquidations remain paused for a grace period. While it is down, every function can still be reached through the L1 delayed inbox. More in [When the sequencer stops](../risk/sequencer.md).

**Could the issuer freeze escrowed Stock Tokens?**
Each Stock Token's deployed bytecode was reviewed before its market opened, looking for any role that could pause or freeze transfers, blacklist holders or force a transfer. Findings sit next to each market on the public risk page, Telemetry. Where such a role exists, LTV and the exposure cap for that tier allow for it, as the [issuer page](../risk/issuer.md) explains.

## Access and status
**Is Temporal running?**
Yes, in production on Robinhood Chain, chain ID 4663. The platform is at [usetemporal.org/platform](https://usetemporal.org/platform).

**Is it a pool?**
No. Loans are fixed-rate and fixed-term, matching lenders and borrowers directly, and every slice is separate. Unmatched lender funds can wait in a Morpho vault. Morpho runs that vault; it is not a Temporal pool.

**Who is eligible?**
Professional lenders. On the borrowing side, verified businesses, plus individuals who qualify as professional or high-net-worth, all within an eligible jurisdiction. Retail access widens one jurisdiction at a time as regulation permits.

**Are US persons excluded?**
No. Eligibility depends on verification rather than residence. Pass identity verification and the suitability check, and your wallet is issued an attestation.

## Infrastructure

**Can I host my own indexer or relayer?**
Yes, since both are open source and need no permission. Signed messages are enough to reconstruct the order book, and chain events are enough to reconstruct loan state.

**Can I run a keeper?**
Yes, anyone can. Start with [Keepers, liquidators and bidders](../guides/keepers-and-bidders.md).

**Where do I find contract addresses?**
In the repo, at `contracts/deployments/4663.json`. They also appear in the Explorer and on the platform next to its protocol parameters. See [Build and deploy](../architecture/build-and-deploy.md).
