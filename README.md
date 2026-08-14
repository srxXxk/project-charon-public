# Project Charon

An evidence-bounded decision model for Korean merchants serving Korea and the United States.

Charon is a research and product-design project. It maps a merchant's operating conditions to possible payment architectures, then makes the limits, missing evidence, and required follow-up actions explicit. It is not a payment processor, legal adviser, tax adviser, or a guarantee of provider eligibility.

## Public materials

- [Project constitution](CONSTITUTION.md) — the rules that govern evidence, uncertainty, decision boundaries, and responsible failure.
- Workbook screenshots — non-sensitive examples of the current decision-model interface.

## Working principles

- Prefer traceable official evidence to unsupported assertions.
- Keep `unknown`, `weak`, conditional, and unsupported states visible.
- Treat provider, offering, market coverage, payment method, and legal/tax responsibility as distinct facts.
- Do not present a recommendation as an approval, compliance determination, or commercial guarantee.

## Current scope

The model currently explores Korean merchant entities selling general B2C digital goods, digital services, or SaaS to customers in Korea and the United States. App-store in-app purchases, marketplaces, regulated/high-risk categories, POS/cash-led flows, and B2B invoice-heavy sales are outside the current model.

## Screenshots

### Recommendation inputs

![Recommendation input worksheet](assets/recommendation-inputs.png)

### Architecture comparison

![Architecture comparison worksheet](assets/architecture-comparison.png)

### United States Direct gate tests

![United States Direct gate tests](assets/us-direct-tests.png)

## What is intentionally not published

The private working repository, provider research notes, outreach materials, raw workbooks, and any non-public claims are not included here. This repository is a compact public reference for the project's approach.
