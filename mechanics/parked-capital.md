---
description: How ReserveAdapter puts a lender's unmatched USDG to work in a Morpho vault from the whitelist, and how the hub pulls it back out in the same transaction as the fill.
---

# Earning yield while offers wait

A standing offer is only useful if the money is there the moment a borrower arrives. Idle USDG in a wallet earns nothing in the meantime. Temporal takes its cue from Morpho Optimizer's design on Aave and Compound: unmatched capital earns the pool rate, and matched capital earns the rate agreed peer to peer.

## The parking flow

1. The lender sets `parkIdle` on their offers and approves `ReserveAdapter` to spend USDG.
2. The lender calls `deposit(assets)`. The adapter puts the USDG into the whitelisted USDG vault on Morpho Blue (ERC-4626, on Robinhood Chain) and records the resulting vault shares against the lender in its `shares` mapping. The vault sees the adapter as its depositor; `balanceOf(lender)` reports each lender's parked amount in USDG.
3. The relayer counts that parked balance as capacity behind the lender's standing offers.
4. When an offer fills, or a rollover auction acceptance happens, the hub calls `withdrawFor` for exactly the fill amount. The vault withdrawal, loan creation and borrower payout share one transaction.
5. Repayment or liquidation proceeds for a park-flagged slice go back through `depositFor`, straight into the vault.

To leave, a lender calls `withdraw(assets, to)`, or `withdrawAll(to)` to redeem every share and close out cleanly with no dust.

## Which vaults qualify

The adapter deposits only into vaults approved through `setVaultWhitelisted` on `RiskConfig`. One vault is approved right now, an established USDG vault run by a conservative curator. Adding a vault is a timelocked change with a published rationale, following the process in [How parameters change](../transparency/parameter-changes.md). The adapter's vault address is immutable, and once the hub's adapter is connected it is fixed, so parked money cannot be quietly redirected.

The whitelist is checked on every deposit. Removing a vault blocks new deposits but keeps every withdrawal path open, so a retired vault never traps funds. A park-flagged slice repaid after its vault was delisted goes directly to the lender's wallet, and the adapter emits `ParkingSkipped`.

## What you take on by parking

Parking is opt-in because it adds risk that the core protocol does not have.

* **The vault itself.** Losses in the Morpho markets where the vault allocates, and the curator's choices, fall on the lender.
* **Withdrawal liquidity.** If the vault lacks liquidity when a match comes in, the fill fails and reverts. To prevent that, the relayer tracks vault liquidity and will not propose a slice the vault cannot cover.
* **One more contract.** Origination runs through an extra contract. It is small and in scope for every audit, and its asset movements are limited to three: deposits into the vault, payments to the lender, and transfers to an address the hub names.

## The yield fee

`RiskConfig` stores `idleYieldShareBps` = 500, a 5% share of vault yield, but no contract reads it yet. Parking stays free until a timelocked change switches it on. It appears as a scheduled fee on the [fees page](fees.md).

## Limits on the adapter

* It can send capital to three places only: the whitelisted vault, the lender, and whatever fill address the hub supplies.
* It cannot rehypothecate the vault shares in its custody.
* It cannot change vaults. A new vault needs a new whitelist entry, passed through the timelock and logged by `ParamChanged`.
