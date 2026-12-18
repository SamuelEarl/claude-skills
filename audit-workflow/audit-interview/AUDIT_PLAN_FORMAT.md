# AUDIT_PLAN.md Format

Sections marked *(optional)* are left out when they don't apply. Every other section is required. Findings use `/perform-audit`'s findings format; this plan sets the rules those findings follow.

## Template

```md
# <Audit Title>

Status: Draft | Ready
Created: <date>

<One paragraph: what is audited, compared with what, and what the audit produces. Audits produce findings, not code changes.>

## Goal

<The decision or outcome this audit supports. Numbered list if there are several goals.>

## Background *(optional)*

<What prompted the audit: incidents, one-off fixes, TODO notes. Link the sources, including the draft this plan came from.>

## Scope

### In scope

- <topic>

### Out of scope

- <topic> (see [Other Audit](../other-audit/AUDIT_PLAN.md))

## Compare against *(optional)*

| Name | Kind | Pinned version | Why |
|---|---|---|---|
| Medusa | Project | v2.x.y @ `<full commit SHA>` | Closest architecture |
| OWASP ASVS | Standard | 5.0, Level 2 | Security checklist |

## Areas

One area per `/perform-audit` session. Tick an area when its findings file is written and fact-checked. Review progress is the `Reviewed:` date at the top of each findings file.

- [ ] **MAP: Mapping pass** → `findings/MAP.md` *(optional, first)*
  - <map our modules to the compared projects' modules, so later areas know where to look>
- [ ] **SEC: Security design** → `findings/SECURITY.md`
  - <what to check, as a neutral question: "how are webhook events verified and de-duplicated?">
  - <sources to read>
  - <also writes: `findings/SECURITY_ADVISORIES.md`> *(when the area has more than one output)*
- [ ] **ASVS: Level 2 checklist** → `findings/ASVS_L2.md` *(cross-cutting: runs after the areas it draws on)*
  - <what to check>

## Evidence standard

A finding is done when it has:

- <e.g. a `file:line` citation for every claim about our code>
- <e.g. a permalink at the pinned SHA for every claim about a compared project>
- <e.g. a scratch build or run, only when the sources don't settle it>
- a proposed verdict with a reason, and a recommendation

## Fact-check

After each area, a fresh agent that didn't write the findings file opens every citation, re-runs every recorded command, and reports each claim as Confirmed, Wrong or Unsupported, with a claim count. <Anything extra this audit needs checked.>

## Verdicts

| Verdict | Meaning |
|---|---|
| Fix | A defect in our code. Change it. |
| Adopt | Take a feature or pattern from a compared project as it is. |
| Adapt | Take it, changed to fit this project. |
| Skip | Don't act. A one-line reason is required, so the question doesn't come up again. |
| Already covered | The project already handles it. Cite where. |
| Needs ADR | A decision with a real trade-off. `/review-findings` settles it. |
| Needs PRD | A new feature big enough for the top-down workflow. |
| Fix glossary | A term means one thing in `CONTEXT.md` and another in the code, and no open decision depends on which is right. If a decision the user owns settles the meaning, use `Needs ADR` instead. |

## Severity

For defects and risks.

| Level | Meaning |
|---|---|
| Critical | Exploitable, data loss, or broken core behavior. Fix before anything else. |
| High | A real risk or defect that users or attackers can reach. |
| Medium | A weakness that needs other conditions to cause harm. |
| Low | Minor issue or hardening. |
| Info | No action needed. Recorded for context. |

## Buckets *(optional)*

For feature gaps (Adopt, Adapt, Needs PRD), which get a bucket instead of a severity. The verdict says *how* to take a feature; the bucket says *when*.

| Bucket | Meaning |
|---|---|
| Must-have for launch | <e.g. the shop can't launch without it> |
| Later | <e.g. worth doing after launch> |
| Skip | <e.g. not needed for this project> |

A feature gap in the Skip bucket always has the verdict Skip, and the other way round.

## Fixed constraints

- <What no verdict may recommend changing, with the ADR that set it>
- Everything else is open to challenge.

## Decisions the user owns

The audit informs; the user decides. Each question becomes a `Needs ADR` finding in the first area that covers it, with the options, how compared projects handle it, the trade-offs and a recommendation. A later area that has more to say adds a new finding that links to the first one; it never edits a reviewed finding.

- <question> → <area prefix>

## Method

- <sources and how to read them, e.g. docs first, then source>
- <things to install or run, and what to measure. Only commands tried during the interview; mark untried ones "untested">
- <if the Method fails: e.g. "fall back to reading the source and say so in the findings file">
- <scratch folder outside the repo, e.g. `~/audit-scratch/<audit-name>/`>
- <network access the audit needs>

## Deliverables

1. `FINDINGS.md`: summary table with one row per finding, linking to each area's findings file
2. <extra deliverables, e.g. `findings/ASVS_L2.md`>

## Related

- <overlapping issues and how findings affect them>
- <related ADRs, feature requests and audits>

## Interview log

1. **<Decision>.** <What was decided and why.>
   *Rejected:* <alternatives>
```

## Rules

- **Areas are the unit of work.** Each one fits in one fresh context window. Split a big topic into several areas rather than doing one shallow pass. A cross-cutting area (a checklist or ledger that draws on others) runs after the areas it draws on.
- **The plan asks questions; it never states findings.** Write "check how stock is reserved under concurrent orders", not "stock can be oversold". A problem spotted during the interview goes in as a neutral question, so the audit finds and proves it.
- **Finding IDs use the area prefix**, e.g. `SEC-001`. Prefixes are short, uppercase and unique within the audit.
- **Findings file names are UPPERCASE with underscores**, e.g. `findings/ORDER_STATE.md`. Each area names its file; `/perform-audit` uses that name.
- **Pin versions.** Compared projects use a release tag and full commit SHA. Standards use a version and level. The audit date of each area goes in its findings file; `Created:` is the plan's date.
- **Verdicts, severity and buckets can change per audit.** Keep the defaults unless the interview chose others, and record the change in the Interview log.
- **No code or issues in the plan.** Fixes come from `/findings-to-issues` after `/review-findings`.
