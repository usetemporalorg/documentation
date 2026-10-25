---
description: On Robinhood Chain, Temporal pairs borrowers holding tokenized stocks with lenders of USDG, at a rate and duration both parties lock in up front, through contracts that never take custody of funds.
---

# Welcome to Temporal

Temporal lets two parties lend to each other without a pool between them. On one side, someone holding Robinhood Stock Tokens wants USDG. On the other, lenders pick the requests they like and quote their own rate. Once terms line up, a contract locks the collateral in escrow, sends the principal to the borrower and tracks the loan until it closes. The rest of this documentation explains how that happens safely.

## Who this is for

Lending against a portfolio of securities is old business. Private banks call it a Lombard loan or a margin loan. Temporal brings that loan on-chain, using Robinhood Stock Tokens (tokenized AAPL, NVDA, SPY and plenty more) as collateral and USDG as the currency of every loan.

Price comes from the participants, not from a curve. The borrower sets the most they will pay, every lender sets the least they will accept, and a loan forms where those two meet. One lender may take a request on its own, or several may split it as a syndicate in which each holds a slice.

At no point does Temporal hold funds. USDG stays in the lender's wallet until the moment of origination. The collateral goes into an immutable escrow contract with no admin over it. If a loan goes bad, that same contract sells the collateral through a Dutch auction with a descending price, and no court is ever needed.
