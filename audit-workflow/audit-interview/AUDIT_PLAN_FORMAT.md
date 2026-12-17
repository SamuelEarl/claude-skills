# AUDIT_PLAN.md Format

Sections marked *(optional)* are left out when they don't apply. Every other section is required.

## Template

```md
# <Audit Title>

Status: Draft | Ready
Created: <date>

<One paragraph: what is audited, compared with what, and what the audit produces. Audits produce findings, not code changes.>

## Goal

<The decision or outcome this audit supports. Numbered list if there are several goals.>

## Background *(optional)*

<What prompted the audit: incidents, one-off fixes, TODO notes. Link the sources.>

## Scope

### In scope

- <topic>

### Out of scope

- <topic> (see [Other Audit](../other-audit/AUDIT_PLAN.md))

## Compare against *(optional)*

| Name | Kind | Pinned version | Why |
|---|---|---|---|
| Medusa | Project | v2.x.y @ `abc1234` | Closest architecture |
| OWASP ASVS | Standard | 5.0, Level 2 | Security checklist |

## Areas

One area per `/perform-audit` session. Tick an area when its findings file is written and fact-checked.

- [ ] **SEC: Security design** → `findings/SECURITY.md`
  - <what to check>
  - <sources to read>
- [ ] **ARCH: Architecture** → `findings/ARCHITECTURE.md`
  - <what to check>

## Evidence standard

A finding is done when it has:

- <e.g. a `file:line` citation for every claim about our code>
- <e.g. a permalink at the pinned SHA for every claim about a compared project>
- <e.g. a scratch build or run, only when the sources don't settle it>
- a proposed verdict with a reason, and a recommendation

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
| Fix glossary | `CONTEXT.md` and the code disagree on a term. |

## Severity

| Level | Meaning |
|---|---|
| Critical | Exploitable, data loss, or broken core behavior. Fix before anything else. |
| High | A real risk or defect that users or attackers can reach. |
| Medium | A weakness that needs other conditions to cause harm. |
| Low | Minor issue or hardening. |
| Info | No action needed. Recorded for context. |

## Fixed constraints

- <What no verdict may recommend changing, with the ADR that set it>
- Everything else is open to challenge.

## Decisions the user owns

The audit informs; the user decides. For each question, the audit gives the options, how compared projects handle it, the trade-offs and a recommendation.

- <question>

## Method *(optional)*

- <sources and how to read them, e.g. docs first, then source>
- <things to install or run, and what to measure>
- <scratch folder outside the repo, e.g. `~/audit-scratch/<audit-name>/`>
- <network access the audit needs>

## Deliverables

1. `FINDINGS.md`: summary table with one row per finding, linking to `findings/<AREA>.md`
2. <extra deliverables, e.g. `findings/ASVS_L2.md`>

## Related

- <overlapping issues and how findings affect them>
- <related ADRs, feature requests and audits>

## Interview log

1. **<Decision>.** <What was decided and why.>
   *Rejected:* <alternatives>
```

## Rules

- **Areas are the unit of work.** Each one fits in one fresh context window. Split a big topic into several areas rather than doing one shallow pass.
- **Finding IDs use the area prefix**, e.g. `SEC-001`. Prefixes are short, uppercase and unique within the audit.
- **Findings file names are UPPERCASE with underscores**, e.g. `findings/ORDER_STATE.md`.
- **Pin versions.** Compared projects use a release tag and commit SHA. Standards use a version and level. Record the audit date.
- **Verdicts and severity can change per audit.** Keep the defaults unless the interview chose others, and record the change in the Interview log.
- **No code or issues in the plan.** Fixes come from `/findings-to-issues` after `/review-findings`.
