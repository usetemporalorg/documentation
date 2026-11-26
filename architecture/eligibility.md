---
description: The rules that decide which wallets may borrow, lend, liquidate or relay on Temporal, what a credential contains, how the permission registry answers, and which calls revert when the answer is no.
---

# Eligibility and roles

Stock Tokens carry no holder restrictions of their own. Robinhood does its screening at the edges: when someone signs up in the Robinhood app, and at the venues that handle minting and redemption, all of which run KYC. Once on chain, a token can go anywhere. A lending protocol built on top of it has to draw its own boundary, and Temporal draws it with one view function:

```solidity
function isEligible(address account, bytes32 role) external view returns (bool);
```

Every permission decision in the protocol reduces to that call. A wallet lacking a current credential for the needed role is stopped before any token moves: it cannot open or fund a loan, take part in a rollover, buy in a liquidation auction or be sent a slice token. Reading is a different matter. No role is needed to read anything, so the whole book stays visible to aggregators, explorers and indexers.

## The five roles

Roles are `bytes32` keys. For example, `Permissions.BORROWER` is `keccak256("temporal.role.BORROWER")`, and the other four are derived the same way.

| Role | Who holds it | Status |
| --- | --- | --- |
| `BORROWER` | KYC'd wallets outside every restricted jurisdiction (the list used for Stock Tokens). Current holders: verified businesses, high-net-worth individuals who pass the test, and professional clients. | Live |
| `LENDER_PROFESSIONAL` | Professional clients as defined by the regime that applies to them, such as family offices, credit funds and market makers | Live |
| `LENDER_RETAIL` | Retail lenders, enabled market by market where the rules allow | Roadmap |
| `LIQUIDATOR` | Addresses allowed to buy collateral at auction, or to take it when a loan is settled in kind | Live |
| `RELAYER` | Services that submit a borrower's signed request for them | Live |

## Where roles are enforced

| Call | Who must hold what |
| --- | --- |
| `CreditHub.originate` | The request's borrower needs `BORROWER`; a sender other than the borrower needs `RELAYER`; every offer's maker needs a lender role |
| `RolloverMarket.accept` | The incoming offer's maker needs a lender role |
| `CreditHub.clearRefinance` | Each member of the incoming syndicate needs a lender role, rechecked at the moment their slice is minted |
| `LiquidationAuction.buy` and `buyWithLimit` | The buyer needs `LIQUIDATOR` |
| Transferring a `SliceNote` between holders | The receiver needs a lender role. Mints and burns by the hub are exempt |

Two paths skip the check on purpose. First, `repay` sends the escrow back to the loan's recorded borrower, and that return must never be blockable. Second, a lender who is paid in collateral was vetted at mint time, and the slice token cannot have moved since without vetting its new holder.

## How PermissionRegistry answers

The registry has no rules inside it. It forwards each question to whatever adapter `RiskConfig.eligibilityAdapter()` currently points at. That address is read on every call and never cached, so a governance switch applies from the very next lookup. With no adapter configured, calls revert with `AdapterNotSet`.

Besides `isEligible`, the registry exposes:

* `isLender` and `isBorrower`;
* `requireRole`, which reverts with `NotEligible`, and `requireLender`, which reverts with `NotLender`;
* `attestationOf`, returning a record's uid and expiry.

## What a credential holds

Once a user clears identity, sanctions and residency checks, the KYC provider issues a credential to their wallet. The format uses the Ethereum Attestation Service schema and works with ONCHAINID. The fields are:

* the wallet address;
* the role;
* a jurisdiction class (the specific country only if the holder opts to share it);
* an investor class, if relevant;
* an expiry date.

Nothing more is stored. No name, no document, nothing that points back to the person. A credential stops counting on its expiry date and is renewed by periodic re-screening. A revocation takes effect in the block where it lands.

A credential is not the only way in: a wallet can show a proof from zkPass or from Privado ID. Such a proof asserts that the wallet fits a given jurisdiction class and investor class (call them X and Y) and reveals nothing else, neither which provider did the check nor the attributes behind it. The registry gives such a proof the same weight as a credential.

## CredentialRegistry, the default adapter

The deploy script wires in `CredentialRegistry` as the adapter. Temporal maintains it as an EAS-shaped store for chains where EAS is not available. Only issuers approved in `RiskConfig` can write to it, and the registry asks the risk config about that approval on each call. Remove an issuer and the change is instant: every record it wrote stops counting.

Issuers write with this function, which emits `Attested`:

```solidity
function attest(address account, bytes32 role, bytes2 jurisdictionClass, uint8 investorClass, uint64 expiry);
```

An expiry in the past is rejected with `BadExpiry`. Attesting the same wallet and role a second time replaces the old record completely. `revoke(account, role)` marks a record revoked and emits `Revoked`. Any approved issuer may revoke any record, so if one issuer's keys are compromised, another can clean up. `isEligible` is true only for a record that exists, is unrevoked, is unexpired and was written by an issuer still on the approved list. The class codes are the issuer's own convention. They are stored for indexers, and the protocol attaches no meaning to them.

## Swapping the source of truth

Because the registry only delegates, the backend behind it can change while every dependent contract stays the same. Options on the table:

* an **EAS adapter** that looks up attestations by schema and issuer;
* an **ONCHAINID adapter** for ERC-3643 identities;
* a **Chainlink ACE / CCID adapter**, which governance can add as a further policy engine.

Both controls sit in `RiskConfig`. `setAttestationIssuer` edits the issuer list and `setEligibilityAdapter` picks the adapter. Narrowing the issuers or changing provider is a timelocked, logged parameter change, never a redeployment; [How parameters change](../transparency/parameter-changes.md) walks through that process. The platform copies these records into an `attestations` table, which lets a wallet see its roles on the settings page (see [the platform overview](platform.md)).

## Collateral with built-in transfer rules

Suppose Stock Tokens, or RWAs bridged in from elsewhere, start shipping transfer hooks (ERC-3643, or the uRWA standard ERC-7943). In that case the escrow checks `canTransfer` and `canReceive` before moving anything, and is itself placed on the issuer's allowlist. Two rulebooks are then enforced side by side, the issuer's and the protocol's, and neither relies on the other. See [Collateral still to come](../collateral/next-markets.md).

## Restricted jurisdictions: four layers

Someone in a restricted jurisdiction faces four barriers, each standing on its own:

1. No credential is ever issued to a wallet in a restricted jurisdiction.
2. Each wallet declares its location during onboarding.
3. The front end blocks restricted jurisdictions by IP geo-fencing.
4. The sequencer applies its own sanctions screening.

[Jurisdictions](../compliance/jurisdictions.md) has the full picture.
