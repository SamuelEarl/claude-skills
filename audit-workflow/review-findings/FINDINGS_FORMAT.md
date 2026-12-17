# Findings Format

An audit's findings live in `docs/audits/<audit-name>/`:

- `FINDINGS.md`: the summary, one row per finding
- `findings/<AREA>.md`: the full findings for one area
- Large lists the plan asks for (e.g. `findings/ASVS_L2.md`, `findings/SECURITY_ADVISORIES.md`) keep their own files and get one line each in `FINDINGS.md`

## FINDINGS.md template

```md
# <Audit Title>: Findings

Plan: [AUDIT_PLAN.md](AUDIT_PLAN.md)
Tracking issue: #<n>

## Versions checked

| Source | Version | Checked on |
|---|---|---|
| Our repo | `main` @ `abc1234` | 2026-12-17 |
| Medusa | v2.x.y @ `def5678` | 2026-12-17 |

## Findings

| ID | Finding | Severity | Proposed verdict | Decision | Issue | Details |
|---|---|---|---|---|---|---|
| SEC-001 | Stripe webhook doesn't block replayed events | High | Fix | Pending | | [SECURITY](findings/SECURITY.md#sec-001) |
| ARCH-001 | Order status is a free-text field | High | Needs ADR | Pending | | [ARCHITECTURE](findings/ARCHITECTURE.md#arch-001) |

## Other deliverables

- [ASVS L2 checklist](findings/ASVS_L2.md): 120 Met, 14 Gap, 30 Not built yet, 11 N/A
```

## findings/<AREA>.md template

```md
# <Area Name>

Area: `SEC` · Audit date: <date> · Fact-checked: <date>, <n> claims checked, <n> fixed, <n> removed

<What this area covered and which sources were read.>

<a id="sec-001"></a>
## SEC-001: Stripe webhook doesn't block replayed events

- **Severity:** High
- **Proposed verdict:** Fix
- **Decision:** Pending

### Evidence

- <Claim about our code> (`src/gateway/webhooks.ts:44`)
- <Claim about a compared project> ([permalink](https://github.com/org/repo/blob/<sha>/path#L10-L20))
- <Scratch build or run: the command and its output, when the sources didn't settle it>

### Recommendation

<What to do and why. For Adopt or Adapt, sketch how it would look in this project. For a question the user owns, list the options, the trade-offs and a recommendation.>

### Decision notes

<Left empty. Written by /review-findings.>
```

The `Tracking issue:` line is added by `/findings-to-issues` when it creates the tracking issue. Leave it out until then.

## Rules

- **The detail file is the source of truth.** Every change to a finding updates its summary row in the same step.
- **IDs are permanent.** Never renumber or reuse an ID. `/perform-audit` may delete a finding before it's reviewed. After that, a finding is never deleted, only decided.
- **Titles state the problem, not the fix**: "Order status is a free-text field", not "Add an order state machine".
- **Severity uses the plan's scale.** If the plan uses priority buckets (e.g. "must-have for launch"), the Severity column holds the bucket.
- **Decision values**: `Pending`, `Accepted`, `Changed to <verdict>` or `Rejected`. Only `/review-findings` changes them.
- **The Issue column** is empty until `/findings-to-issues` fills it: the issue number (`#42`) or, for an accepted finding that gets no issue, `None: <reason>` (e.g. `None: ADR only, no code change`).
- **Each finding has an anchor** (`<a id="sec-001"></a>`), so summary links keep working when titles change.
