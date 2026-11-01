---
description: Every field of the two signed message types (lend offers and borrow requests), how nonce bitmaps and the fill ledger work, what relayers propose, and the exact order of checks inside originate.
---

# From signed messages to a live loan

Two kinds of signed message meet in one transaction, and a loan comes out the other side. Lenders sign a `LendOffer`, borrowers sign a `BorrowRequest`, and the hub validates both before a single token moves. Signing is free, retracting a signature is one cheap call, and nothing is spent at settlement until every message has been checked. Blend, NFTfi and exchanges built in the style of Seaport rest on the same idea: for lenders, it amounts to a limit-order book where placing and cancelling orders costs no gas.

## The EIP-712 domain

All messages are EIP-712 typed data. The domain uses name `Temporal`, version `1`, chain ID 4663 and the hub as the verifying contract, and the primary types are `LendOffer` and `BorrowRequest`. Should the chain fork, the hub recomputes its domain separator, so signatures from the other side of the fork fail. Wallets can fetch the exact digest to sign by calling `offerHash` or `requestHash`.

## Fields of a lend offer

```solidity
struct LendOffer {
    address maker;           // lender whose signature is verified
    Side    side;            // encoded as uint8; only 0 = Lend can be filled
    address collateralToken; // a specific token, or address(uint160(tier)) for a whole tier
    address loanToken;       // USDG
    uint256 principalMin;    // minimum fill size, waived when the fill empties the offer
    uint256 principalMax;    // ceiling on lending summed over every fill
    uint16  aprBps;          // fixed rate in basis points
    uint16  maxLtvBps;       // most aggressive request LTV the lender accepts
    uint32  termSeconds;     // has to match the request's term
    uint40  expiry;          // final second of validity
    uint256 nonce;           // slot in the maker's cancellation bitmap
    bytes32 salt;            // keeps each digest distinct
    bytes32 requestId;       // zero, one request's digest, or a rollover key
    uint8   flags;           // flag bits, described below
}
```

The `maxLtvBps` field only caps what this particular maker is willing to fund. Tier ceilings are enforced separately by the hub, so putting a number above the ceiling here changes nothing. Think of `nonce` as a cancellation handle, not a counter. Fills leave it untouched, and a maker who gives a batch of offers one shared nonce can kill the whole batch in a single call.

### Standing or targeted

The `requestId` field decides where an offer can be used. Put a request's digest there and the offer is targeted: it can only ever fill that one request. Leave it at zero and the offer is standing. In that case `collateralToken` holds either one token or a tier's sentinel address, and any request with matching terms can draw on the offer repeatedly until `principalMax` is used up. A third option, `QuoteHash.rolloverKey(loanId)`, binds the offer to one specific loan's rollover. Standing offers supply most of the liquidity on the book. Posting one across every Tier A token lets a professional lender keep getting matched to new borrowers without signing anything further.

### The three flags

`FLAG_SELF_LIQUIDATE` (bit 0) is for lenders who would sooner hold the stock. In a liquidation, a lender with this bit receives collateral, priced by the guard, before anything goes to auction, capped at the slice's pro rata share of the escrow.

`FLAG_NO_CLOSED_MARKET_LIQUIDATION` (bit 1) protects a slice from a weekend sale. If an auction begins while equity markets are closed, the slice is moved into a new, continuing loan, meaning the lender takes on gap risk in exchange. If every slice has this bit set, no auction can start while the market is closed.

`FLAG_PARK_IDLE` (bit 2) routes unmatched USDG through the `ReserveAdapter` into the whitelisted Morpho vault. The hub withdraws exactly the amount of the fill at origination or at a rollover acceptance, and repayments go back into the vault. [Capital parked between fills](parked-capital.md) has the full picture.

## Fields of a borrow request

A request names the `borrower`; the `collateralToken` and the `collateralAmount` that will go into escrow; the `loanToken` and the `principal`; a `maxAprBps`; a `termSeconds` from the allowed list; a `fillDeadline` marking the end of its launch window; and a `salt`. Only third-party submission requires a signature, so borrowers who call `originate` themselves can skip it. To withdraw a signed request, call `cancelRequest`, which marks its digest as used just as a fill would.

## Which signatures count

The hub verifies signatures with OpenZeppelin's `SignatureChecker`. That covers ECDSA signatures from EOAs as well as EIP-1271 checks for smart contract wallets. Supporting contract wallets is a requirement, not a courtesy: Robinhood Chain offers account abstraction via ERC-4337 and EIP-7702, so many of its wallets are contracts.

## Cancelling, expiring and filling in parts

`cancel(nonce)` sets one bit in the maker's bitmap and thereby voids every offer carrying that nonce. `cancelWord(wordPos, mask)` sets many bits in one go, inside the 256-nonce block starting at `wordPos * 256`. Both act immediately, are harmless to call twice, and emit `OfferCancelled` and `OfferWordCancelled` respectively.

For each offer the hub records how much principal has been drawn in `filled[digest]`, and `remainingCapacity(offer)` returns what is left. Take a standing offer with a `principalMax` of 50,000 USDG: if it funds 10,000 today, the remaining 40,000 stays available until expiry or cancellation. Each fill emits `OfferFilled` with the running total. If a fill made during a rollover is undone because the rollover fails to clear, `OfferReleased` gives the capacity back. Once `expiry` passes, the offer just stops verifying, and nobody has to send a transaction.

## How relayers fit in

Relayers keep the unfilled offers. They are stateless services that speak REST and WebSocket. Each one stores signed messages from borrowers and lenders, validates expiry, nonce, eligibility, allowance and balance against the chain, answers queries filtered by token, tier, term, APR or LTV in any combination, and proposes fills for requests. Relayers have no special privileges. Anyone can run one, every relayer carries identical signed messages, and the indexer stores a copy as well. [Services off the chain](../architecture/services.md) goes deeper.

Matching follows a fixed rule. On the lend side the relayer discards any offer that does not meet all of these: the same `loanToken` and `termSeconds` as the request; a `collateralToken` equal to the request's token or to its tier sentinel; an `aprBps` at or below the borrower's cap; a `maxLtvBps` at or above the request LTV; and still live, meaning unexpired, uncancelled and with capacity left. Survivors are sorted from lowest APR to highest and consumed in that order until the principal is covered. The borrower sees the resulting syndicate, its blended APR and each slice's terms before signing. Order counts on chain too, because the hub fills offers in exactly the order it receives them.

## Inside `originate`, check by check

`originate(request, borrowerSignature, offers, signatures)` returns the new loan's id. A failure at any point reverts everything.

1. New loans must not be paused (`NewLoansPaused`).
2. The block time cannot be past `fillDeadline`, the close of the launch window (`RequestExpired`).
3. `principal` and `collateralAmount` must each be nonzero (`ZeroAmount`).
4. The request digest must be unused; it is marked used here (`RequestAlreadyUsed`).
5. A caller other than the borrower needs `RELAYER` and a valid `borrowerSignature` (`BadRequestSignature`).
6. The borrower needs `BORROWER`.
7. Risk config checks that need no price come next: an allowed term (`TermNotAllowed`), both tokens enabled (`TokenNotEnabled`), a loan token identical to the token the collateral's feed quotes in (`LoanTokenMismatch`), and room under the exposure cap (`ExposureCapExceeded`).
8. The guard refreshes the price and saves a move-cap checkpoint. Any of these makes the call fail: a paused feed, a zero valuation, a stale feed during an open session (`OracleUnusable`), or a sequencer restart still within its grace period (`SequencerGrace`). A closed session, or a stale quote during a closed session, lowers the tier ceiling by the closed-market haircut. Request LTV, which is principal over collateral value, must not exceed that ceiling (`LtvTooHigh`).
9. The loan is written with a new id, status `Active`, start time set to the current time, and maturity at start plus term.
10. The offer and signature counts must match (`LengthMismatch`). Offers are then processed one at a time. Each is authenticated (`OfferExpired`, `OfferWasCancelled`, `BadOfferSignature`), checked for side (`OfferSideNotSupported`), and checked against the request for tokens, term, rate, LTV cap and `requestId` (`OfferMismatch`). It fails if the request is already full (`OverFilled`) or the offer is spent (`OfferExhausted`). The fill is the lesser of remaining capacity and remaining shortfall, and it must meet `principalMin` (`FillTooSmall`). The maker needs a lender role, and the fill then goes into the ledger (`OfferCapacityExceeded`). Principal is drawn from the vault if an adapter is attached and bit 2 is set, otherwise from the maker's allowance. Last, the slice is minted with its minimum interest fixed, up to a cap of 32 slices per loan (`TooManySlices`).
11. The sum of fills must equal the requested principal exactly (`UnderFilled`).
12. Exposure goes up and the collateral moves into escrow. Since this comes after the fills, a request that cannot be fully funded never takes anything from the borrower's wallet.
13. `originationBps` of principal goes to the `FeeVault` as the origination fee, and the borrower receives the rest.
14. `LoanOriginated` is emitted with the loan id, borrower, both tokens, collateral amount, gross principal and maturity. Every slice was already announced by its own `SliceCreated`.

Batch signature verification is the costliest part of the call. The roadmap includes a Stylus verifier written in Rust to reduce it; [The contract set](../architecture/contracts.md) shows the current status.

## Worked example

A borrower asks for 20,000 USDG for 30 days, pledging 250 NVDA Stock Tokens, with an APR cap of 9.00%. NVDA trades at 176.40, which values the pledge at 44,100 USDG and the request LTV is 45.4%, well inside Tier A's 55% ceiling. Three standing offers fit:

| Lender        | Capacity    | LTV cap | APR   |
| ------------- | ----------- | ------- | ----- |
| 0x71c3...9e4a | 5,000 USDG  | 50%     | 8.50% |
| 0xb02f...17d3 | 10,000 USDG | 55%     | 8.90% |
| 0x4e88...c0b1 | 5,000 USDG  | 50%     | 9.00% |

Weighted by principal, the blended APR is 8.825%. One `originate` call mints three slice tokens and pays the borrower 19,950 USDG, the 20,000 principal less the 0.25% origination fee. Since Tier A's liquidation LTV is 70%, the health factor is 0.70 × 44,100 = 30,870 divided by the 20,000 debt, which gives 1.54.
