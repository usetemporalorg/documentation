---
description: On Robinhood Chain, Temporal pairs borrowers holding tokenized stocks with lenders of USDG, at a rate and duration both parties lock in up front, through contracts that never take custody of funds.
---

# Welcome to Temporal

<figure><img alt="The Temporal mark" src=".gitbook/assets/logo-mark.png" width="168"><figcaption>The Temporal mark: aqua, teal and pale blue lenses layered into a single circle.</figcaption></figure>

Temporal lets two parties lend to each other without a pool between them. On one side, someone holding Robinhood Stock Tokens wants USDG. On the other, lenders pick the requests they like and quote their own rate. Once terms line up, a contract locks the collateral in escrow, sends the principal to the borrower and tracks the loan until it closes. The rest of this documentation explains how that happens safely.

## One month of credit, step by step

Take someone who owns tokenized shares, needs cash for thirty days and does not want to sell. Across from them is a lender looking for a predictable return over the same period, secured by an asset with a clear price. This is the sequence Temporal runs for them.

1. **Request.** The borrower publishes a borrow request. It states which collateral token and how much of it, the principal, the maximum APR, how long the loan runs, and a launch window that closes the request to new fills once it passes.
2. **Offers.** Lenders respond with lend offers, each signed off-chain using EIP-712 and each carrying its own rate.
3. **Fill.** Once the offers add up to the request, the borrower sends them to the hub together in a single transaction. CreditHub checks every signature and the eligibility of everyone involved, moves the collateral into escrow, routes each lender's USDG to the borrower and mints one slice token per lender.
4. **Accrual.** From origination to maturity, interest accrues at the rate everyone agreed.
5. **Close.** Maturity ends in one of three ways. The borrower repays. Or a rollover auction hands the loan to new lenders at a rising rate. Or, if the borrower defaults, a Dutch auction sells the collateral.

Lenders do not have to leave cash idle while they wait for a match. Those who opt in have their USDG placed in a Morpho money market already running on the chain, where it remains until the hub pulls it into a loan.

## Who this is for

Lending against a portfolio of securities is old business. Private banks call it a Lombard loan or a margin loan. Temporal brings that loan on-chain, using Robinhood Stock Tokens (tokenized AAPL, NVDA, SPY and plenty more) as collateral and USDG as the currency of every loan.

Price comes from the participants, not from a curve. The borrower sets the most they will pay, every lender sets the least they will accept, and a loan forms where those two meet. One lender may take a request on its own, or several may split it as a syndicate in which each holds a slice.

At no point does Temporal hold funds. USDG stays in the lender's wallet until the moment of origination. The collateral goes into an immutable escrow contract with no admin over it. If a loan goes bad, that same contract sells the collateral through a Dutch auction with a descending price, and no court is ever needed.

## Where pooled lending falls short

A pool works well when the collateral is deep and liquid. It works badly for a single company's shares, for a token with shallow DEX liquidity, for a weekend when the exchange is shut, or for a token that tracks a private company. Each of those needs pricing loan by loan and a term with a real end date. That is the territory Temporal covers.

| | RWA money market built on a pool | Temporal |
| --- | --- | --- |
| Who sets the rate | A utilisation curve, so it floats | The borrower and lenders, locked for the whole term |
| When the loan ends | Whenever someone chooses to close it | At maturity, with extension possible through a rollover auction |
| Collateral accepted | A small set of liquid assets, each tightly capped | Any Stock Token that has an oracle price, including the long tail |
| Who carries the risk | Every supplier jointly | Just the lender or syndicate funding that loan |
| Who absorbs bad debt | Every supplier | The lender who priced that particular loan |
| Unlent capital | Earns the pool's rate | Sits in a Morpho vault until matched |
| How collateral is recovered | Dumped into whatever DEX liquidity exists | A Dutch auction that cannot fall below a set floor, or the lender takes the collateral itself |

## The essentials

| Item | Detail |
| --- | --- |
| Network | Robinhood Chain (chain ID 4663), built on Arbitrum Nitro as an L2 |
| Currency of every loan | USDG (Paxos Global Dollar) |
| Collateral | Robinhood Stock Tokens |
| Roadmap | Less liquid Stock Tokens first, followed by tokenized treasuries and fund shares; details in the [Flight plan](roadmap/flight-plan.md) |
| Structure | Fixed rate and fixed term; a single request can be split among any number of lenders |
| Custody | None held by Temporal. Principal moves only at origination and collateral sits in immutable escrow |
| Default handling | A contract-run Dutch auction, without legal proceedings |

## Lines Temporal does not cross

* No loan is ever written without full collateral. Unsecured credit and undercollateralised credit are both off the table.
* Temporal operates no pooled vaults of its own.
* Rates are never subsidised with token emissions. $TEMPORAL exists, yet the protocol earns from explicit fees, as described in [How Temporal earns](resources/revenue.md).

## About the name
The name points to time. A loan's rate and maturity are set at origination and stay put for the entire term, whatever the market does. Each loan also leaves a timeline anyone can trace, since every action is written to Robinhood Chain with its block number and time, and the Explorer displays the complete public history of every loan.

## Where to go next

* **First visit?** Start with [why this market works now](orientation/the-moment.md) and [the rules that shape the design](orientation/eight-rules.md), and keep [the glossary](orientation/vocabulary.md) open alongside.
* **Mechanics.** Read [the walkthrough](mechanics/tour.md) first, followed by [loan states](mechanics/loan-states.md), [origination](mechanics/offers-and-origination.md) and [health and auctions](mechanics/health-and-auctions.md).
* **Risk.** Go to [the risk register](risk/register.md) and [earlier failures we learned from](risk/precedents.md).
* **Building on Temporal.** Check the [system map](architecture/system-map.md), [contract reference](architecture/contracts.md) and [build and deploy notes](architecture/build-and-deploy.md).
* **Using the app.** Work through the [borrower guide](guides/borrowing.md) and [lender guide](guides/lending.md), and open [the Explorer guide](guides/explorer.md) to look at other people's loans.
