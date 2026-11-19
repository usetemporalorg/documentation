---
description: Which asset classes come after Stock Tokens, the parameters planned for them, and how each new market is admitted in isolation from every other.
---

# Collateral on the roadmap

Nothing in the hub is specific to equities. To define a market you need four things: a collateral token that has a price feed, the loan token it pairs with, a tier, and a cap. Anything that Chainlink or the issuer can put a price on is therefore a candidate. Stock Tokens went first for two reasons. They are issued natively on this chain, and a broker's customer base already held them on day one. This page covers what comes next and the gate every new asset passes through.

## Separate markets, nothing shared

Every collateral type gets a configuration of its own. `OracleGuard` holds its feed and the loan token it pairs with. `RiskConfig` holds its tier and its `exposureCap`. No two markets share anything at all. There is no common pool of lender money, no token can collateralise another, and no bad-debt account spans markets. Trouble with a bridged Treasury token is confined to loans against that token. Likewise, an incident on a Stock Token has no path to a loan backed by Treasuries.

## Next up: on-chain Treasuries and fund shares

After stablecoins, tokenised US Treasuries form the biggest RWA category, at about $16B on chain. USDY, JTRSY and the BUIDL share class are typical, and they could reach the chain over LayerZero or CCIP. They are close to the mirror image of a stock when used as collateral. Their volatility is almost nil, and they are priced off a NAV rather than a market trade.

The intended launch settings look like this.

| Setting | Intended value |
| --- | --- |
| Max LTV at origination | 85% to 92% |
| Where the price comes from | A NAV published by the issuer or by Chainlink, with staleness bounds sized for one update a day |
| Liquidation LTV | Set a few points higher than the origination limit |
| Trading sessions | Irrelevant. No session means no haircut for a closed market |
| Transferability | Often permissioned via ERC-3643 or a similar standard, so the issuer has to allowlist the escrow before the market opens |

## Funds issued by Robinhood

If Robinhood brings tokenised funds to its chain, they go through the standard gate. That means oracle, liquidity and bytecode review first, then a tier assigned in a timelocked batch.

## How a new asset gets admitted

1. Read the bytecode and look for any ability to freeze, pause, blacklist or force a transfer.
2. Review the oracle. Is there a feed, how often does it update, what is its deviation threshold, and how does it act when paused?
3. Review liquidity. For traded assets that is DEX depth on chain; for assets priced at NAV it is the redemption terms.
4. Post the proposed tier and cap with the rationale and keep it public for the full timelock.
5. Open with a small cap and raise it as repayment and liquidation data builds up.

## Tokens that carry their own compliance rules

A token built on ERC-7943 (uRWA) or ERC-3643 keeps its own list of permitted holders. Taking such a token as collateral requires the hub to call `canTransfer` and `canReceive` on the way in and again on the way out. That way a restriction shows up when the loan is written, not on the day the borrower tries to repay. The hub does not make those calls today; it moves collateral with plain ERC-20 transfers. Adding the checks belongs to the work of opening any permissioned market. For its part, the [permission registry](../architecture/eligibility.md) is built so that both rule sets, the token's and Temporal's, can be enforced together without either depending on the other.
