---
description: Compiling and testing the Temporal contracts, what the deploy script does and in which order, its environment variables, quirks of Robinhood Chain, and where live addresses are recorded.
---

# Build, test and deploy

Everything below happens inside `contracts/`, which is a Foundry project. Compiler settings are pinned in `foundry.toml`: Solidity 0.8.26, Cancun as the EVM target, via-IR on. Instead of git submodules, dependencies come in through soldeer: OpenZeppelin at 5.2.0 and forge-std at 1.9.7.

```bash
cd contracts
forge soldeer install
forge build
forge test -vv
```

## The address file

For chain 4663 (Robinhood Chain), `contracts/deployments/4663.json` is the one authoritative list of deployed addresses. The platform carries the same addresses in its `deployment` parameter row, and the Explorer's parameters panel shows the hub's address. If an address is not in that file, do not trust it. Every deployment has its source verified on Blockscout. Related reading: [Network parameters](../chain/parameters.md), plus [Reading the Explorer](../guides/explorer.md).

## The test suite

`forge test` runs 139 tests from eight files, grouped into nine suites. All of them build on `Base.t.sol`, a fixture that deploys the full stack against mocks and generates signed offers and requests.

| File | Covers |
| --- | --- |
| `Origination.t.sol` | A loan funded by three lenders; each tier's LTV ceiling; ineligible borrowers and lenders; APR above the borrower's maximum; cancelled offers; one standing offer filling two loans; requests sent by a relayer; the per-token exposure cap; a pause by the guardian; fills drawn from reserve capital; request replay; the slice cap; transfer gating on slices; sequencer grace; overflow guards |
| `Repayment.t.sol` | Per-slice interest accrual; repayment by a third party; the minimum interest period; partial and full repayment; adding collateral; repaying during grace, while origination is paused, and after a failed rollover |
| `LiquidationAuction.t.sol` | Health factor as a function of price; a full Dutch auction ending in the proceeds waterfall; partial buys; liquidator permissions; default once grace expires; sequencer grace; an oracle pause; session-dependent staleness and silent feeds; the closed-market haircut, the closed floor and lender opt-outs; move-cap checkpoints; in-kind payouts; mandatory stream reports; pausing, plus restarting a stalled auction |
| `RolloverMarket.t.sol` | Who may open a rollover and at what point; the linear rate climb; clearing to a new syndicate; failure leading to default; offers above the live rate; borrower cancellation; capacity returned after failure or liquidation; the acceptance cap |
| `RiskConfig.t.sol` | Bootstrap and timelock; stale batches; what the guardian cannot do; parameter validation; expired and revoked attestations; issuer removal; slice transfer gating; fee vault withdrawals; one-time wiring |
| `OracleGuard.t.sol` | Feed configuration and what it rejects; the quote token; sequencer feed rounds; stream reports that are fresh, stale, lacking a timestamp, future-dated or divergent; prices that become zero once rescaled |
| `Reserve.t.sol` | Reserve deposits and withdrawals including yield; overdraw protection; hub-only entry points; removing a vault from the whitelist without locking funds |
| `Invariants.t.sol` | A handler-driven invariant on the loan ledger, plus fuzzing of partial repayments, syndicate splits and liquidations |

Fuzz runs, mutation tests, fork tests, formal proofs and external audits are all described on the [Assurance](assurance.md) page.

## Deploying

Copy `.env.example` to `.env`. At a minimum it needs `PRIVATE_KEY` and `ROBINHOOD_RPC`; official RPC URLs are listed at docs.robinhood.com/chain. A live network additionally requires `USDG`, `STOCK_TOKEN`, `STOCK_FEED` and `VAULT`. Then:

```bash
source .env
forge script script/Deploy.s.sol --rpc-url robinhood --broadcast --verify
```

One command runs the full deployment, in five stages:

1. Deploys `RiskConfig`, `PermissionRegistry`, `CredentialRegistry`, `OracleGuard`, `SliceNote`, `FeeVault`, `CreditHub`, `LiquidationAuction` and `RolloverMarket`.
2. Writes the starting configuration while `RiskConfig` is still bootstrapping: `CredentialRegistry` as the eligibility adapter, the permitted attestation issuers, tiers 1 to 3 (labelled A to C in the interface), a first collateral token and its exposure cap, USDG as an enabled loan token, four allowed terms measured in days (7, 14, 30, 90), the loan, auction, rollover and fee parameters, and the whitelisted vault.
3. Registers the collateral's feed with the guard, plus the Chainlink sequencer uptime feed when one is provided.
4. Deploys `ReserveAdapter`, then calls `SliceNote.setDesk`, `ReserveAdapter.setDesk` and lastly `CreditHub.wire(liquidationAuction_, rolloverMarket_, reserve_)`.
5. Calls `finishBootstrap()` if asked to, and starts the two-step handover of ownership to the governance multisig, which completes it with `acceptOwnership()`.

Addresses are written to `contracts/deployments/<chainId>.json` under the keys `chainId`, `RiskConfig`, `PermissionRegistry`, `CredentialRegistry`, `OracleGuard`, `SliceNote`, `FeeVault`, `CreditHub`, `LiquidationAuction`, `RolloverMarket`, `ReserveAdapter`, `StockToken`, `StockFeed`, `USDG` and `Vault`. The platform and all seed scripts take their addresses from that file.

### Variables the script reads

| Variable | Purpose |
| --- | --- |
| `PRIVATE_KEY` | Deployer wallet; it owns `RiskConfig` until `GOV` accepts ownership |
| `ROBINHOOD_RPC`, `ROBINHOOD_TESTNET_RPC` | RPC endpoints behind the `robinhood` and `robinhood_testnet` aliases |
| `USDG`, `VAULT`, `STOCK_TOKEN`, `STOCK_FEED` | Loan token (USDG); reserve capital vault (ERC-4626); tier 1 collateral token; its Chainlink price feed |
| `SEQUENCER_FEED` | Address of Chainlink's L2 Sequencer Uptime Feed; skipped when empty |
| `MARKET_STATUS_SOURCE` | A contract exposing `marketStatus()` for session classification; when empty, the guard uses its built-in weekly schedule |
| `STREAM_ADAPTER` | Adapter that auction pricing calls for Data Streams verification; when empty, pricing relies on Data Feeds alone |
| `STALENESS_CLOSED`, `STALENESS_EXTENDED`, `STALENESS_REGULAR` | Per-session maximum price age in seconds; defaults 345600, 7200 and 3600 |
| `MOVE_CAP_WINDOW` | Length in seconds of the checkpoint window for the 25 percent move cap; default 3600 |
| `GOV`, `GUARDIAN` | Governance multisig and pause-key holder; both default to the deployer |
| `TIMELOCK_DELAY` | Seconds, default 3600. Once bootstrap is over it can never go below 3600 |
| `ATTESTATION_ISSUER` | KYC signer permitted to write attestations; defaults to the deployer |
| `FINISH_BOOTSTRAP` | `true` ends bootstrap at the last step, so all later changes go through the timelock |
| `DEPLOY_MOCKS` | `true` substitutes mocks for any empty dependency; defaults on for every chain except 4663 |
| `BLOCKSCOUT_API_KEY`, `ROBINHOOD_TESTNET_BLOCKSCOUT_API`, `ROBINHOOD_BLOCKSCOUT_API` | Verification key (set to `unused`) and endpoints |

### Additional scripts

For testnets there is a lighter script, `DeployCore.s.sol`. It deploys `RiskConfig`, `CreditHub` and `LiquidationAuction` along with their dependencies, and skips `RolloverMarket`, `ReserveAdapter` and `FeeVault`.

Seed scripts populate a deployment with activity. Against a full deployment, use `Seed.s.sol` and `SeedDeep.s.sol`. `SeedDeep.s.sol` shortens the timelock delay to a single minute; run `SeedExecute.s.sol` roughly a minute later and it executes a queued change and restores the one hour delay. For a core-only deployment the equivalents are `SeedCore.s.sol`, `SeedMore.s.sol` and `SeedResume.s.sol`.

## Notes for Robinhood Chain testnet (46630)

* `CreditHub` sits about 125 bytes under the 24,576-byte EIP-170 limit, so run `forge build --sizes` after any change to the hub. Past the limit, a deploy only goes through with `--code-size-limit 1000000` (on a local fork under Anvil, `--disable-code-size-limit` instead). Needing either flag is a signal to shrink the hub, not to keep the flag.
* Verification uses Blockscout, not Etherscan. Pass these flags at deploy time, or verify later by adding them to a resumed run:

  ```bash
  --verify --verifier blockscout --verifier-url https://explorer.testnet.chain.robinhood.com/api/
  # after the fact, add as well:
  --broadcast --resume --private-key $PRIVATE_KEY
  ```
* Use `--slow` and `--gas-estimate-multiplier 200`. L1 calldata is billed as extra gas units, so forge's simulated gas limits come up short for the heavy calls. Doubling them and sending one transaction at a time fixes it.
* Set `GOV`, which makes the run's final step a handover offer of `RiskConfig` to the multisig, and `FINISH_BOOTSTRAP=true` so all later changes wait on the timelock.

## Running locally

Against Anvil, leave every dependency address blank and the script deploys mocks instead. You get a six-decimal USDG, a Stock Token called `NVDAx`, a mock vault implementing ERC-4626, and a mock Chainlink aggregator whose answer is set to 176.40 (eight decimals). If the deployer doubles as the attestation issuer, the deployer additionally receives `RELAYER`, `LIQUIDATOR`, `BORROWER` and `LENDER_PROFESSIONAL`. A complete loan lifecycle then looks like this:

1. Give a lender mock USDG and a borrower mock Stock Tokens, and have both approve `CreditHub`.
2. Sign a `LendOffer` as EIP-712 typed data. The domain uses name `Temporal`, version `1`, the chain id Anvil reports, and `CreditHub` as the verifying contract.
3. From the borrower, call `originate(request, "", [offer], [signature])`.
4. Inspect `debtOf`, `healthFactor`, and the `SliceNote` balance.
5. Finish with `repay`, or drop the price via `MockAggregatorV3.set()` and open an auction with `LiquidationAuction.startAuction`.

Production deployments never include mocks. For what each live contract does, see [The contract set](contracts.md).
