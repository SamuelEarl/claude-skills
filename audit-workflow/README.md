# Audit Workflow Skills

Four skills that take an audit from an idea to GitHub issues that `/implement` can pick up:

1. `/audit-interview`: This generates an `AUDIT_PLAN.md` file that includes, among other things, an Areas checklist. You can perform an audit on each Area in the checklist individually rather than run a huge audit on all the areas at the same time.
2. `/perform-audit`: Run this command once per Area in the Areas checklist.
3. `/review-findings`: Run this command once per Area. You can start reviewing findings (with `/review-findings`) as soon as one area is audited (with `/perform-audit`).
4. `/findings-to-issues`: Run this command any time after at least one area is reviewed (with `/review-findings`).

Each skill is self-contained: the format files it needs are copied into its folder. If you change a format file, change every copy (`FINDINGS_FORMAT.md` is in `perform-audit/`, `review-findings/` and `findings-to-issues/`; `CONTEXT_FORMAT.md` is in `audit-interview/` and `review-findings/`).

## Before you start

- Run `/setup-ai-skills` in the target repo. `/findings-to-issues` needs `records/agents/ISSUE_TRACKER.md`, `records/agents/KANBAN_BOARD.md` and the project board.
- Make sure the `category:audit` label exists. It is in [`KANBAN_BOARD.md`](../top-down-software-engineering/setup-ai-skills/KANBAN_BOARD.md). Repos set up before it was added need it created; `/findings-to-issues` prints the command if it's missing.
- Optional: in the project board's table view, turn on the hidden "Parent issue" and "Sub-issue progress" fields to see each audit's progress.

## The skills

### 1. `/audit-interview [draft-file]`

This skill interviews you one question at a time, with a recommended answer for each, and explores the code instead of asking what it can find out. It writes `records/audits/<audit-name>/AUDIT_PLAN.md` early and updates it after each decision, so nothing is lost if the session ends.

If you pass a draft, it fills in what the draft already answers and only asks about the gaps. The plan sets the goal and scope, what to compare against (other projects, standards such as OWASP ASVS or WCAG, with pinned versions), the evidence standard and fact-check, the verdicts, the severity scale for defects and the buckets for feature gaps (e.g. Must-have for launch / Later / Skip), fixed constraints, and the decisions you own. Its **Areas** checklist splits the audit into pieces small enough for one fresh context, and doubles as the progress tracker. Areas are written as neutral questions, never as findings. The plan ends with `Status: Ready`.

Format: [`audit-interview/AUDIT_PLAN_FORMAT.md`](audit-interview/AUDIT_PLAN_FORMAT.md).

### 2. `/perform-audit <AUDIT_PLAN.md> [AREA]`

This skill audits **one area per run**. You can pass the area name to this command or it will select the first unticked area and run that. Run it in a fresh session for each area. It writes the area's findings file named in the plan, with one finding per item (each with a permanent ID such as `SEC-001`, evidence, a severity or bucket, a proposed verdict with its reason, and a recommendation), checks the area's tests, and adds a row per finding to `FINDINGS.md`. Anything that belongs to an area not audited yet is noted and left for that area.

When the area is written, a fresh subagent that didn't write it checks every citation and re-runs every recorded command. Then the area is ticked in the plan. This skill never changes code, `CONTEXT.md` or ADRs.

Format: [`perform-audit/FINDINGS_FORMAT.md`](perform-audit/FINDINGS_FORMAT.md).

### 3. `/review-findings <AUDIT_PLAN.md> [AREA]`

This skill works as a checkpoint. It will walk you through each finding in the given area and you will decide every verdict before any issues are created in GitHub. Findings that are "no-action" findings (i.e. `Already covered`, `Skip`) are reviewed as one list to accept or pick from to save time during the review process. The other findings are reviewed one at a time, with the most severe first, then `Must-have for launch`, then `Later`, with the evidence (e.g. `file:line` citations that prove the finding) and a recommendation. You can accept, change the verdict, severity or bucket, reject (with a reason), ask for a check, or leave a finding `Pending` for later. A finished area gets a `Reviewed:` date in its findings file.

It writes ADRs and glossary terms in `CONTEXT.md`, both after you approve the text. (`/audit-interview` may also add domain terms to `CONTEXT.md` while planning.) When the audit compares against a project, an ADR follows that project's pinned design unless you decide otherwise, and any detail beyond your decision is flagged. You can start reviewing findings (with `/review-findings`) as soon as one area is audited (with `/perform-audit`).

### 4. `/findings-to-issues <AUDIT_PLAN.md>`

This skill groups the accepted findings into issues, then quizzes you on the grouping, order, categories and AFK/HITL marks until you approve. It can run as soon as one area is reviewed.

Each issue that is created covers only audited areas and anything that waits for a later area is noted in the issue and in the tracking issue's "Deferred to later areas" list.

Then it publishes:

- One **tracking issue** in GitHub that links the plan and findings. The tracking issue will be created with the title `Audit: <title>`, label `category:audit`, and it will be placed in the `In progress` column on the kanban board. Every other issue that is created will be a **sub-issue** of the tracking issue.
- **Work issues** are labeled `category:bug` if any finding in the group has the verdict `Fix`, otherwise `category:feature`. Defects and `Must-have for launch` go to the `Ready` column; `Later` goes to the `Backlog` column. Work that waits for an unaudited area keeps today's behavior, with no stopgap design. Blockers are set as GitHub issue dependencies.
- **Needs PRD files**: These are findings that are new features and that are big enough to be split up into their own set of issues using the Top-down Software Engineering workflow. They get no issue. Instead, each one gets a file in `records/audits/<audit-name>/findings-that-need-prds/`, named after the finding (e.g. `ORD-013_CSV_EXPORT.md`), and the tracking issue lists them under "Need a PRD". To plan one, copy it into `records/ideas/<idea-name>/IDEAS_DRAFT.md` and run `/ideas-interview` on that file. Keep the audit folder until every file has become a PRD or been dropped.

This skill also records each issue number in `FINDINGS.md`, and `None: <reason>` for accepted findings that need no issue (e.g. Skip, or a Needs PRD file), so re-running this skill only picks up newly accepted findings, plus follow-up issues for partial findings whose waiting area is now reviewed. Commit and push `records/audits/`, new ADRs and `CONTEXT.md` afterwards so the links in the issues work.

Files: [`BOARD.md`](findings-to-issues/BOARD.md) (gh commands), [`WORK_ISSUE_TEMPLATE.md`](findings-to-issues/WORK_ISSUE_TEMPLATE.md), [`FINDING_THAT_NEEDS_PRD_TEMPLATE.md`](findings-to-issues/FINDING_THAT_NEEDS_PRD_TEMPLATE.md).

## Files in the audited repo

```
records/audits/<audit-name>/
├── AUDIT_PLAN.md        plan + Areas checklist (progress)
├── FINDINGS.md          one row per finding: verdict, decision, issue
├── findings/
│   ├── SECURITY.md      full findings for one area (the source of truth), named in the plan
│   └── ...
└── findings-that-need-prds/
    ├── ORD-013_CSV_EXPORT.md   one file per Needs PRD finding, ready to copy into an IDEAS_DRAFT.md
    └── ...
records/adr/                ADRs written by /review-findings
CONTEXT.md               glossary, updated by /audit-interview and /review-findings
```
