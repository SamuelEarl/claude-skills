---
name: findings-to-issues
description: Turn an audit's accepted findings into GitHub issues under one audit tracking issue, grouped and ordered with the user's approval. Safe to run more than once. Use when the user wants to create issues from reviewed audit findings after /review-findings.
argument-hint: "path/to/AUDIT_PLAN.md"
disable-model-invocation: true
---

# Findings To Issues

Publish issues for the findings the user accepted in `/review-findings`. Findings use the format in [FINDINGS_FORMAT.md](FINDINGS_FORMAT.md). Board commands are in [BOARD.md](BOARD.md).

Never change project code and never commit.

## 1. Check the setup

- `docs/agents/ISSUE_TRACKER.md` must exist. If it doesn't, stop and tell the user to run `/setup-ai-skills`.
- The `category:audit` label must exist (`gh label list --search "category:audit"`). If it doesn't, stop and tell the user to add it to `docs/agents/KANBAN_BOARD.md` and run:
  ```bash
  gh label create "category:audit" --color "ff5e00" --description "Audit tracking issue: links the audit's findings and the issues made from them"
  ```
- Read the plan given as the argument and its `FINDINGS.md`. If no path was given, list `docs/audits/*/AUDIT_PLAN.md` and ask which one.

## 2. Select the findings

Take every finding whose decision is `Accepted` or `Changed to <verdict>`, whose Issue column is empty, and whose verdict (after any change) is `Fix`, `Adopt`, `Adapt`, `Fix glossary`, `Needs ADR` or `Needs PRD`. Ignore everything else.

If any findings are still `Pending`, say how many and in which areas, then carry on with the rest. If nothing is selected, say so and stop.

Read each selected finding's detail file and decision notes, the ADRs they link to, and `CONTEXT.md`. Explore the code where it helps you size and group the work.

## 3. Draft the issues

- **Group related findings into one issue**: same root cause, same module, or one fix that solves them all. Each issue should fit in one fresh context window.
- **`Needs PRD` findings each get their own issue** and are never grouped with other work.
- **A decided `Needs ADR` finding** becomes work to carry out its ADR. If the decision needs no code change, propose no issue for it.
- **Order the work.** Prefactoring comes first. An issue is blocked only by issues that truly gate it.
- **Category by verdict:** `Fix` → `category:bug`. `Adopt`, `Adapt`, `Fix glossary` and `Needs ADR` → `category:feature`. A group with mixed verdicts takes the category of its most severe finding.
- **AFK or HITL:** AFK issues can be built and merged without a human. HITL issues need one, e.g. for a design review. Prefer AFK.

## 4. Quiz the user

Present the issues as a numbered list. For each: title, findings covered (IDs), category, AFK/HITL, blocked by, and linked ADRs. List the `Needs PRD` issues separately, and list any accepted findings you propose no issue for, with the reason.

Ask whether the grouping, order, categories and AFK/HITL marks are right, and whether anything should be split or merged. Iterate until the user approves.

## 5. Publish

1. Get the board configuration (BOARD.md).
2. **Tracking issue.** If `FINDINGS.md` has a `Tracking issue:` line, reuse that issue. Otherwise create one titled `Audit: <audit title>`: a one-paragraph summary, links to `AUDIT_PLAN.md` and `FINDINGS.md`, and the line "The work issues are listed under Sub-issues." Label it `category:audit,status:in-progress`, move it to In progress, and add `Tracking issue: #<n>` under the title of `FINDINGS.md`.
   - When reusing it, list its sub-issues first (BOARD.md). If one matches a drafted issue (e.g. a run that stopped before `FINDINGS.md` was updated), don't create it again: fill in `FINDINGS.md` from it.
   - A parent holds at most 100 sub-issues. If the existing ones plus the new ones would go over, stop and tell the user before creating anything.
3. **Work issues**, in dependency order, using the template below. Create each one as a sub-issue of the tracking issue (`--parent`, see BOARD.md). Label each `category:<bug|feature>` plus `status:ready-for-agent` (AFK) or `status:ready-for-human` (HITL), and move it to Ready.
4. **`Needs PRD` issues**, also as sub-issues of the tracking issue. Body: the problem, the evidence links, and "Start with `/requirements-clarification`." Label `category:enhancement,status:needs-triage` and move to Backlog.
5. After each issue, in the same step: put `#<n>` in each covered finding's Issue column in `FINDINGS.md`, and add `Issue: #<n>` to its decision notes. An accepted finding that gets no issue gets `None: <reason>` in its Issue column.

Link files as `https://github.com/<owner>/<repo>/blob/<default-branch>/<path>`, plus the finding anchor (e.g. `#sec-001`).

<issue-template>
## Parent

#<tracking issue>

## Findings

- [SEC-001: <title>](<link to findings/SECURITY.md#sec-001>)

## Decisions

- <ADR links, or "None">

## What to change

<The observable change, in the glossary's terms. No file paths or code snippets; the findings hold the evidence.>

## Acceptance criteria

- [ ] <criterion>

## Blocked by

- #<issue>, or "None - can start immediately"
</issue-template>

## 6. Finish

- Report the tracking issue, the issues created, and the findings left `Pending`.
- Tell the user to commit and push `docs/audits/<audit-name>/` and any new ADRs, so the links in the issues work.
- The tracking issue stays open. Never close it. Run `/findings-to-issues` again after reviewing more findings, then `/implement` on the issues.
