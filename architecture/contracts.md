---
description: Reference for Temporal's contracts on Robinhood Chain, setting out each contract's powers and the functions, events, flags and roles an integration depends on.
---

# The contract set

Every line of Temporal's on-chain code sits in a single Foundry project under `contracts/` in the repository, built for Robinhood Chain (chain ID 4663). This page describes the behaviour of the deployed contracts. Compiling, testing and looking up live addresses are covered in [Build and deploy](build-and-deploy.md).

{% hint style="info" %}
Toolchain: Solidity 0.8.26 targeting the Cancun EVM, via-IR enabled, the optimizer at 100 runs, built on OpenZeppelin 5.2. Each deployment's source is verified on Blockscout. For tests, audits and production safeguards, see [Assurance](assurance.md).
{% endhint %}

## Design rules

* **No upgrades, no operator.** Nobody holds special powers over `CreditHub`, `QuoteBook`, `SliceNote`, `LiquidationAuction` or `RolloverMarket`, and none of them can be upgraded. Changes ship as a new deployment, while loans that began on an earlier one finish there.
* **Logic is separate from configuration.** Anything governance may tune is held in `RiskConfig`, behind a timelock.
* **Each pair of tokens is its own market.** Tier, exposure cap and feed settings are resolved per collateral token, and the loan has to be in the token that the collateral's feed quotes in.
* **Built around Arbitrum Nitro.** All time comes from `block.timestamp`, offer calldata is kept compact, and every public entry point can still be reached via the L1 delayed inbox.

## Inventory

| Contract | Job | Power to change it |
| --- | --- | --- |
| `CreditHub` | Verifies offers, escrows collateral, disburses principal, tracks each loan and slice, processes repayment, and offers the hooks that the two auctions call | Nobody, apart from one `wire()` call |
| `QuoteBook` | Base contract of the hub. Holds the EIP-712 domain (name `Temporal`, version `1`), a nonce bitmap for each maker and a cumulative fill per offer digest; verifies ECDSA and EIP-1271 signatures | Nobody |
| `LiquidationAuction` | Descending-price sale of collateral, including restarts, in-kind settlement and closed-market opt-outs for lenders | Nobody |
| `RolloverMarket` | Rising-rate rollover auction; holds lender acceptances until the auction clears, fails or is cancelled | Nobody |
| `OracleGuard` | Per-token Chainlink feed with an optional Data Streams adapter; enforces staleness, session, sequencer, pause and move-cap checks | Feed configuration is set by governance |
| `PermissionRegistry` | Forwards each role lookup to the adapter that `RiskConfig` names | Swapping the adapter is timelocked |
| `CredentialRegistry` | Default adapter: an EAS-style record store written by approved issuers | Changing issuers is timelocked |
| `SliceNote` | Each slice is its own ERC-721 in the "Temporal Slice Note" (`TMSN`) collection; it can only be sent to an eligible lender | Base URI is set by governance |
| `ReserveAdapter` | Parks idle lender USDG in one whitelisted ERC-4626 vault and withdraws it just in time | Tied to a single vault when deployed |
| `RiskConfig` | All parameters, the timelock, the guardian pause, plus the bootstrap flag | Bootstrap: the owner. Afterwards: the timelock, from `finishBootstrap()` on |
| `FeeVault` | Collects protocol fees | Withdrawals are made by governance |

Three libraries support these contracts. `LoanTypes` declares the data types (structs, enums, flag bits) and also contains `Permissions`, the library of role ids. `QuoteHash` performs EIP-712 hashing and computes the rollover key. `InterestMath` accrues per-second simple interest on principal alone, so interest never compounds.

## Signed structs

`LoanTypes` declares both message types and `QuoteHash` hashes them. Field order in each type string matches the struct exactly, and `Side` goes into the hash as a `uint8`.

```solidity
struct LendOffer {
    address maker;
    Side    side;            // the hub only fills Lend
    address collateralToken; // a specific token, or address(uint160(tier)) to accept any token in that tier
    address loanToken;
    uint256 principalMin;    // minimum fill, waived when the fill uses up the offer
    uint256 principalMax;
    uint16  aprBps;
    uint16  maxLtvBps;       // highest loan-to-value the lender agrees to fund
    uint32  termSeconds;
    uint40  expiry;
    uint256 nonce;           // used to cancel; filling does not consume it
    bytes32 salt;
    bytes32 requestId;       // zero = open to any request; a request digest = that request only; rolloverKey(loanId) = that rollover only
    uint8   flags;
}

struct BorrowRequest {
    address borrower;
    address collateralToken;
    address loanToken;
    uint256 collateralAmount;
    uint256 principal;
    uint16  maxAprBps;
    uint32  termSeconds;
    uint40  fillDeadline;    // the Launch window
    bytes32 salt;
}
```

### Offer flags

Flags are chosen by the lender on the offer and copied onto the slice that the offer funds.

| Constant | Bit | Effect |
| --- | --- | --- |
| `FLAG_SELF_LIQUIDATE` | 1 | In a liquidation this lender receives collateral at the guard's price rather than a share of auction proceeds, capped at the slice's principal-weighted share of escrow |
| `FLAG_NO_CLOSED_MARKET_LIQUIDATION` | 2 | Excludes the slice from any auction that starts while equity markets are closed |
| `FLAG_PARK_IDLE` | 4 | The slice is funded out of, and repaid into, the vault behind `ReserveAdapter` |

### Enums

`LoanStatus` uses `None` for ids that were never issued. The other six states split into three groups. An open loan is `Active`, `Refinancing` or `Liquidating`. A closed loan is `Repaid` or `Settled`. A failed rollover leaves the loan `Defaulted`. Note that `Active` covers more than the term itself: it continues through the grace window after maturity and on past it until someone opens an auction. `Session` has three possible values, `Regular`, `Extended` and `Closed`.

### Roles

A role id is computed as `keccak256("temporal.role.<NAME>")`. There are five names. Borrowing uses `BORROWER` and `RELAYER`; lending uses `LENDER_PROFESSIONAL` and `LENDER_RETAIL`; auction buyers need `LIQUIDATOR`. `PermissionRegistry.isLender` is true for a wallet with either lender role.

## CreditHub

### User-facing functions

| Function | Behaviour |
| --- | --- |
| `originate(request, borrowerSig, offers[], sigs[])` | Atomically fills one request from the given offers, taking them in the order supplied. When the borrower is the sender, the signature argument is ignored. Any other sender needs `RELAYER` plus a valid borrower signature. Offer amounts must total exactly `request.principal`. |
| `repay(loanId, amount)` | Callable by anyone and immune to every pause. Accepted in `Active` and `Defaulted`. Payment goes to interest first and then principal, and each portion is divided across slices pro rata to their amounts owed. Repaying the full debt burns the slices and returns the collateral. |
| `addCollateral(loanId, amount)` | Anybody may top up, in each state where `repay` works, plus during a live rollover. |
| `cancelRequest(request)` | Borrower only. Burns the request digest so that a relayer holding the signature can no longer fill it. |
| `cancel(nonce)`, `cancelWord(wordPos, mask)` | Come from `QuoteBook`. `cancel` kills one nonce; `cancelWord` kills every nonce a mask picks out of a single 256-nonce word. |

### Read functions

`getLoan` returns the stored loan record and `getSlice` the stored slice record. `debtOf` reports principal plus interest to the current second, applying each slice's minimum interest floor. `healthFactor` comes back in WAD, and during a closed session or on a stale price, the closed-market haircut has already been subtracted. `ltvBps` is debt over collateral value. `exposure(token)` gives the outstanding principal against a collateral token. From `QuoteBook` come `requestHash`, `offerHash`, `domainSeparator` and `remainingCapacity(offer)`. Two views live elsewhere even though you might expect them on the hub: `blendedAprBps(loanId)` belongs to `RolloverMarket` and `isPastGrace(loanId)` belongs to `LiquidationAuction`.

### Inside `originate()`, step by step

1. Origination is unpaused, `fillDeadline` is still ahead, and both principal and collateral are non-zero.
2. The request digest is fresh. The hub marks it consumed right away, so it can never be replayed.
3. If the caller is not the borrower, the caller holds `RELAYER` and the borrower's EIP-712 signature checks out.
4. The borrower holds `BORROWER`.
5. Price-free checks run next. The term must be one of the permitted terms. The loan token must be enabled and equal to `OracleGuard.quoteToken(collateral)`. The collateral token must be enabled. Adding the new principal must not breach the token's exposure cap.
6. The hub calls `OracleGuard.refresh()`, which writes a move-cap checkpoint. This reverts when the market is paused, when collateral is worth zero, when an open session has a stale price, or while sequencer grace is running. In a closed session a stale price is allowed through, and the haircut applies to it exactly as it does to any closed-session quote.
7. LTV on the request may be no higher than the tier's `maxLtvBps`, less `closedHaircutBps` when the haircut applies.
8. Offers are checked one by one. Each has to be unexpired, hold a live nonce, be signed by its maker, and have `Side` set to `Lend`. For collateral it may name the request's token or the tier wildcard. Loan token, term, APR (at or under the borrower's maximum), LTV limit and `requestId` all have to fit the request. There must be capacity left, and the fill has to meet `principalMin` unless it empties the offer. The maker needs a lender role, and the number of slices may not go over `maxSlicesPerLoan`.
9. Settlement. Principal is taken from each lender's wallet, or via `ReserveAdapter` for offers with `FLAG_PARK_IDLE`, and each offer becomes one slice. The collateral moves into escrow, the origination fee is sent to `FeeVault`, and the borrower gets the principal minus that fee.

### Auction hooks and wiring

Twelve hooks exist for the auction contracts. Liquidation uses `transferCollateral`, `beginLiquidation`, `settleInKind`, `splitForLiquidation` and `finalizeLiquidation`. Rollovers use `consumeOffer`, `releaseOffer`, `pullFromIdle`, `beginRefinance`, `cancelRefinance`, `clearRefinance` and `markDefaulted`. All twelve are guarded by `onlyAuctions`, which admits the two addresses that `wire()` recorded and nobody else. Either address may call any of the hooks; what stops misuse is the status check in each hook, which rejects a call that does not fit the loan's present state. A thirteenth hook, `onSliceTransfer`, is reserved for `SliceNote` and reverts with `NotSliceNote` for any other caller. When a slice token changes hands, it redirects that slice's payouts to the new owner.

`wire(liquidationAuction_, rolloverMarket_, reserve_)` is called a single time by the owner of `RiskConfig`. A zero reserve disables idle parking, and a non-zero one must sit on a whitelisted vault. The hub exposes its collaborators as `riskConfig()`, `permissions()`, `oracleGuard()`, `sliceNote()`, `feeVault()`, `liquidationAuction()`, `rolloverMarket()` and `reserve()`. The first five are set in the constructor and the last three by `wire()`.

## LiquidationAuction

| Function | Behaviour |
| --- | --- |
| `startAuction(loanId)` | Permissionless, and the caller is stored as the keeper. Eligible loans: health factor under 1.0, status `Defaulted`, or `Active` with maturity plus grace already passed. Blocked by a liquidation pause, by a guard-level market pause (`GuardPaused`), by sequencer grace, or by a price gone stale while the session is open. |
| `restart(loanId)` | Permissionless, once the window ends short of the target. Builds a new schedule from a fresh quote. Proceeds collected so far are kept, and the original keeper keeps the keeper share. |
| `currentPrice(loanId)` | Opens at quote times (1 + start premium), declines in a straight line to quote times the floor ratio, then holds. The ratio is `floorBpsClosed` in a closed session and `floorBpsRegular` in any other. |
| `buy(loanId, collateralAmount, report)` | Needs `LIQUIDATOR`; halted while liquidations are paused. The amount is limited by escrow and by what is still missing from the target. For tokens that have a stream adapter, a report is required and checked against the feed. Funds go straight to the hub. The auction settles once proceeds reach the target or escrow is empty. `buyWithLimit` behaves the same but takes a price ceiling. |

When an auction starts, this happens in order:

1. `refresh` fetches a new price.
2. `beginLiquidation` runs, abandoning any rollover that was under way.
3. If the session is closed, slices flagged `FLAG_NO_CLOSED_MARKET_LIQUIDATION` are moved, along with a proportional share of collateral, into a new `Active` loan via `splitForLiquidation`. The call reverts if that would leave no slice behind.
4. Slices carrying `FLAG_SELF_LIQUIDATE` are paid out in collateral at the checkpointed price, capped at their pro rata share.
5. With no collateral or no slice left, the loan is finalised on the spot with zero proceeds.

`finalizeLiquidation` sets the penalty at `penaltyBps` of debt, then pays out proceeds in a fixed order where each recipient can only take what is left. First the keeper's share of the penalty. Then lender claims, divided by amount owed. Then the penalty portion reserved for lenders. Then the protocol's portion, plus the interest share on any interest recovered. Whatever loan token and collateral are left over return to the borrower last. The loan finishes as `Settled` whether or not lenders were made whole.

## RolloverMarket

The contract calls it `openRefinance`. In these docs the process is called a rollover auction.

| Function | Behaviour |
| --- | --- |
| `openRefinance(loanId)` | Borrower only, on an `Active` loan before maturity. The rate begins at the current slices' blended APR and climbs linearly across `duration` to that APR plus `capSpreadBps`. |
| `accept(loanId, offer, sig)` | Anyone can relay a lender's signed offer. Its APR may not sit above the live rate, and the slice it creates is booked at the live rate. The loan's tokens and term have to match. `requestId` is either zero or `rolloverKey(loanId)`. The lender's LTV ceiling has to be at least as high as where the loan's LTV stands now. The market holds the funds and clears in the same call the moment acceptances cover debt plus the rollover fee. |
| `fail(loanId)` | Permissionless after the window ends below target. Refunds all acceptors, gives the offers back their capacity and sets the loan to `Defaulted`. |
| `cancelRefinance(loanId)` | Borrower only, at any point before clearing. Returns every acceptance and puts the loan back to `Active` on its old terms. |
| `blendedAprBps`, `currentRate`, `target`, `acceptances` | Views: the opening rate, the live rate, the clearing target (debt plus fee), and funded acceptances listed first to last. |

Clearing happens in `clearRefinance`. Each departing slice receives its principal and interest minus the interest share, the rollover fee is sent to `FeeVault`, and the loan starts over for the incoming syndicate with a fresh start time, an identical term length, and new principal equal to what was owed plus the fee. A resulting health factor under 1.0 makes the whole call revert. `cancelForLiquidation` accepts calls from the hub only (anyone else hits `NotHub`) and unwinds the rollover if that loan becomes the subject of a liquidation.

## OracleGuard

Reading prices goes through `quote(token)`, a view that never reverts on staleness or a paused market. It returns `price` (one full collateral token valued in the smallest unit of the loan token), together with `updatedAt`, `session`, `paused`, `stale`, `multiplier` and `sequencerGrace`. `multiplier` reports the ERC-8056 `uiMultiplier` for information only. It is never applied, since Chainlink equity feeds already account for it.

Writing goes through `refresh(token)`, called at origination and each time an auction starts or restarts. If the price has moved by more than `moveCapBps` compared with a checkpoint from within `moveCapWindow`, the guard pauses that market. It stays paused until governance calls `resume(token)`. Governance can also pause a market directly with `pause(token)`.

Sessions are classified in one of two ways. If a token has a market-status source, the session is read from it using Data Streams status codes from Chainlink: 1 is regular, 2 is extended, 5 is closed. Otherwise the guard uses a weekday schedule in UTC, whose defaults are 14:30 until 21:00 for regular hours, and 09:00 until 01:00 the next day for extended hours. Each session has a separate staleness limit. `verifyStreamReport(token, report)` passes the report to that token's configured adapter and rejects it when its age exceeds the session's limit, or when it sits further than `streamDivergenceBps` away from the feed price. Feeds are registered with `configureFeed`, and the sequencer uptime feed with `setSequencerFeed`.

## RiskConfig

During bootstrap the owner may call setters directly. `finishBootstrap()` closes that door for good, and after it every setter must run inside a batch. `schedule(calls, salt, rationale)` queues a batch. `execute(calls, salt)` runs it once `delay` has passed, as long as the fixed 14-day `GRACE_PERIOD` has not expired. `cancel(id)` drops a queued batch. After bootstrap the delay can never be lower than one hour. Ownership moves in two steps: `transferOwnership`, then `acceptOwnership`.

`setPaused(newLoans, liquidations)` sits outside the timelock. Either flag can be raised or lowered by the owner or by the timelock. The guardian may only set a flag, never clear one.

Every setter ends by emitting `ParamChanged(key, subject, value)`. Contracts read settings via `riskConfig()`. The parameters are:

* for each tier: maximum LTV at origination, the LTV that triggers liquidation, and the haircut used when markets are closed;
* for each collateral token: which tier it belongs to and its exposure cap;
* which loan tokens are enabled, and which terms are allowed;
* `LoanParams`: the minimum interest period, the post-maturity grace window, the sequencer grace window, and the maximum slices per loan;
* `AuctionParams`: start premium, floors for regular and closed sessions, duration, penalty, keeper share, lender share;
* `RefinanceParams`: how long the auction runs (duration) and how far the rate can climb (cap spread);
* `FeeParams`: origination fee, interest share, rollover fee, idle yield share;
* the vault whitelist, which issuers may write credentials, and which eligibility adapter is active;
* the guardian's address and the timelock delay.

## Supporting contracts

* **`CredentialRegistry`**, the active adapter. Approved issuers call `attest` and `revoke`, and revocation is not limited to an issuer's own records. A record is valid only if it is not revoked, not expired, and its author remains on the approved list. Delisting an issuer therefore voids all of its records at once.
* **`SliceNote`**. Mints and burns happen only at the hub's request. For a transfer, the recipient must pass `requireLender`, and the hub is notified before the owner changes. Governance may set `baseURI`. The hub address is set once with `setDesk` and can be read as `hub()`.
* **`ReserveAdapter`**. Tracks vault shares per lender. Lenders use `deposit`, `withdraw` and `withdrawAll`; the hub uses `withdrawFor` and `depositFor`. `InsufficientReserve` is the revert for a withdrawal bigger than the lender holds. The whitelist is checked again on each deposit, so delisting a vault blocks new deposits but traps nobody. If a repayment cannot be deposited to the vault, it goes to the lender's wallet. The hub address is set once with `setDesk`, as on `SliceNote`.
* **`FeeVault`**. Fees arrive as plain transfers. `withdraw` is restricted to the owner of `RiskConfig`.

## Events by contract

| Contract | Events |
| --- | --- |
| `QuoteBook` | `OfferCancelled`, `OfferWordCancelled`, `OfferFilled`, `OfferReleased` |
| `CreditHub` | `CollateralAdded`, `InKindLiquidation`, `LiquidationFinalized`, `LiquidationStarted`, `LoanDefaulted`, `LoanOriginated`, `LoanPartiallyRepaid`, `LoanRepaid`, `LoanSplit`, `RefinanceCancelled`, `RefinanceCleared`, `RefinanceStarted`, `RequestCancelled`, `SliceCreated`, `SliceTransferred`, `Wired` |
| `LiquidationAuction` | `AuctionStarted`, `AuctionBuy`, `AuctionRestarted`, `AuctionSettled` |
| `RolloverMarket` | `RefinanceOpened`, `RefinanceAccepted`, `RefinanceClearedEvent`, `RefinanceFailed`, `RefinanceCancelledEvent` |
| `OracleGuard` | `Checkpointed`, `FeedConfigured`, `MarketPausedEvent`, `MarketResumed`, `ScheduleSet`, `SequencerFeedSet` |
| `CredentialRegistry` | `Attested`, `Revoked` |
| `RiskConfig` | `BootstrapFinished`, `DelayChanged`, `EmergencyPause`, `GuardianChanged`, `OperationCancelled`, `OperationExecuted`, `OperationScheduled`, `OwnershipTransferCancelled`, `OwnershipTransferStarted`, `OwnershipTransferred`, `ParamChanged` |
| `SliceNote` | `DeskSet`, `BaseURISet`, `BatchMetadataUpdate` |
| `ReserveAdapter` | `Deposited`, `Withdrawn`, `DeskSet`, `ParkingSkipped` |
| `FeeVault` | `Withdrawn` |

## System-wide invariants

* No loan comes into being unless every offer verified, every lender's principal arrived and the collateral landed in escrow. If any of that fails, the whole transaction reverts.
* Repayment is open in `Active` (which spans the term, the grace window after maturity, and everything beyond) and in `Defaulted`. It closes only when a liquidation auction begins.
* A shortfall on one slice is that slice's alone. It is never shared with other slices or other loans.
* Collateral is valued solely by the feed configured for the exact token in escrow. No wrappers, no derived rates.
* Auction proceeds are always paid in one order: keeper share, lender claims, lenders' penalty share, protocol penalty share, then surplus to the borrower.
* Governance keys cannot reach escrowed collateral, lender principal or vault balances.

## Bytecode headroom

`CreditHub` is the largest contract. Its runtime bytecode weighs 24,451 bytes. The EIP-170 limit, which Arbitrum Nitro enforces, is 24,576 bytes, so 125 bytes remain. That margin is the reason the optimizer is set to 100 runs. Moving the offer verifier to Stylus is planned and would free up more space.
