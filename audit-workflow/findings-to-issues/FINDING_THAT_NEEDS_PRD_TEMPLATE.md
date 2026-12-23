# Finding That Needs a PRD Template

One file per `Needs PRD` finding, saved as `records/audits/<audit-name>/findings-that-need-prds/<ID>_<NAME>.md`, e.g. `ORD-013_CSV_EXPORT.md`. Use the glossary's terms. Links start at the repo root (`/records/...`), so they still work when the file is copied into `records/ideas/<idea-name>/IDEAS_DRAFT.md`.

```md
# ORD-013: <The feature, in a few words: "CSV export of Orders">

From the audit [<plan's H1>](/records/audits/<audit-name>/AUDIT_PLAN.md), tracking issue #<tracking issue>.

## Problem

<What's missing and why it matters, in the glossary's terms.>

- **Bucket:** <bucket>
- **Scope decided in review:** <what is in scope, or "the whole finding">

## Findings

- [ORD-013: <title>](/records/audits/<audit-name>/findings/<AREA>.md#ord-013) (evidence, recommendation and decision notes)

## Decisions

- <ADR links, or "None">
```
