# Audit Workflow Skills

Four skills that take an audit from an idea to GitHub issues that `/implement` can pick up:

```
/audit-interview → /perform-audit → /review-findings → /findings-to-issues
                    (once per area)   (once per area)    (any time; safe to re-run)
```

Each skill is self-contained: the format files it needs are copied into its folder. If you change a format file, change every copy (`FINDINGS_FORMAT.md` is in `perform-audit/`, `review-findings/` and `findings-to-issues/`).

## Why not the top-down workflow?

The [design-engine audit](audit-examples/design-engine-audit/) was run through the top-down workflow. It worked, but:

- The audit was too big for one pass and had to be split by hand.
- `/prd-to-issues` slices work UI → API → DB. Audit findings are separate fixes (a security fix, a refactor, an ADR), so that slicing doesn't fit.
- The step that made it work, the user approving every verdict before any issues were made, wasn't part of the workflow.

So this workflow has no PRD step. Accepted findings become issues directly. A finding that is really a new feature gets the verdict **Needs PRD** and goes into the top-down workflow, where UI-first slicing does fit.

## Before you start

- Run `/setup-ai-skills` in the target repo. `/findings-to-issues` needs `docs/agents/ISSUE_TRACKER.md` and the project board.
- Make sure the `category:audit` label exists. It is in [`KANBAN_BOARD.md`](../top-down-software-engineering/setup-ai-skills/KANBAN_BOARD.md). Repos set up before it was added need it created; `/findings-to-issues` prints the command if it's missing.
- Optional: in the project board's table view, turn on the hidden "Parent issue" and "Sub-issue progress" fields to see each audit's progress.

## The skills

### 1. `/audit-interview [draft-file]`

Interviews you one question at a time, with a recommended answer for each, and explores the code instead of asking what it can find out. It writes `docs/audits/<audit-name>/AUDIT_PLAN.md` early and updates it after each decision, so nothing is lost if the session ends.

If you pass a draft, it fills in what the draft already answers and only asks about the gaps. The plan sets the goal and scope, what to compare against (other projects, standards such as OWASP ASVS or WCAG, with pinned versions), the evidence standard and fact-check, the verdicts, the severity scale for defects and the buckets for feature gaps (e.g. Must-have for launch / Later / Skip), fixed constraints, and the decisions you own. Its **Areas** checklist splits the audit into pieces small enough for one fresh context, and doubles as the progress tracker. Areas are written as neutral questions, never as findings. The plan ends with `Status: Ready`.

Format: [`audit-interview/AUDIT_PLAN_FORMAT.md`](audit-interview/AUDIT_PLAN_FORMAT.md).

### 2. `/perform-audit <AUDIT_PLAN.md> [AREA]`

Audits **one area per run**: the one you name, or the first unticked one. Run it in a fresh session for each area. It writes the area's findings file named in the plan, with one finding per item (each with a permanent ID such as `SEC-001`, evidence, a severity or bucket, a proposed verdict with its reason, and a recommendation), checks the area's tests, and adds a row per finding to `FINDINGS.md`. Anything that belongs to an area not audited yet is noted and left for that area.

When the area is written, a fresh subagent that didn't write it checks every citation and re-runs every recorded command. Then the area is ticked in the plan. This skill never changes code, `CONTEXT.md` or ADRs.

Format: [`perform-audit/FINDINGS_FORMAT.md`](perform-audit/FINDINGS_FORMAT.md).

### 3. `/review-findings <AUDIT_PLAN.md> [AREA]`

The checkpoint: you decide every verdict before anything reaches GitHub. It works area by area. No-action findings (Already covered, Skip) come as one list to accept or pick from. The rest come one at a time, most severe first, then Must-have for launch, then Later, with the evidence and a recommendation. You can accept, change the verdict, severity or bucket, reject (with a reason), ask for a check, or leave a finding Pending for later. A finished area gets a `Reviewed:` date in its findings file.

It writes ADRs and glossary terms in `CONTEXT.md`, both after you approve the text. (`/audit-interview` may also add domain terms to `CONTEXT.md` while planning.) When the audit compares against a project, an ADR follows that project's pinned design unless you decide otherwise, and any detail beyond your decision is flagged. You can start reviewing as soon as one area is audited.

### 4. `/findings-to-issues <AUDIT_PLAN.md>`

Groups the accepted findings into issues, then quizzes you on the grouping, order, categories and AFK/HITL marks until you approve. It can run as soon as one area is reviewed: each issue covers only audited areas, and anything that waits for a later area is noted in the issue and in the tracking issue's "Deferred to later areas" list. Then it publishes:

- One **tracking issue** (`Audit: <title>`, label `category:audit`, In progress) that links the plan and findings. Every other issue is created as its **sub-issue**.
- **Work issues**: `category:bug` when the group has a Fix, otherwise `category:feature`. Defects and Must-have for launch go to Ready; Later goes to Backlog. Work that waits for an unaudited area keeps today's behavior, with no stopgap design. Blockers are set as GitHub issue dependencies.
- **Needs PRD issues**: `category:enhancement`, `status:needs-triage`, in Backlog, each starting with `/requirements-clarification`.

It records each issue number in `FINDINGS.md`, and `None: <reason>` for accepted findings that need no issue (e.g. Skip), so re-running it only picks up newly accepted findings, plus follow-up issues for partial findings whose waiting area is now reviewed. Commit and push `docs/audits/`, new ADRs and `CONTEXT.md` afterwards so the links in the issues work.

Files: [`BOARD.md`](findings-to-issues/BOARD.md) (gh commands), [`ISSUE_TEMPLATES.md`](findings-to-issues/ISSUE_TEMPLATES.md).

## Files in the audited repo

```
docs/audits/<audit-name>/
├── AUDIT_PLAN.md        plan + Areas checklist (progress)
├── FINDINGS.md          one row per finding: verdict, decision, issue
└── findings/
    ├── SECURITY.md      full findings for one area (the source of truth), named in the plan
    └── ...
docs/adr/                ADRs written by /review-findings
CONTEXT.md               glossary, updated by /audit-interview and /review-findings
```

## Examples

[`audit-examples/`](audit-examples/) holds the inputs these skills were designed from: the completed [design-engine audit](audit-examples/design-engine-audit/), the [platform audit](audit-examples/platform-audit/) draft and hand-written plan, and stub drafts for [security](audit-examples/security-audit/) and [accessibility](audit-examples/accessibility-audit/) audits.
