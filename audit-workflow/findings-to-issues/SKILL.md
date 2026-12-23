---
name: findings-to-issues
description: Turn an audit's accepted findings into GitHub issues under one audit tracking issue, plus a file for each finding that needs its own PRD, grouped and ordered with the user's approval. Safe to run more than once. Use when the user wants to create issues from reviewed audit findings after /review-findings.
argument-hint: "path/to/AUDIT_PLAN.md or audit folder"
disable-model-invocation: true
---

# Findings To Issues

Publish issues for the findings the user accepted in `/review-findings`, and write a file for each `Needs PRD` finding. Findings use the format in [FINDINGS_FORMAT.md](FINDINGS_FORMAT.md). Board commands are in [BOARD.md](BOARD.md), work issue bodies in [WORK_ISSUE_TEMPLATE.md](WORK_ISSUE_TEMPLATE.md), and Needs PRD files in [FINDING_THAT_NEEDS_PRD_TEMPLATE.md](FINDING_THAT_NEEDS_PRD_TEMPLATE.md).

Never change project code and never commit.

## 1. Check the setup

- Read the plan given as the argument (a folder means its `AUDIT_PLAN.md`) and its `FINDINGS.md`. If no path was given, list `records/audits/*/AUDIT_PLAN.md` and ask which one.
- `records/agents/ISSUE_TRACKER.md` and `records/agents/KANBAN_BOARD.md` must exist. If either is missing, stop and tell the user to run `/setup-ai-skills`.
- The repo must have a GitHub remote (BOARD.md, "Get the repo"). If not, stop.
- Every label this run may use must exist: `category:audit`, `category:bug`, `category:feature`, `status:in-progress`, `status:ready-for-agent`, `status:ready-for-human` and `status:needs-triage`. Check them all before creating anything (BOARD.md, "Check labels"). For `category:audit`:
  ```bash
  gh label create "category:audit" --color "ff5e00" --description "Audit tracking issue: links the audit's findings and the issues made from them"
  ```

## 2. Select the findings

Take every finding whose decision is `Accepted` or `Changed to <verdict>` and whose Issue column is empty. Also take every `partial` finding whose waiting area is now reviewed: it gets a follow-up issue for the part that waited. Those with verdict `Fix`, `Adopt`, `Adapt`, `Fix glossary` or `Needs ADR` may get issues. `Needs PRD` findings get a file instead of an issue (step 5). Accepted `Skip` and `Already covered` findings get `None: Skip` or `None: Already covered` in step 5 and no issue. `Rejected` findings are ignored. A verdict not in this list (a custom verdict from the plan): ask the user in the quiz which of these it acts like.

Report the audit's state: which areas are reviewed, which are audited but not reviewed, which are not audited, and how many findings are still `Pending`. Carry on with what is selected. If nothing is selected, say so and stop.

Read each selected finding's detail file and decision notes, the ADRs they link to, and `CONTEXT.md`. Explore the code where it helps you size and group the work.

## 3. Draft the issues

- **Issue titles state the change**, in the glossary's terms: "Stop stock going below zero when two Orders reserve the last item".
- **Group related findings into one issue**: same root cause, same module, or one fix that solves them all. Each issue should fit in one fresh context window. A decided `Needs ADR` finding may be grouped with the findings that carry out its ADR.
- **Scope to audited areas only.** If a finding or ADR depends on an area not audited yet, do the part this area owns and put the rest under `## Notes` as waiting for that area. Mark the finding `#<n> (partial: …)` and list it in the tracking issue's "Deferred to later areas".
- **Nothing breaks in between.** If an issue would remove behavior whose replacement waits for another area, it keeps the old behavior exactly as it is. No stopgap designs: a temporary version of another area's part is design work for that area. If that leaves a known bug open, say so under Notes, keep the finding `partial`, and raise it in the quiz.
- **Deferred work no area owns:** write "no audit area covers this" in the partial mark and Notes, and report it to the user.
- **`Needs PRD` findings get no issue.** Each gets its own file, `records/audits/<audit-name>/findings-that-need-prds/<ID>_<NAME>.md` (e.g. `ORD-013_CSV_EXPORT.md`), and is never grouped with other work. `<NAME>` names the feature in two or three words, in UPPER_SNAKE_CASE and the glossary's terms. The file's title is `<ID>: <the feature in words>`, e.g. `ORD-013: CSV export of Orders`. The user copies the file into an `IDEAS_DRAFT.md` for `/ideas-interview` when they are ready to plan it.
- **A decided `Needs ADR` finding** becomes work to carry out its decision, whether or not review wrote an ADR (link the ADR if there is one). If the decision needs no code change, propose no issue: `None: decision only, no code change`.
- **`Fix glossary`**: if review already updated `CONTEXT.md` and other issues cover the code, propose no issue (`None: glossary updated in review; code changes in #…`). If code must change, fold it into the issue that owns that code.
- **Order the work.** Prefactoring comes first. An issue is blocked only by issues that truly gate it.
- **Category:** any `Fix` in the group → `category:bug`. Otherwise `Adopt`, `Adapt`, `Fix glossary` and `Needs ADR` → `category:feature`.
- **Column:** a finding with a severity, or in the Must-have for launch bucket, goes to Ready. `Later` goes to Backlog with `status:needs-triage`. A group takes the most urgent column of its findings. Put the bucket in the body.
- **AFK or HITL:** AFK issues can be built and merged without a human. HITL issues need one, e.g. for a design review. Prefer AFK. Backlog issues record it under Notes, since their label is `status:needs-triage`.

## 4. Quiz the user

Present the issues as a numbered list. For each: title, findings covered (IDs) with severity or bucket, category, column, AFK/HITL, blocked by, linked ADRs, and anything deferred to other areas. List the `Needs PRD` files separately (file name, finding, bucket, scope decided in review), and list the accepted findings that get no issue, with the reason.

Ask whether the grouping, order, categories and AFK/HITL marks are right, and whether anything should be split or merged. Tell the user that published issues can still be edited, closed or split on GitHub, but re-running this skill won't regroup them. Iterate until the user approves.

## 5. Publish

Write issue bodies to a temporary folder outside the repo. Link files as `https://github.com/<owner>/<repo>/blob/<default-branch>/<path>`, plus the finding anchor (e.g. `#sec-001`).

1. Get the repo and board configuration (BOARD.md).
2. **Tracking issue.** If `FINDINGS.md` has a `Tracking issue:` line, reuse that issue; if it is closed or missing, stop and ask. Otherwise create one titled `Audit: <plan's H1>`. Body: a one-paragraph summary, links to `AUDIT_PLAN.md` and `FINDINGS.md`, an "Areas" line (reviewed / audited, not reviewed / not audited), an empty "Deferred to later areas" list, an empty "Need a PRD" list, and "The work issues are listed under Sub-issues." Label `category:audit,status:in-progress`, move it to In progress, and add `Tracking issue: #<n>` below the `Plan:` line of `FINDINGS.md`.
   - When reusing it, list its sub-issues first (BOARD.md). If one matches a drafted issue (e.g. a run that stopped before `FINDINGS.md` was updated), don't create it again: fill in `FINDINGS.md` from it.
   - A parent holds at most 100 sub-issues. If the existing ones plus the new ones would go over (on a new tracking issue too), stop and tell the user before creating anything.
3. **Work issues**, in dependency order, using [WORK_ISSUE_TEMPLATE.md](WORK_ISSUE_TEMPLATE.md). Create each as a sub-issue of the tracking issue with its labels and blockers (BOARD.md). Labels: the category plus `status:ready-for-agent` (AFK) or `status:ready-for-human` (HITL) for Ready, or `status:needs-triage` for Backlog. Move it to its column.

   After creating each issue, before the next one: put `#<n>` (or `#<n> (partial: …)`) in each covered finding's Issue column in `FINDINGS.md`, and write the same value on the `Issue:` line of its decision notes. The `Issue:` line is the last line of the decision notes. A finding covered by several issues lists them all (`#101, #104`). A follow-up issue for a partial finding is added to the list, and the `partial` note is removed once nothing waits.
4. **`Needs PRD` files.** Write each one to `findings-that-need-prds/`, next to `FINDINGS.md`, using [FINDING_THAT_NEEDS_PRD_TEMPLATE.md](FINDING_THAT_NEEDS_PRD_TEMPLATE.md). If the file already exists, leave it as it is. These files are not published to GitHub. After writing each one, put `None: needs PRD, see /records/audits/<audit-name>/findings-that-need-prds/<file>` in the finding's Issue column and on its `Issue:` line. The path starts at the repo root, so it is right from both files.
5. Each other accepted finding that gets no issue gets `None: <reason>` in both places.
6. Once the work issues and files exist, update the tracking issue's body (BOARD.md): the Areas line, the Deferred list with each item's area and issue number, and the "Need a PRD" list with a link to each file.

## 6. Finish

- Report the tracking issue, the issues created by column, the files written under "Need a PRD", the findings that got `None`, what is deferred to later areas, the findings left `Pending`, and the areas not yet audited or reviewed.
- Tell the user to commit and push `records/audits/<audit-name>/`, new ADRs and `CONTEXT.md`, so the links in the issues work.
- For each "Need a PRD" file: to plan it, copy it into `records/ideas/<idea-name>/IDEAS_DRAFT.md` and run `/ideas-interview` on that file. Keep the audit folder until every file has become a PRD or been dropped.
- Tell the user they can turn on the board's "Parent issue" and "Sub-issue progress" fields (BOARD.md, "Show progress on the board").
- The tracking issue stays open. Never close it. Run `/findings-to-issues` again after more areas are reviewed, then `/implement` on the issues.
