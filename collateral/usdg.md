---
description: Why every Temporal loan is denominated in USDG, what it would take to add a second loan currency, and how the contracts reconcile 18-decimal collateral with a 6-decimal stablecoin.
---

# The loan currency: USDG

Every Temporal loan runs on one currency. Principal goes out in USDG, interest accrues in USDG, fees are taken in USDG, and liquidation auctions clear in USDG. It is the Global Dollar issued by Paxos.

## Reasons for choosing it

* **Minted on Robinhood Chain itself.** Lenders and borrowers never need a bridge between them.
* **Already the chain's lending dollar.** Robinhood Earn, the first lending product on the network, lends USDG through Morpho. Liquidity and integrations were in place before Temporal went live.
* **MiCA-regulated.** The EEA is Temporal's primary market, so a stablecoin under EU regulation matters.
* **It matches what idle funds hold.** Lender capital that is [parked between fills](../mechanics/parked-capital.md) sits in a whitelisted Morpho vault denominated in USDG.

## A market has exactly one loan token

`RiskConfig.setLoanTokenEnabled` switches a loan token on or off. `OracleGuard.configureFeed` binds each collateral token to one loan token, and any request naming a different one is rejected by the hub with `LoanTokenMismatch`. The currency is part of what a market is. A borrower does not pick it request by request.

## Reconciling decimals

USDG has 6 decimals and Stock Tokens have 18. The guard rescales Chainlink's answer so that it states the value of one whole collateral token in loan-token base units. The hub takes that price, multiplies it by the amount in escrow, and divides by ten to the power of the collateral's decimals, which it reads from `OracleGuard.collateralDecimals`:

```
value = amount * price / 10^collateralDecimals
```

From there on, interest, health factors and LTVs are all computed in units of the loan token. `test/Invariants.t.sol` in the [assurance suite](../architecture/assurance.md) exercises this arithmetic.

## A second loan currency

Since the loan token is baked into each market's identity, a new one would create its own isolated market and leave every existing loan alone. Two options are under review:

* USDe, which already trades on the chain.
* USDC over CCTP, once there is confirmation of its bridged liquidity.

Each needs three boxes ticked before it goes live: liquidity that has been verified, a review of any pause or blacklist powers built into the token, and a whitelisted vault to park it in. Enabling either one would go through a timelocked batch, the same route as any other parameter.
