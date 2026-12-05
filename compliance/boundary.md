---
description: Temporal enforces eligibility wherever value enters or leaves its contracts, relying on attestations that carry a role and an expiry but no personal data. This page lists each entry point, the credential behind it, and three commitments the protocol always keeps.
---

# Where eligibility is enforced

Who may use Temporal is decided in code, and the check runs at the moment someone touches the contracts.

{% hint style="info" %}
What follows explains the behaviour of the code and should not be read as legal advice.
{% endhint %}

## Three commitments

* The escrow contracts are the only place user funds are ever held.
* Temporal never exchanges fiat.
* No one exercises judgement over a loan. Origination, repayment, rollover and liquidation follow fixed rules, and any eligible party can trigger them.

The money-transmission and "managerial discretion" reasoning on [Availability by region](jurisdictions.md) depends on these three commitments.

## Why Temporal checks for itself

On chain, a Stock Token is a normal ERC-20 with no transfer restrictions. Robinhood screens eligibility within its app and during KYC-gated issuance and redemption. Once a token leaves that setting, though, any wallet can hold it. A protocol accepting it as collateral inherits none of those checks. Temporal is non-custodial, so it screens at each entry point on its own, with `PermissionRegistry` supplying the answer. [Eligibility and attestations](../architecture/eligibility.md) covers the mechanics.

## Entry points and the role each needs

| Action | Who is allowed | Check in the code |
| --- | --- | --- |
| Borrowing | A KYC-verified wallet outside any restricted jurisdiction | `requireRole(borrower, BORROWER)` at origination |
| Relaying a borrower's request | An attested relayer | `requireRole(msg.sender, RELAYER)` and the borrower's signature |
| Supplying principal, whether for a new loan or a rollover fill | `LENDER_PROFESSIONAL`, or `LENDER_RETAIL` where permitted | `requireLender(maker)` |
| Buying collateral at auction | An attested liquidator | `requireRole(msg.sender, LIQUIDATOR)` within `buy` |
| Receiving collateral in kind | A lender with `selfLiquidate` switched on | The lender role, already confirmed for the slice |
| Receiving a slice transfer | A wallet holding a lender attestation | `requireLender(to)` in the transfer hook |
| Accessing the platform | Anyone outside a restricted jurisdiction | Front-end geo-fencing |

## How attestations work

**Credentials, not a whitelist.** After checking identity, sanctions and residency, the KYC provider writes an EAS attestation for the wallet. In the bundled `CredentialRegistry` that credential records a role, a two-byte jurisdiction class, an investor class, an issue time and an expiry. Nothing in it identifies a person.

**Expiry, renewal and revocation.** A credential runs out and is renewed with a fresh `attest` call. `revoke` takes effect in the same block. Removing an issuer from policy disables all the credentials it ever issued.

**Two screening layers.** The KYC provider screens when it issues a credential and again at each renewal. Independently, the sequencer screens through TRM Labs, which is integrated at the chain level.

**A swappable rules engine.** The registry holds no rules of its own and passes each query to whichever adapter the risk config names. Options for that adapter include the bundled registry, EAS, ONCHAINID and Chainlink ACE. Changing the adapter or the approved issuers is done with `setEligibilityAdapter` and `setAttestationIssuer`, both timelocked, and the core is never redeployed. Tighter regulatory demands can therefore be met quickly.

**Public views.** Every view function is open, so indexers, explorers and aggregators can see everything.

## No personal data on chain

Personal data lives with the KYC provider and never touches the chain. A wallet can optionally prove eligibility with a zero-knowledge credential, which hides both the provider that did the verification and all the attributes behind it.

## Following the issuer's list

Borrower jurisdictions follow the Stock Token eligibility list. If Robinhood removes countries from it, the attestation issuer removes them too. Should a later version of Stock Tokens introduce transfer hooks, under ERC-3643 or ERC-7943, the escrow will call them and be allowlisted itself. [Collateral on the roadmap](../collateral/next-markets.md) tracks that possibility.
