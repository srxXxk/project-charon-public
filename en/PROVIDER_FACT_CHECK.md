# Provider Fact-Check Protocol

Status: public-review draft 1.0

Effective date: 2026-08-15
Contact and corrections: srtw21dev@proton.me

This English version is a convenience translation. The Korean source text at [PROVIDER_FACT_CHECK.md](../PROVIDER_FACT_CHECK.md) governs if there is a difference.

## Purpose

Project Charon may ask a provider to check a limited set of public facts and terminology. This is not a request for contracting, underwriting, legal or tax advice, pricing, a recommendation, an endorsement, or a partnership.

## Request boundary

Each request contains only 6–10 limited claims using this schema. Provider-specific attachments remain private, and no question outside this public schema is added.

| Field | Meaning |
| --- | --- |
| Claim ID | Identifier for tracking a correction |
| Provider / Offering | The company and the relevant product or offering |
| Public factual claim | One narrow, verifiable public fact |
| Official public source | URL and retrieval date |
| Requested response | Correct / correction / not verifiable from public material |

An attachment is a targeted, non-exhaustive subset of the model. A reply or non-response does not confirm any claim that is not listed in that attachment.

## Information never requested

- Credentials, API keys, passwords, or other access credentials
- Non-public pricing, customer information, contract terms, or NDA-covered information
- Approval likelihood, underwriting results, legal or tax conclusions, or sales strategy
- Internal policy or future plans that the provider cannot publicly confirm

## Meaning and handling of a reply

- A reply applies only to the public facts identified by the Claim IDs in that email.
- It is not an endorsement, approval, or guarantee of Project Charon, any payment architecture, any recommendation, or any provider selection.
- A reply may only be recorded as `confirmed`, `corrected`, `publicly_unverifiable`, or `partner_specific`.
- A non-response changes no claim, score, recommendation, or public representation.
- A correction is incorporated only after independent re-checking against a public official source. Facts dependent on individual contracts or review remain conditional or unknown.
- We do not publish reply text, staff names, email addresses, or other personal data without explicit permission.

## Personal data and retention

Participation is voluntary. We handle only the minimum business contact information and factual corrections needed for the check, use them only for that purpose and follow-up, and do not publish them. Within 90 days after an open correction is resolved, we delete or de-identify the reply and unnecessary contact information. Contact the address above for access, correction, deletion, or retention questions.

## Versioning

Each outreach email links to a specific commit in this repository and identifies its Claim IDs. Past requests are not overwritten; changes are recorded with a date and reason in [CHANGELOG.md](../CHANGELOG.md).
