# Platform Audit: requirements clarification summary

Session Date: 16 Dec 2026

## Goal

Run a requirements-clarification interview on `docs/feature-requests/platform-audit/FEATURE_REQUEST.md` and settle its open questions before it becomes a PRD. The audit compares BackOps with Medusa, Vendure and Saleor for architecture, commerce correctness, security design, simplicity and feature gaps. It is research only. Its output is findings, follow-up issues and ADRs, not code.

## Decisions made

This file is the only full record of the decisions. `FEATURE_REQUEST.md` was updated to match them in short form.

### How the audit runs

1. **Design-ahead.** The order, payment, catalog and notification Services are stubs that have only a `health` query, so there is no commerce code to compare. What exists is reviewed as code: the Gateway, `@backops/service-kit`, Better Auth and the graph schema. For the commerce areas (money, orders, payments, inventory, tax, promotions), the audit studies the three platforms and produces ADRs and reference designs to follow before building. In those rows, the "BackOps today" column says "not built" and gives the planned approach.
   *Rejected:* auditing only the infrastructure now and leaving commerce for later; a two-phase audit.
2. **Saleor is a full third column.** Every area is checked against Medusa, Vendure and Saleor. The findings table is: Area | BackOps today | Medusa | Vendure | Saleor | Verdict | Follow-up.
   *Rejected:* Saleor out; Saleor limited to a few topics.
3. **Depth: read the source.** Every area in all three projects is read at the source level, not only in the docs. The user said: "This e-commerce platform needs to be thoroughly researched and accurate. It is okay if it takes a bit longer." Every claim about another project cites a file or a doc URL.
4. **No time box.** The audit is finished when every area is covered and every claim has been checked.
5. **Versions.** Each project is read at its latest stable release tag. `FINDINGS.md` records the tag and commit SHA, and every source citation is a GitHub permalink at that SHA.
   *Rejected:* main branch; unpinned paths.
6. **Pass order.** First, one mapping pass per project finds where each area lives in its code. Then each pass takes one area, reads all three projects side by side, and writes that area's findings file. This replaces the request's earlier plan of one project per pass.
7. **Independent fact-check.** After a findings file is written, a fresh subagent that didn't write it opens every permalink and checks each claim. Wrong or unsupported claims are fixed or removed, and the file records that it was checked. The user approved using subagents for this.
8. **DX is measured by running things.** Each project is installed from its official quickstart in the sandbox (Docker, outside the repo). Record the time, every step and command, and every error. Then follow each project's guide to add a payment provider, a product type and a module, plugin or Service, and count the files touched and the concepts needed. Click through everyday admin tasks (create a product, refund an order) in each admin with a headless browser such as Playwright. BackOps can't run a shop yet, so for BackOps measure clone to running dashboard, and adding a Service by following `docs/ADDING_A_SERVICE.md`.
   *Rejected:* counting steps from docs and code only.

### Scope

9. **Areas.** The areas listed in the feature request, plus:
   - shipping and fulfillment
   - customer accounts and carts
   - operations: job queue and scheduler, logging, metrics, an audit trail of admin actions, backups
   - catalog, search, media, translations and multi-currency

   The list must be complete. The mapping pass makes an inventory of every module, plugin and app in all three projects (for example notifications, analytics and reporting, sales channels, gift cards), and each area it finds gets its own findings file.
10. **Feature gaps.** List every feature that any of the three platforms ships. Sort each into one of four groups:
    - **must-have for catalog launch** (for example size and colour variants, images, SEO, external purchase links, publish and draft)
    - **must-have for checkout launch** (cart, payments, tax, inventory, returns)
    - **later**
    - **skip**, with a one-line reason

    Rank first by what a sportswear shop needs, then by general platform value. Also cover how each platform supports external or affiliate product links and a catalog-only mode with no checkout.
    *Rejected:* covering only what a sportswear shop needs; ranking by general platform value with no shop in mind; a single must-have list.
11. **Security advisories: the full history in one ledger.** All GitHub Security Advisories and NVD CVEs for each project, from the first to today, go in `findings/SECURITY_ADVISORIES.md`. Each row has:
    - the advisory ID
    - the project
    - the bug class
    - the ASVS L2 requirement it maps to
    - BackOps' status: Prevented, Gap or Not applicable

    Every Gap becomes a follow-up issue.
12. **ASVS 5.0: the full L1 and L2 checklist** in `findings/ASVS_L2.md`, one row per requirement. Mark each row:
    - **Met**, with evidence
    - **Gap**
    - **Not built yet**, with the rule future code must follow, linked to the area's ADR
    - **N/A**, with a reason

    Each Gap becomes an issue. Each "Not built yet" row becomes an acceptance criterion for later work.

### Constraints and who decides

13. **Better Auth and SurrealDB are fixed** (ADR 0001, ADR 0003). No verdict may recommend replacing them. If the audit finds a weakness in either, the answer is a design that works within it. Everything else can be challenged, including the Gateway + Services split, tRPC, the Internal Token, the outbox and Hono.
14. **The user decides; the audit informs.** The user has preferences and wants to be part of every decision. The audit never settles a choice by itself. For each decision it lays out the options, how Medusa, Vendure and Saleor handle it, the trade-offs, and a recommendation. Then the user decides. This covers the Stripe integration style and the PCI SAQ A path.
    *Correction during the session:* the user first said they had few preferences beyond Better Auth and SurrealDB, then corrected that. The correction stands.
15. **Audit findings take priority over existing issues.** The audit runs first, before auth (decision 19). Open issues that overlap it are reviewed against the findings: #61 outbox worker, #62 order flow, #94 Internal Token, and the auth PRD #1 (#8–#16). Where a finding the user has accepted conflicts with an issue, the finding wins and the issue is rewritten or closed.

### Outputs

16. **Report.** `FINDINGS.md` holds the summary table with short cells. Each area links to `findings/<AREA>.md` (UPPERCASE with underscores), which holds the full comparison, the permalinks and the reasoning.
17. **Follow-up issues** are labelled `category:feature` and `status:needs-triage`, and the user approves each one. An issue's body links its findings file, cites the ASVS or advisory rows, and lists the existing issues it replaces or changes. Related gaps are grouped into one issue.
18. **ADRs** go in `docs/adr/`, numbered from 0007, with status *Proposed*. They become *Accepted* only when the user accepts them, and issues that build on an ADR wait until then. An ADR is written only when a decision is hard to reverse, surprising, and the result of a real trade-off. Smaller design notes stay in the findings files.

### Roadmap and topics to explore

19. **Roadmap: the whole audit, then auth, then catalog/products.** The audit comes first because its findings decide how auth is built: decisions 20 and 21, the auth and session rows of the ASVS checklist, and the auth advisories. Work on the in-progress auth PRD (#1, #8–#16) pauses until the audit is finished and the user has decided on its findings. Then the auth issues are revised to match (decision 15), and auth is built. The catalog comes after auth.
    *Corrected during the session:* the order was first recorded as auth, then audit, then catalog. The user corrected it to audit, then auth, then catalog.
    *Rejected for the catalog:* doing the catalog areas first; building the catalog in parallel with the audit.
    The catalog feature as described:
    - Products are managed in BackOps and shown by the server-rendered Storefront.
    - There is no ordering at first. Each product can link to its page in the user's Amazon store.
    - The BackOps product page has an input for the Amazon link next to a switch or checkbox. When it is on, the Storefront's public product page shows the link.

    That feature gets its own feature request and interview after the audit, starting with the UI. The name for the Amazon link (for example "External Purchase Link") is settled there and then added to `CONTEXT.md`.
20. **Explore backend-owned auth for the Storefront.** Every customer auth flow runs through the BackOps backend: sign-up, sign-in, session, password reset, social login, and access to order history. The Storefront has no auth configuration and holds no secrets. It only sends requests and receives responses. This builds on ADR 0002, where the backend sets an httpOnly cookie on the shared parent domain. The audit must cover:
    - how Medusa, Vendure and Saleor handle storefront customer auth
    - how the server-rendered Storefront passes the customer's cookie on to the backend without holding secrets
    - whether Better Auth's endpoints can be routed through the Gateway and described in a spec, for example with its OpenAPI plugin (verify this against the Better Auth docs)

    The result is the options and a recommendation, then the user's decision, recorded in a Proposed ADR.
21. **Explore OpenAPI vs tRPC for the whole Storefront API** (products, cart, orders, auth). The user has no preference yet. Lay out the pros and cons for a headless platform that others fork and build their own Storefront for:
    - clients in any framework
    - type safety
    - versioning
    - docs and SDK generation
    - caching and SEO for the server-rendered Storefront
    - security (input validation, rate limiting)
    - effort to build and maintain
    - fit with Hono, Better Auth and the Gateway

    Cite how each platform exposes its storefront API: Medusa uses REST, and Vendure and Saleor use GraphQL. GraphQL is background only, not a third option, unless the user asks for it. The admin API's style is not part of this question. The result is the options and a recommendation, then the user's decision, recorded in a Proposed ADR. This relates to the auth feature request's goal, "reference BackOps's OpenAPI".

## Current state

Phase: requirements clarification is complete. No audit work has started and no code was changed. This is a research effort, so there are no layer slices and no stubs.

Changed in this session:
- `docs/feature-requests/platform-audit/FEATURE_REQUEST.md`, updated to match the decisions above: Saleor column, new areas, launch-phase buckets, new deliverables, process order, and a "Decisions" section that replaces "Open questions".
- This file.

Nothing is committed. The user commits.

`CONTEXT.md` is unchanged, because the interview settled no domain terms. Commerce terms (Order, Payment, Return and so on) will be added when the audit's ADRs settle them.

The interview produced no ADR, because its decisions are about how the audit runs, not about the architecture.

## Open questions

None are blocking. These are decided during the audit, by the user, from the audit's options:
- OpenAPI vs tRPC for the Storefront API (decision 21)
- the backend-owned Storefront auth design (decision 20)
- the Stripe integration and PCI SAQ A path
- every Adopt, Adapt and Skip verdict

## Next steps

1. Run `/requirements-to-prd` with this file as input to publish the Platform Audit PRD issue (`category:prd`).
2. Run the audit:
   - Clone Medusa, Vendure and Saleor at their latest stable tags into a durable scratch directory outside the repo (for example `/home/agent/platform-audit-scratch/`, not the session scratchpad, which can be cleared).
   - Do the mapping pass and the area inventory.
   - Review one area per pass, with a fact-check for each findings file.
   - Build the advisory ledger and the ASVS checklist.
   - Do the DX runs.
3. Present each decision to the user. Write the Proposed ADRs and the needs-triage issues, then review the overlapping open issues (decision 15).
4. Revise the auth issues (#1, #8–#16) to match the accepted findings, then build auth. After auth, start the catalog feature request (decision 19).

## Suggested skills

- `/requirements-to-prd`: next.
- `/prd-to-issues`: if the audit work itself is split into issues.

## References

- Feature request: `docs/feature-requests/platform-audit/FEATURE_REQUEST.md`
- Related ADRs: `docs/adr/0001_ADMIN_AUTHENTICATION_MODEL.md`, `docs/adr/0002_SESSION_TRANSPORT_MODEL.md`, `docs/adr/0003_SURREALDB_DATABASE_AND_BETTER_AUTH_ADAPTER.md`, `docs/adr/0004_SHARED_GRAPH_OWNED_WRITES.md`
- Auth feature request (OpenAPI goal): `docs/feature-requests/auth/FEATURE_REQUEST.md`
- Separate audits: `docs/feature-requests/security-audit/FEATURE_REQUEST.md`, `docs/feature-requests/accessibility-audit/FEATURE_REQUEST.md`
- Overlapping issues: #1, #8–#16, #61, #62, #94
- Board labels: `docs/agents/KANBAN_BOARD.md`
