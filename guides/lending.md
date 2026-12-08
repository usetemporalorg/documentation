---
description: Posting standing and targeted offers on the Lend screen, what each of the three offer flags does, and how a slice pays you back.
---

# Lending on your own terms

There is no shared pool on Temporal. You decide the collateral, your maximum LTV, your rate and your term, and every position stands on its own. If someone else prices a loan badly and it fails, they carry that loss, not you.

## Eligibility

The `LENDER_PROFESSIONAL` attestation is issued to professional clients: market makers, family offices, crypto credit funds and similar firms. Retail lenders are being admitted one jurisdiction at a time where the rules allow it. Check [Jurisdictions](../compliance/jurisdictions.md) for the latest.

You will also need a Robinhood Chain wallet and USDG in one of two places. Either approve it to `CreditHub` (Permit2 works), or keep it in the whitelisted Morpho vault, which means your offers will carry `parkIdle`.

## The Lend screen

Three numbers run across the top: Lend capacity, Open requests and Open demand. Below them, "Open borrow requests" serves as the order book, filterable by collateral and term. Each row shows the borrower address, collateral and tier, principal, LTV, Max APR, term and the time remaining in the launch window.

### Targeted offers
Press "Make offer" on a row and the form becomes a "Targeted offer". Request, collateral and term are locked, and APR is prefilled with the borrower's maximum. Signing is the whole step. The offer is live from that point and costs you no gas.

### Standing offers
By default the form opens on "Post a standing offer". Target a whole tier ("Whole tier") or one token ("This token only"). Then set APR, a principal cap, a minimum fill, a maximum LTV no higher than the tier limit, the term, and an expiry in days. Think of it as a resting limit order: requests fill against it until capacity is used up or it expires. Standing offers supply most of the book's depth and are the usual tool for professional lenders.

### Flags

Three toggles sit at the foot of the form. Each sets one bit in your offer's `flags` field.

| Toggle | Flag | What it does |
| --- | --- | --- |
| Take collateral in kind | `selfLiquidate` | On liquidation you get collateral, valued at the oracle price and capped at your slice's share of the escrow, instead of waiting for auction proceeds. |
| No closed-market liquidation | `noClosedMarketLiquidation` | Auctions opened while equity markets are closed leave your slice out. You keep the gap risk. |
| Park idle capital | `parkIdle` | Unmatched USDG stays in the Morpho vault. At origination the hub withdraws just the filled amount. |

After "Sign and post offer", you will find the offer in "Your offers", listing market or tier, remaining capacity, APR, term, expiry and status. Targeted offers carry a "targeted" badge.

## Slices

Each fill creates a slice, delivered to you as a slice token. "Slices you hold" on the Positions screen shows, per slice: the loan and collateral, your principal and APR, interest accrued to date (this builds up every second at your APR), and the loan's health factor, status and maturity. It also shows if the market for the collateral is open, the age of the oracle price, any rollover auction in progress, who your co-lenders are, and the borrower's other slices.

## Getting paid

| Event | Your payout |
| --- | --- |
| Full repayment | Principal plus your slice's interest, less the 10 percent protocol share, paid inside the borrower's repayment transaction. |
| Partial repayment | Your principal drops by your slice's share of what was repaid. |
| Rollover clears | Everything you are owed, principal and accrued interest, once the new syndicate funds. Accept the new rate and you remain in the loan. |
| Liquidation | Your pro rata share of sale proceeds and penalty, or the collateral directly if `selfLiquidate` was set. |

## Rollover auctions
A borrower who calls `openRefinance` starts a rate at the loan's blended APR that climbs for 4 hours toward a ceiling 4 points above it. Accept whenever you are happy with the rate, by signing a lend offer priced at or below where the rate currently is. You can also set a rate limit with a keeper, which stops a rollover you would have joined from slipping by while you are away.

## Cancelling

Cancel from the "Your offers" table. Under the hood, `cancel(nonce)` sets one bit in your nonce bitmap and kills every offer that used that nonce. `cancelWord` retires up to 256 nonces in a single call. Offers also die by themselves at expiry.

## Temporal's cut

* 10 percent of your interest, deducted from each payout.
* 5 percent of the yield on parked capital, once that fee is switched on through the timelock.

## Advice

* For more margin than the tier default, set `maxLtvBps` below the tier maximum.
* Judge Tier C tokens one at a time. Before lending, look at DEX depth and at the auction history on the public risk page (Telemetry).
* Only set standing-offer expiries you are comfortable honouring. A 90-day offer at a stale rate has a habit of filling exactly when you least want it to.
* Happy to hold the stock? Set `selfLiquidate`. Never want your slice sold on a weekend? Set `noClosedMarketLiquidation` and charge for the gap risk in your APR.
