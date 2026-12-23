# Findings Format

An audit's findings live in `records/audits/<audit-name>/`:

- `FINDINGS.md`: the summary, one row per finding
- One findings file per area, named in the plan's `## Areas` list (e.g. `findings/ORDERS_AND_INVENTORY.md`). The plan's name always wins. Use `findings/<AREA>.md` only if the plan names no file.
- Large lists the plan asks for (e.g. `findings/ASVS_L2.md`, `findings/SECURITY_ADVISORIES.md`) keep their own files and get one line each in `FINDINGS.md`

## FINDINGS.md template

```md
# <Audit Title>: Findings

Plan: [AUDIT_PLAN.md](AUDIT_PLAN.md)
Tracking issue: #<n>

## Versions checked

| Source | Version | Checked on |
|---|---|---|
| Our repo | `main` @ `<full commit SHA>` | 2026-12-17 |
| Medusa | v2.x.y @ `<full commit SHA>` | 2026-12-17 |

## Findings

| ID | Finding | Severity | Proposed verdict | Decision | Issue | Details |
|---|---|---|---|---|---|---|
| SEC-001 | Stripe webhook doesn't block replayed events | High | Fix | Pending | | [SECURITY](findings/SECURITY.md#sec-001) |
| ARCH-001 | Order status is a free-text field | High | Needs ADR | Pending | | [ARCHITECTURE](findings/ARCHITECTURE.md#arch-001) |
| ORD-011 | No per-product backorder settings | Later | Adapt | Pending | | [ORDERS](findings/ORDERS.md#ord-011) |

## Feature gaps by bucket

- **Must-have for launch:** ORD-009, ORD-010
- **Later:** ORD-011
- **Skip:** ORD-012

## Other deliverables

- [ASVS L2 checklist](findings/ASVS_L2.md): 120 Met, 14 Gap, 30 Not built yet, 11 N/A
```

The `Tracking issue:` line goes directly below the `Plan:` line. `/findings-to-issues` adds it when it creates the tracking issue; leave it out until then. `/perform-audit` adds one `Other deliverables` line for each extra file the plan asks for; leave the section out if there are none. Leave out `## Feature gaps by bucket` if the plan has no buckets.

## findings/<AREA>.md template

```md
# <Area Name>

Area: `SEC` · Audit date: <date> · Fact-checked: <date>, <n> claims checked, <n> fixed, <n> removed · Reviewed: <date, or "not yet">

<What this area covered, which sources were read (docs pages by URL, source files by permalink), and which tests cover the area.>

<a id="sec-001"></a>
## SEC-001: Stripe webhook doesn't block replayed events

- **Severity:** High
- **Proposed verdict:** Fix. <One line: why this verdict.>
- **Decision:** Pending

### Evidence

- <Claim about our code> (`src/gateway/webhooks.ts:44`)
- <Claim about a compared project> ([permalink](https://github.com/org/repo/blob/<full sha>/path#L10-L20))
- <Scratch build or run: the command and its output, when the sources didn't settle it>

### Recommendation

<What to do and why. For Adopt or Adapt, sketch how it would look in this project. For a question the user owns, list the options, the trade-offs and a recommendation. If the work touches an area not audited yet, say so and stop there: "Overlaps PAY (not audited yet)." Don't design that area's part.>

### Decision notes

<Left empty by /perform-audit. Written by /review-findings. /findings-to-issues adds one "Issue:" line as the last line, repeating the Issue column, and updates it when a follow-up issue is added.>
```

Every finding has all four parts: the bullet list, Evidence, Recommendation and Decision notes (empty until reviewed).

## Severity, bucket and verdict

They answer different questions. Every finding has one verdict, and either a severity or a bucket.

| Field | Answers | Values | Used for |
|---|---|---|---|
| Severity | How bad is it? | The plan's scale (default Critical to Info) | Defects and risks: `Fix`, `Needs ADR`, `Fix glossary`, `Already covered` |
| Bucket | When do we need it? | The plan's buckets (e.g. Must-have for launch, Later, Skip) | Feature gaps: `Adopt`, `Adapt`, `Needs PRD`, and `Skip` of a feature |
| Verdict | What do we do? | The plan's verdict list | Every finding |

- Feature gaps put the bucket in the Severity column and the `Severity:` line, and are listed under `## Feature gaps by bucket`.
- The bucket `Skip` and the verdict `Skip` always go together: a feature gap in the Skip bucket has verdict `Skip`, and a feature gap with verdict `Skip` is in the Skip bucket. A defect with verdict `Skip` keeps its severity.
- A `Needs ADR` finding takes the severity of the harm the open decision causes today (e.g. stock taken and never released: High).

## Rules

- **The detail file is the source of truth.** Every change to a finding updates its summary row (and its bucket list entry) in the same step.
- **IDs are permanent.** Never renumber or reuse an ID. `/perform-audit` may delete a finding before it's reviewed. After that, a finding is never deleted, only decided.
- **Titles state the problem, not the fix**: "Order status is a free-text field", not "Add an order state machine".
- **Decision values**: `Pending`, `Accepted`, `Changed to <verdict>` or `Rejected`. Only `/review-findings` changes them. A change to only the severity or bucket is `Accepted`, with the change in the decision notes and the new value in the `Severity:` line and summary row. The `Proposed verdict` line is never edited after review starts.
- **The Issue column** is empty until `/findings-to-issues` fills it:
  - `#42` when an issue covers the finding, or `#42, #57` when several do.
  - `#42 (partial: <what waits, for which area>)` when part of the work waits for an area not audited yet. A later run of `/findings-to-issues` adds the follow-up issue once that area is reviewed: `#42, #57`. If no area covers the waiting work, say so: `(partial: <what waits>, no audit area covers this)`.
  - `None: <reason>` for an accepted finding that gets no issue: `None: Skip`, `None: Already covered`, `None: decision only, no code change`, `None: glossary updated in review; code changes in #101`.
  - `None: needs PRD, see /records/audits/<audit-name>/findings-that-need-prds/ORD-013_CSV_EXPORT.md` for a `Needs PRD` finding. The path starts at the repo root, so it is right in both `FINDINGS.md` and the findings file. `/findings-to-issues` writes that file in `findings-that-need-prds/`, next to `FINDINGS.md`, instead of an issue.
  - Empty for `Rejected` findings.
- **Each finding has an anchor** (`<a id="sec-001"></a>`), so summary links keep working when titles change.
