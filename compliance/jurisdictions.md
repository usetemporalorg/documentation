---
description: Lender and borrower eligibility region by region (EU and EEA, United States, and the rest of the Stock Token footprint), with the reasoning for each position.
---

# Availability by region

{% hint style="info" %}
Nothing here is legal advice. The contracts enforce every rule on this page; [Eligibility and attestations](../architecture/eligibility.md) shows how.
{% endhint %}

## Overview

| Region | Lenders | Borrowers | Basis |
| --- | --- | --- | --- |
| EU and EEA | Professional clients only | Verified businesses, plus professional or high-net-worth individuals | Primary market for Temporal |
| United States | Professional clients only | Verified businesses, plus professional or high-net-worth individuals | Open to anyone who passes verification |
| Rest of the Stock Token footprint | Professional clients only | Same as the EU, subject to local law | Left out where intermediating loans requires a licence |

## The EU and EEA

This is where Temporal concentrates. Under EU law a Stock Token counts as a MiFID II financial instrument rather than a MiCA crypto-asset. When one party lends to another with a Stock Token pledged as security, that is a bilateral credit agreement, and the platform's role is a loan intermediation service.

Three points support that analysis:

* **Only professional clients lend.** Restricting lenders to professional clients keeps their positions outside the retail-offer regime. Retail lenders are added one country at a time under that country's crowdfunding or intermediation rules.
* **Borrowing is limited to businesses, professionals and the high-net-worth.** Lending to consumers would bring national consumer-credit law into play, so retail borrowing is only offered where those rules have been met.
* **USDG falls under MiCA as a regulated stablecoin**, which backs its use as the settlement asset throughout the EEA. See [The loan currency: USDG](../collateral/usdg.md).

## The United States

US persons can use Temporal after the same verification as every other user, in which the attestation issuer confirms identity, sanctions status and suitability. Professional clients may lend. Verified businesses and professional or high-net-worth individuals may borrow. The protocol never exercises managerial discretion over a loan. Origination, repayment, rollover and liquidation are rule-based, and any eligible party can set them in motion.

## Everywhere else Stock Tokens are sold

The starting point is the list of 120-plus countries that Stock Tokens are sold in. From that list Temporal strikes every jurisdiction in which loan intermediation is licensed and unlicensed activity is prohibited. The attestation issuer maintains the resulting list, and the eligibility page publishes it.

## Money transmission, VASP and CASP

Funds never leave escrow, and no fiat changes hands. Even so, the operating company commissions a VASP or CASP assessment for each jurisdiction where it offers the platform, and restricted jurisdictions are geo-fenced at the front end.

## AML controls

* Sanctions screening runs on every record at creation and again at each renewal.
* Screening continues after issuance as well, and a revoked record stops working at once.
* As an independent second line, the sequencer does its own screening via TRM Labs.
* The relayer and the indexer watch for transaction patterns that call for further review.
