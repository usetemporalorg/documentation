---
description: Three conditions had to line up before lenders could form syndicates around loans backed by tokenized real-world assets, and in 2026 they finally did.
---

# Why this market works in 2026

Temporal depends on three things being true at once. First, tokenized stocks needed to be an ordinary on-chain asset with a price that a contract can trust. Second, people needed to want to borrow against RWAs in real volume. Third, the lending designs already out there needed to leave a gap for something built differently. None of the three was in place in 2024. All three are in place now.

## The gap pools leave open

Nearly every on-chain loan against RWAs today goes through a pool: Aave Horizon, Morpho vaults, Kamino and others. The pool model has three built-in limits, and no amount of parameter tuning removes them:

* A single utilisation curve sets the price for every borrower, whatever collateral they bring.
* When one loan goes bad, the whole supplier base shares the loss.
* Anything without deep liquidity ends up excluded or held under a tight cap.

For treasuries or index ETFs, these limits hardly matter. For someone who holds one mid-cap stock token and wants 30 days of credit at a rate a specific lender is willing to offer, they matter a great deal. That person needs a price set for their loan alone, a term with an end date, and risk that stays with whoever agreed to take it. Temporal was designed for exactly this case, and [the design rules](eight-rules.md) go through how, rule by rule.

## What changed in July 2026

On 1 July 2026, Robinhood Chain went live on mainnet. Nowhere else does a regulated broker issue tokenized stocks on an L2 as plain ERC-20s, each backed one to one, priced by Chainlink feeds 24/5, with ERC-4337 account abstraction and permissionless contract deployment. In Robinhood's own words the tokens suit "lending pools and trading collateral", and the full case is in [why Robinhood Chain](../chain/the-case-for-robinhood-chain.md).

## Size of the tokenized stock market

Leaving stablecoins aside, transferable RWAs on public chains were worth about $7.9B at the close of 2024, about $21B as 2026 opened, and about $38.7B today. Within that total, tokenized stocks have grown faster than anything else: from roughly $424M in mid-2025 to roughly $2.59B in August 2026. Different sources disagree by around 20 percent, mostly over whether non-transferable assets belong in the count.

| Asset class | Transferable on-chain value | Notes |
| --- | --- | --- |
| **Tokenized stocks** | **~$2.6B** | Issuers include Robinhood, Coinbase and Binance; Ondo Stocks above $1B TVL; xStocks above $25B in cumulative volume |
| Tokenized US Treasuries | ~$16.0B | USYC $2.9B, BUIDL $2.8B, USDY $2.2B, BENJI ~$2.4B |
| Tokenized credit | ~$7.5B distributed | Closer to $35B if you add "represented" assets that are not transferable, such as Figure HELOCs |
| Commodities | ~$3.1B | XAUT, PAXG |
| Real estate | ~$175M | |
| Private equity and VC | ~$1.6B | |
| Stablecoins | ~$303B | The settlement rail every other category runs on |

Data from rwa.xyz, as of 28 August 2026.

## Who is borrowing

Total DeFi deposits shrank by about 15 percent over the year. Over the same stretch, RWA deposits into DeFi lending moved the opposite way, tripling to $7.4B (CoinShares, Q2 2026).

* **Aave Horizon**: roughly $540M supplied and $163M borrowed by mid-2026 against treasury and CLO tokens, on a permissioned basis.
* **Morpho**: RWA deposits climbed from close to zero to about $400M over 2025 and by March 2026 stood near $875M on Avalanche. Between $80M and $90M is already at work on Robinhood Chain.
* **Stock-token collateral on Solana** (Kamino, Jupiter Lend): about $53M by late July 2026. That small number reflects market structure rather than weak demand, since pooled venues must cap any single stock tightly.

To put this in context, US margin debt by itself exceeds $900B. Securities-backed lending across the world is measured in trillions, and private banks and prime brokers provide almost all of it to high-net-worth clients.

## What the last cycle taught

Earlier attempts at RWA credit made the failure modes obvious. Lenders extended unsecured credit to borrowers nobody could inspect. They relied on covenants no chain could enforce. They concentrated on a few obligors. They accepted wrapper prices that could be pushed around. Temporal writes only overcollateralised loans backed by liquid, oracle-priced collateral that lives on-chain, and it recovers through a liquidation the contract runs, not through a lawsuit. [The precedents behind the design](../risk/precedents.md) take each case in turn.
