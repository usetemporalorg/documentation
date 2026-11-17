---
description: What makes a Robinhood Stock Token usable as collateral for a Temporal loan, and how the protocol prices in the two risks that sit with the issuer.
---

# Stock Tokens as collateral

A Stock Token is a debt instrument, not a share. It is issued by Robinhood Assets (Jersey) Ltd and tracks the value of one share held by a custodian in the US. The holder owns a claim on the issuer and never owns the share. Temporal can lock the token in escrow and lend USDG against it because of that structure plus three technical traits, all listed below.

## At a glance

| Attribute | Value |
| --- | --- |
| Issuer | Robinhood Assets (Jersey) Ltd, a Jersey company |
| What it is legally | A tokenised debt instrument rather than a share. The claim tracks the underlying share, and that share stays with the custodian. |
| Backing | One US-custodied share per token |
| Token standard | 18-decimal ERC-20 with the ERC-8056 corporate-actions extension |
| Distribution | More than 120 countries |
| On-chain restrictions | None published: no allowlist, no transfer hook, no freeze function. Robinhood checks eligibility in its own app and again whenever tokens are issued or redeemed, steps that both require KYC. |
| Pricing | Chainlink Data Feeds (24/5) and Data Streams with market status, with the multiplier already inside the price |

## Four things the hub relies on

1. **It is a plain ERC-20.** Eighteen decimals, freely transferable, with the ERC-8056 interface for corporate actions on top. Every wallet can hold it and every contract can escrow it.
2. **Full backing.** Every token outstanding has a matching share held in custody.
3. **Chainlink prices it five days a week, around the clock.** Data Feeds run 24/5, Data Streams include a flag for market status, and the ERC-8056 multiplier is already baked into the number.
4. **A regulated broker sells it.** Distribution covers more than 120 countries, which meant the collateral had owners long before anyone could borrow against it.

Those traits are the reason Temporal lives on Robinhood Chain, where the tokens are issued. The full argument is on [Why Temporal runs on Robinhood Chain](../chain/the-case-for-robinhood-chain.md).

## How ERC-8056 handles corporate actions

The token publishes `uiMultiplier()`, the number of underlying shares a single token stands for. When a dividend is paid it gets reinvested and the multiplier rises. When a stock splits, the multiplier moves to match. The token balance itself stays put.

This works in the borrower's favour while tokens sit in escrow.

* The dividend never leaves the collateral. The locked tokens just become more valuable, and there is no second token to claim, store or dispute.
* A split leaves the loan untouched. The multiplier is part of Chainlink's price, so the collateral is valued correctly throughout and nobody needs to intervene.
* The Explorer can show shares as well as tokens. `OracleGuard` returns `uiMultiplier()` together with the price in each quote, which lets the Explorer display an escrowed position in either unit.

During processing of a merger, split or comparable event, Chainlink raises `oraclePaused()` on the feed. As long as it is raised, the hub rejects new loans against that token and no liquidation auction can start. Repaying is unaffected. A borrower can always pay down debt and recover collateral, paused feed or not.

## Checking who comes in

Since the token carries no transfer rules, it can reach wallets that Robinhood's own checks would have turned away. Temporal does not expect the token to solve that. It checks the [permission registry](../architecture/eligibility.md) at each point of entry instead: the borrower on every origination, a relayer acting for a borrower, each lender whose offer gets filled, every liquidation auction bidder, and whoever receives a transferred slice token.

Should Stock Tokens later gain ERC-7943 (uRWA) or ERC-3643 hooks, a market would need the issuer to allowlist the escrow before opening, and the hub would need transfers that respect those hooks. Right now the hub moves tokens with standard ERC-20 calls. More on permissioned tokens is in [Collateral on the roadmap](next-markets.md).

## The two issuer risks

Some of the risk in a Stock Token loan has nothing to do with where the share trades. Temporal prices both pieces of it rather than looking away.

**Credit of the issuer.** The counterparty for every holder is Robinhood Assets (Jersey) Ltd in Jersey. In a failure, holders would get back what the custodian handed over, which may differ from the share's market price. The tier LTVs are already set to allow for that outcome. Telemetry shows the issuer's reserve status for any market where a proof-of-reserve feed is available.

**Freezing.** The issuer's terms let it freeze, suspend or restrict tokens in defined situations, even though the public documentation lists no on-chain freeze function. Before any Stock Token market opens, Temporal inspects the deployed bytecode for a blacklist, a forced-transfer power, or any role that can pause or freeze, and the result goes up on the risk page. If such a role turns up, it is handled as tail risk and priced into both the tier LTV and the cap for that token.

[The Stock Token issuer](../risk/issuer.md) goes into both in more detail.

## What is accepted now

Five names make up Tier A: the single stocks NVDA, AAPL and MSFT, and the SPY and QQQ funds. Each token's tier and cap are listed in [Tiers and LTV limits](tiers-and-ltv.md).
