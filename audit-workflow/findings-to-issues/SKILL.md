---
name: findings-to-issues
description: Turn an audit's accepted findings into GitHub issues under one audit tracking issue, grouped and ordered with the user's approval. Safe to run more than once. Use when the user wants to create issues from reviewed audit findings after /review-findings.
argument-hint: "path/to/AUDIT_PLAN.md or audit folder"
disable-model-invocation: true
---

# Findings To Issues

Publish issues for the findings the user accepted in `/review-findings`. Findings use the format in [FINDINGS_FORMAT.md](FINDINGS_FORMAT.md). Board commands are in [BOARD.md](BOARD.md), issue bodies in [ISSUE_TEMPLATES.md](ISSUE_TEMPLATES.md).

Never change project code and never commit.

## 1. Check the setup

- Read the plan given as the argument (a folder means its `AUDIT_PLAN.md`) and its `FINDINGS.md`. If no path was given, list `docs/audits/*/AUDIT_PLAN.md` and ask which one.
- `docs/agents/ISSUE_TRACKER.md` and `docs/agents/KANBAN_BOARD.md` must exist. If either is missing, stop and tell the user to run `/setup-ai-skills`.
- The repo must have a GitHub remote (BOARD.md, "Get the repo"). If not, stop.
- Every label this run will use must exist: `category:audit`, the category labels of the drafted issues (`category:bug`, `category:feature`, `category:enhancement`) and the status labels. Check them all with `gh label list` before creating anything. If one is missing, stop and print the `gh label create` command from the labels table in `docs/agents/KANBAN_BOARD.md`. For `category:audit`:
  ```bash
  gh label create "category:audit" --color "ff5e00" --description "Audit tracking issue: links the audit's findings and the issues made from them"
  ```

## 2. Select the findings

Take every finding whose decision is `Accepted` or `Changed to <verdict>` and whose Issue column is empty. Also take every `partial` finding whose waiting area is now reviewed: it gets a follow-up issue for the part that waited. Those with verdict `Fix`, `Adopt`, `Adapt`, `Fix glossary`, `Needs ADR` or `Needs PRD` may get issues. Accepted `Skip` and `Already covered` findings get `None: Skip` or `None: Already covered` in step 5 and no issue. `Rejected` findings are ignored. A verdict not in this list (a custom verdict from the plan): ask the user in the quiz which of these it acts like.

Report the audit's state: which areas are reviewed, which are audited but not reviewed, which are not audited, and how many findings are still `Pending`. Carry on with what is selected. If nothing is selected, say so and stop.

Read each selected finding's detail file and decision notes, the ADRs they link to, and `CONTEXT.md`. Explore the code where it helps you size and group the work.

## 3. Draft the issues

- **Group related findings into one issue**: same root cause, same module, or one fix that solves them all. Each issue should fit in one fresh context window. A decided `Needs ADR` finding may be grouped with the findings that carry out its ADR.
- **Scope to audited areas only.** If a finding or ADR depends on an area not audited yet, do the part this area owns and put the rest under `## Notes` as waiting for that area. Mark the finding `#<n> (partial: …)` and list it in the tracking issue's "Deferred to later areas".
- **Nothing breaks in between.** If an issue would remove behavior whose replacement waits for another area, it keeps the old behavior exactly as it is. No stopgap designs: a temporary version of another area's part is design work for that area. If that leaves a known bug open, say so under Notes, keep the finding `partial`, and raise it in the quiz.
- **Deferred work no area owns:** write "no audit area covers this" in the partial mark and Notes, and report it to the user.
- **`Needs PRD` findings each get their own issue** and are never grouped with other work.
- **A decided `Needs ADR` finding** becomes work to carry out its decision, whether or not review wrote an ADR (link the ADR if there is one). If the decision needs no code change, propose no issue: `None: decision only, no code change`.
- **`Fix glossary`**: if review already updated `CONTEXT.md` and other issues cover the code, propose no issue (`None: glossary updated in review; code changes in #…`). If code must change, fold it into the issue that owns that code.
- **Order the work.** Prefactoring comes first. An issue is blocked only by issues that truly gate it.
- **Category:** any `Fix` in the group → `category:bug`. Otherwise `Adopt`, `Adapt`, `Fix glossary` and `Needs ADR` → `category:feature`.
- **Column:** a finding with a severity, or in the Must-have for launch bucket, goes to Ready. `Later` goes to Backlog with `status:needs-triage`. A group takes the most urgent column of its findings. Put the bucket in the body. `Needs PRD` issues always go to Backlog, whatever their bucket, because they need `/requirements-clarification` first.
- **AFK or HITL:** AFK issues can be built and merged without a human. HITL issues need one, e.g. for a design review. Prefer AFK. Backlog issues record it under Notes, since their label is `status:needs-triage`.

## 4. Quiz the user

Present the issues as a numbered list. For each: title, findings covered (IDs) with severity or bucket, category, column, AFK/HITL, blocked by, linked ADRs, and anything deferred to other areas. List the `Needs PRD` issues separately, and list the accepted findings that get no issue, with the reason.

Ask whether the grouping, order, categories and AFK/HITL marks are right, and whether anything should be split or merged. Tell the user that published issues can still be edited, closed or split on GitHub, but re-running this skill won't regroup them. Iterate until the user approves.

## 5. Publish

Write issue bodies to a temporary folder outside the repo. Link files as `https://github.com/<owner>/<repo>/blob/<default-branch>/<path>`, plus the finding anchor (e.g. `#sec-001`).

1. Get the repo and board configuration (BOARD.md).
2. **Tracking issue.** If `FINDINGS.md` has a `Tracking issue:` line, reuse that issue; if it is closed or missing, stop and ask. Otherwise create one titled `Audit: <plan's H1>`. Body: a one-paragraph summary, links to `AUDIT_PLAN.md` and `FINDINGS.md`, an "Areas" line (reviewed / audited, not reviewed / not audited), an empty "Deferred to later areas" list, and "The work issues are listed under Sub-issues." Label `category:audit,status:in-progress`, move it to In progress, and add `Tracking issue: #<n>` below the `Plan:` line of `FINDINGS.md`.
   - When reusing it, list its sub-issues first (BOARD.md). If one matches a drafted issue (e.g. a run that stopped before `FINDINGS.md` was updated), don't create it again: fill in `FINDINGS.md` from it.
   - A parent holds at most 100 sub-issues. If the existing ones plus the new ones would go over (on a new tracking issue too), stop and tell the user before creating anything.
3. **Work issues**, in dependency order, using the work issue template in [ISSUE_TEMPLATES.md](ISSUE_TEMPLATES.md). Create each as a sub-issue of the tracking issue with its labels and blockers (BOARD.md). Labels: the category plus `status:ready-for-agent` (AFK) or `status:ready-for-human` (HITL) for Ready, or `status:needs-triage` for Backlog. Move it to its column.
4. **`Needs PRD` issues**, also as sub-issues, using the Needs PRD template in ISSUE_TEMPLATES.md. Label `category:enhancement,status:needs-triage` and move to Backlog.
5. After each issue, in the same step: put `#<n>` (or `#<n> (partial: …)`) in each covered finding's Issue column in `FINDINGS.md`, and write the same value on the `Issue:` line of its decision notes. A finding covered by several issues lists them all (`#101, #104`). A follow-up issue for a partial finding is added to the list, and the `partial` note is removed once nothing waits. Each accepted finding that gets no issue gets `None: <reason>` in both places.
6. Once the work issues exist, update the tracking issue's body (BOARD.md): the Areas line, and the Deferred list with each item's area and issue number.

## 6. Finish

- Report the tracking issue, the issues created by column, the findings that got `None`, what is deferred to later areas, the findings left `Pending`, and the areas not yet audited or reviewed.
- Tell the user to commit and push `docs/audits/<audit-name>/`, new ADRs and `CONTEXT.md`, so the links in the issues work.
- The tracking issue stays open. Never close it. Run `/findings-to-issues` again after more areas are reviewed, then `/implement` on the issues.
