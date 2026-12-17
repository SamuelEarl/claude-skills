# Platform Audit

Compare BackOps' architecture and code with established open-source e-commerce platforms. The goal is a platform that is robust, simple to use and secure. The audit should also find features from other platforms that BackOps should adopt.

This is a research effort. The output is a findings report plus follow-up issues and ADRs, not code changes.

## Goals

1. **Architecture and code quality.** Check that BackOps' design holds up against mature platforms, and find weaknesses before they are built in.
2. **Commerce correctness.** Check that the core commerce logic (money, orders, payments, inventory) follows proven patterns.
3. **Security design.** Compare security *design* with the other platforms and learn from their past vulnerabilities.
4. **Simplicity.** Keep BackOps easier to set up, extend and operate than the projects it is compared with.
5. **Feature gaps.** Find features the other platforms ship that BackOps should adopt, adapt or skip.

## Out of scope

- Hands-on security testing (penetration testing, scanners, AI audit skills). That stays in the separate [Security Audit](../security-audit/FEATURE_REQUEST.md).
- Accessibility. See the [Accessibility Audit](../accessibility-audit/FEATURE_REQUEST.md).
- Writing code. Every change comes out of a follow-up issue.

## Projects to compare against

| Project | Why |
|---|---|
| [Medusa](https://github.com/medusajs/medusa) | TypeScript, headless and modular. Closest match to BackOps' Gateway + Services split. Docs: https://docs.medusajs.com/llms.txt |
| [Vendure](https://github.com/vendure-ecommerce/vendure) | TypeScript with a plugin architecture. Strong patterns for order state machines, the job queue and permissions. |
| [Saleor](https://github.com/saleor/saleor) | Python, so its code compares less directly. A good reference for permissions, webhooks and multi-channel design. |

All three are compared in every area, at the source level. Each project is read at its latest stable release tag, and the report records the tag and commit SHA.

## What to audit

### Architecture

- Service boundaries compared with Medusa modules and Vendure plugins.
- Inter-service communication: tRPC routers, the internal JWT, events and the outbox.
- Extensibility: plugins, hooks, webhooks, custom fields.
- API design: the admin API compared with the storefront API, versioning, pagination, error shape.
- OpenAPI compared with tRPC for the whole Storefront API (products, cart, orders, auth): pros and cons for a platform that others fork and build their own Storefront for.
- Data model on the SurrealDB graph compared with the relational models of the other projects.
- Testing strategy and coverage.

### Commerce correctness

- Money: integer minor units, currency handling and rounding.
- Tax calculation and tax-inclusive pricing.
- Inventory: reservations, oversell protection, concurrency.
- Order and payment state machines.
- Payment idempotency, retries and Stripe webhook handling.
- Refunds, returns, exchanges.
- Promotions, discounts, price lists.
- Shipping and fulfillment.
- Customer accounts and carts.
- Catalog, search, media, translations and multi-currency.
- External purchase links and a catalog-only mode (no checkout).

### Security design

- Use [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) Level 2 as the checklist.
- PCI DSS scope: aim for SAQ A by keeping card data entirely in Stripe.
- Authentication, sessions and RBAC (Better Auth) compared with the other projects' permission models.
- Backend-owned Storefront auth: every customer auth flow runs through the BackOps backend, and the Storefront holds no auth configuration or secrets. This includes the server-rendered Storefront passing the customer's cookie on to the backend.
- Webhook signature checks, secrets handling, per-service database permissions.
- Read each comparison project's **security advisories and CVE history**. They list the mistakes e-commerce platforms actually make. Check BackOps for the same mistakes.

### Simplicity and developer experience

- Time from clone to a running shop.
- Steps to add a product type, a payment provider or a new Service.
- Complexity of the admin UX for everyday tasks.
- Deployment and operations effort.
- Operations: background jobs, logging, metrics, an audit trail of admin actions, backups.

Each project is installed and run from its official quickstart, so these are measured, not estimated.

### Feature gaps

List features the other platforms ship that BackOps doesn't, for example draft orders, sales channels, multi-region, price lists, returns, gift cards, customer groups, B2B. Classify each as **must-have for catalog launch**, **must-have for checkout launch**, **later** or **skip**. Rank first by what a sportswear shop needs, then by general platform value.

## Deliverables

1. **Findings report** (`docs/feature-requests/platform-audit/FINDINGS.md`) with one row per area. Each row links to a detail file in `findings/`:

   | Area | BackOps today | Medusa | Vendure | Saleor | Verdict | Follow-up |
   |---|---|---|---|---|---|---|
   | e.g. Order state machine | … | … | … | … | Adopt / Adapt / Skip / Already covered | #issue or ADR |

   - `findings/<AREA>.md`: the full comparison for one area, with permalinks to the source.
   - `findings/SECURITY_ADVISORIES.md`: one row per advisory or CVE of the three projects, with its bug class, ASVS requirement and whether BackOps prevents it.
   - `findings/ASVS_L2.md`: every ASVS 5.0 L1 and L2 requirement, marked Met, Gap, Not built yet or N/A.

2. **Follow-up GitHub issues** for every *Adopt* or *Adapt* verdict and every security Gap, filed as `status:needs-triage`.
3. **ADRs** in `docs/adr/`, written as *Proposed*. The audit recommends; I decide on every one.
4. A one-line reason for every *Skip* verdict, so the question doesn't come up again.

## Process

1. Clarify scope and depth with `/requirements-clarification`. Record the decisions in `REQUIREMENTS_CLARIFICATION_SUMMARY.md`.
2. Publish this as a PRD issue.
3. Clone each comparison project into a scratch directory, outside the repo. First map where each area lives in each project's code. Then review one area per pass, reading all three projects side by side.
4. Write the findings report, then create the follow-up issues and ADRs.

## Decisions

The open questions are settled in [REQUIREMENTS_CLARIFICATION_SUMMARY.md](REQUIREMENTS_CLARIFICATION_SUMMARY.md). In short:

- Saleor is in, as a full third column.
- The review reads the source for every area, not only the docs. Every claim is cited, and each findings file is fact-checked separately.
- There is no time box. Accuracy matters more than speed.
- The feature-gap list covers the platform in general, ranked for a sportswear shop by launch phase.
- Better Auth and SurrealDB stay. Everything else can be challenged.
- The audit's findings take priority over existing issues.
- The order is: the whole audit, then auth, then the catalog. The audit decides how auth is built, so auth work pauses until the audit is finished.
