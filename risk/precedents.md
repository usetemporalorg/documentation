---
description: Four on-chain credit failures (Maple, Goldfinch, Centrifuge, Edel Finance), how much each cost, and the Temporal design rule each one produced.
---

# Precedents and the rules they produced

Putting a loan on a blockchain changes how it settles. It does not change whether the borrower can pay. Between 2022 and 2026 a number of protocols blurred those two ideas, and the losses are on the record. Temporal treats that record as a specification. Each of the four cases below maps to a rule in the design.

## Three rules drawn from four cases

All four failures trace back to one of three choices: lending unsecured, depending on enforcement that happens off chain, or valuing something other than the asset actually held. Temporal rules out all three by construction.

1. **Overcollateralisation on every loan.** The collateral has to be liquid, on chain and oracle-priced.
2. **Contracts do the recovering.** The auction runs without anyone having to consent or cooperate.
3. **Only the escrowed token is priced.** Wrappers are never accepted, and Temporal layers extra checks over the Chainlink feeds.

Once those rules apply, what remains is issuer risk, price gaps during closed markets, the sequencer and the code itself. Other pages in this section cover each of those along with its control.

## Case by case

### Orthogonal Trading at Maple, late 2022

| | |
| --- | --- |
| Loss | About $36M (December 2022), nearly 30% of all Maple lending |
| What happened | Orthogonal Trading took uncollateralised loans from Maple pools, misstated its FTX exposure, and defaulted once FTX collapsed. |
| Lesson | Do not lend unsecured to a party whose books are closed to you. Maple now runs at around 165% collateralisation with collateral held in custody. |
| Temporal's rule | No loan comes into being until the collateral in escrow is worth more than the debt. Nobody is asked to disclose anything, because nothing depends on disclosure. |

### Goldfinch borrower defaults, 2023 onward

| | |
| --- | --- |
| Loss | About $18M between 2023 and 2026, spread over Lend East, Stratos and Tugende. GFI dropped 99.8%, and in June 2026 the platform entered maintenance mode. |
| What happened | Covenants enforced off chain were the only hold on these emerging-market borrowers. After the defaults, money came back late and incompletely; Lend East paid back roughly 42%. |
| Lesson | Covenants are beyond the reach of any chain. Off-chain recovery means years in court. |
| Temporal's rule | Recovery runs as a Dutch auction of about 45 minutes that any address can trigger. Enforcement is unnecessary because the contract already has the collateral. |

### Harbor Trade and ConsolFreight at Centrifuge

| | |
| --- | --- |
| Loss | About $4M in 2023, including the part borne by MakerDAO |
| What happened | A few obligors carried the trade-finance pools. When those obligors failed, redemptions stayed frozen for months. |
| Lesson | Concentration kills, and when a pool freezes everyone inside it is stuck at once. |
| Temporal's rule | Per-token caps hold concentration down. Each slice stands alone, so a bad position ties up only itself. There is no pool and no redemption queue, which leaves nothing in common that could freeze. |

### The wGOOGLx exploit at Edel Finance

| | |
| --- | --- |
| Loss | About $403K in bad debt, July 2026 |
| What happened | Chainlink's price for tokenised Google stock was right throughout. The failure lay in a wrapper token. Its exchange rate was inflated 78 times over, and that figure then got counted as collateral value. |
| Lesson | Price precisely the token in your hands. A derived rate is an attack surface. |
| Temporal's rule | The only feed `OracleGuard` consults is the one for the token held in escrow. Vault shares, wrappers and derived rates are never taken as collateral. See [How Temporal prices collateral](pricing.md) for how this works. |
