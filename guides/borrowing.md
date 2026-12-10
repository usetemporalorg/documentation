---
description: A walkthrough of borrowing on Temporal, from holding the right credential to getting your collateral back, covering the Borrow and Positions screens.
---

# Borrowing against Stock Tokens

Borrowing here follows a simple arc. First comes a signed request. Lenders fill it, the whole syndicate settles in a single step, and from then on the loan is yours to look after from the Positions screen. Rate and term are known up front, before you commit to anything. While the loan is open, your Stock Tokens sit in escrow inside the hub, a contract with no custodian behind it. The moment the last USDG of debt is repaid, they come back to you.

## Before you start

Three things have to be in place:

* **A Robinhood Chain wallet.** Use Robinhood Wallet or any other EVM wallet. Smart accounts built on 4337 or 7702 are fine too.
* **Stock Tokens** you are willing to put up as collateral.
* **A `BORROWER` attestation** held by that wallet. The KYC provider issues it after an eligibility check. You can confirm it arrived under Settings, in the list titled "Attestations for this wallet".

Who qualifies today: verified businesses, plus individuals classed as professional or high-net-worth clients, provided their jurisdiction is eligible. Retail access is opening one jurisdiction at a time, and only after the local consumer-credit position has been confirmed. See [Jurisdictions](../compliance/jurisdictions.md) for where things stand.

## Creating a borrow request

The Borrow screen holds one form, "Create a borrow request", and beside it a panel called "Fills and settlement".

1. **Connect.** Your Stock Token balances load automatically.
2. **Pick your collateral.** The Collateral selector lists each token alongside its tier. Under the amount you will see the oracle price and which session is running (regular, extended or closed). The Principal field shows the most the tier's LTV lets you draw. Max APR offers a suggested rate pulled from the live book for your chosen term.
3. **Fill in Principal, Term, Max APR (%) and Fill deadline (hours).** Max APR caps the rate you will pay. The shortest term is 7 days and the longest 90, with 14 and 30 in between. Your launch window is set by the fill deadline, which is how long lenders have to fill the request before it lapses. The default is 24 hours.
4. **Watch the numbers update.** LTV, the Origination fee and your starting Health factor are recomputed on every keystroke.
5. **Sign and post.** This produces an EIP-712 signature in the shape the hub expects. No gas is involved.
6. **Track fills.** In "Fills and settlement", each open request shows how much is covered, as a bar, next to its blended APR. Standing and targeted offers are matched by the relayer as they arrive, and every slice is listed with the lender, how much they filled and at what APR. You are not committed to anything before coverage reaches 100 percent.
7. **Settle.** A single transaction passes the matched offers to `CreditHub`. Collateral moves into escrow and USDG lands in your wallet, net of the origination fee, which comes out of the principal. On a smart account, the approval and origination travel together as one user operation. You can also hit Cancel, which sits beside Settle for as long as the request is open.

## Looking after the loan

Your loans are listed on the Positions screen under "Loans you took". On each card: Debt, Accrued interest, Health factor, slice count, blended rate, term, time left until maturity, and the collateral's oracle status.

| What you want | Where to do it | What changes |
| --- | --- | --- |
| Top up collateral | The "Add collateral" field | Health factor improves. |
| Pay some of it back | Enter less than the full amount in "Repay" | Principal on every slice drops pro rata, and health factor improves. |
| Close it out | Use Max in Repay | Principal and interest are cleared in one transaction and the escrow is returned. |
| Roll it over | Before maturity, call `openRefinance` on the rollover auction | A rate auction opens at your blended APR and climbs until a new syndicate refinances it for another term. |

Early repayment is allowed at any point. Be aware of the three-day minimum on interest: close a loan a few hours after opening and you still pay three days of interest. Rollover gets its own page, [Maturity, grace and rollover](../mechanics/maturity-and-rollover.md).

## Alerts

Set up alert channels and you will hear about:

* a health factor below 1.10,
* a closed-market health factor nearing the threshold as the market approaches its close,
* maturity coming up,
* lenders entering a rollover auction you opened,
* an oracle pause for a corporate action, or a pause on the market.

## Maturity

Maturity opens a 24-hour grace window in which repayment is still possible. If the loan has been neither repaid nor rolled over by the end of it, it defaults and the collateral can be sold in a Dutch auction. Sale proceeds pay off the debt and penalty first. Whatever remains is yours.

## Falling prices

If your health factor slips under 1.0, any keeper may open the Dutch auction. Pricing opens above the oracle level and walks down toward a floor. Proceeds first cover what you owe plus a penalty of 3 percent, and the rest is returned to you. At weekends the closed-market haircut lowers liquidation LTV and puts a bound on the floor, so plan your margin around a closed market. [Health and auctions](../mechanics/health-and-auctions.md) has the details.

## What it costs

| Fee | Amount | When |
| --- | --- | --- |
| Origination | 0.25% of the principal | At settlement, deducted from principal |
| Rollover | 0.10% of the principal | When a rollover auction clears |
| Liquidation penalty | 3% of debt | Only if the loan is liquidated |

## Tips

* Stay well below the tier maximum. Max LTV and liquidation LTV are separated by a gap, and that gap is your only buffer.
* Look at your closed-market health factor ahead of Friday's close rather than on Monday.
* Hold a little spare USDG. A partial repayment is usually the cheapest way to lift your health factor.
* You never need to do anything about splits or dividends. The token's multiplier takes care of them.
