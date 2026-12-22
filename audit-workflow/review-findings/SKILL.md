---
name: review-findings
description: Walk the user through an audit's proposed verdicts area by area, record each decision in the findings files, and write accepted ADRs and CONTEXT.md terms the decisions settle. Use when the user wants to review, approve or decide audit findings written by /perform-audit, before creating issues.
argument-hint: "path/to/AUDIT_PLAN.md or audit folder [AREA-PREFIX]"
disable-model-invocation: true
---

# Review Findings

The audit proposes; the user decides. Go through one area's pending findings, record the user's decisions in the format in [FINDINGS_FORMAT.md](FINDINGS_FORMAT.md), and write the ADRs and glossary terms those decisions settle.

Never change project code, never create GitHub issues, and never commit.

## 1. Pick the area

- Read the plan given as the argument (a folder means its `AUDIT_PLAN.md`) and its `FINDINGS.md`. If no path was given, list `records/audits/*/AUDIT_PLAN.md` and ask which one.
- Only review areas that are ticked in the plan. An unticked area hasn't been fact-checked yet.
- Use the area the user named. Otherwise use the first ticked area that still has `Pending` findings.
- If no ticked area has pending findings: tell the user which areas are still unaudited (run `/perform-audit` next), or, if every area is ticked and reviewed, that the review is done. Either way they can run `/findings-to-issues` now for the reviewed areas.

## 2. Load the context

Read the area's findings file (the name in the plan). If the plan compares against a project, its clone is in the plan's scratch folder; if it's gone, clone it again at the SHA in `FINDINGS.md`'s `Versions checked`. Read the plan's verdicts, severity, buckets, fixed constraints and decisions the user owns, plus `CONTEXT.md` and `records/adr/`. Tell the user the area and how many findings are pending. The first time a bucket comes up, explain it in one line: severity says how bad, the bucket says when (e.g. Must-have for launch, Later), the verdict says what to do.

## 3. Batch the no-action findings

Show the pending findings with verdict `Already covered` or `Skip` as one list, with a one-line reason each:

> These 8 findings need no action: SEC-004 Already covered (CSRF tokens on all forms), SEC-007 Skip (no file uploads exist), … Accept all, or name the ones you want to discuss.

Record the accepted ones (step 5). Any the user names join the one-at-a-time queue.

## 4. Decide the rest one at a time

Order: severity first (Critical to Info), then Must-have for launch, then Later. Within a level, a `Needs ADR` comes before the findings that depend on its decision; otherwise go by ID. Show for each:

- the ID, title, and severity or bucket
- the evidence in two or three lines, with a link to the finding
- the proposed verdict and recommendation, or for a question the user owns, the options and trade-offs
- your recommendation: accept, change (to which verdict, severity or bucket) or reject, and why

Then wait for the answer. The user may accept, change the verdict, severity or bucket (a severity or bucket change alone is still `Accepted`), reject, ask you to check something, or skip the finding for now (it stays `Pending`). A short answer that repeats the proposed verdict ("Fix", "accept") means Accepted. If the user shows a claim is wrong, check it, correct the evidence, and say so in the decision notes.

- If the verdict changes between a defect (`Fix`, `Needs ADR`, `Fix glossary`) and a feature gap (`Adopt`, `Adapt`, `Needs PRD`), ask for the new bucket or severity.
- If a decision changes your recommendation for a later finding, say so when you reach it, and update its Recommendation text.
- If a decision widens the scope (e.g. a Later feature moved to Must-have, or a PRD's scope grown), name the knock-on effects: other findings, the launch list, areas not yet audited.
- A `Needs PRD` finding that bundles several features: ask which of them are in scope, and record the answer.
- A decision that depends on an area not audited yet: decide what this area needs now, and record what waits for that area. Don't design it.

Record each decision right away, before the next question.

## 5. Record the decision

In the same step, update:

- the finding's `Decision` line: `Accepted`, `Changed to <verdict>` or `Rejected`. Never edit `Proposed verdict`.
- its `### Decision notes`, one dated entry per decision: what was decided, the option chosen for a `Needs ADR` (and that it differs from the recommendation, if it does), the reason (required for `Rejected`, for any change to `Skip`, and for choosing against the recommendation), and any changed severity or bucket. Later entries are added below; never rewrite earlier ones.
- its summary row in `FINDINGS.md`, and the `## Feature gaps by bucket` list if its bucket changed

For a `Needs ADR`, record the decision now and add the ADR link when step 6 writes it.

## 6. Write what the decision settles

**ADRs.** When a decision passes all three tests in [ADR_FORMAT.md](ADR_FORMAT.md) (hard to reverse, surprising without context, the result of a real trade-off), draft the ADR. A decided `Needs ADR` finding usually passes, but not always.

- If the plan compares against a project, check its pinned source before the ADR follows or departs from that project's design. Default to its design and values unchanged; cite the permalinks.
- The ADR records what the user decided and nothing more. Show the draft and flag every detail beyond the decision (new names, values, extra rules) so the user can approve or drop it. Leave parts that belong to unaudited areas to those areas.

Once the user approves the text:

- Write it to `records/adr/` with the next number, in the file-name style and layout ADR_FORMAT.md gives (the repo's existing style wins).
- Set the status to `accepted`, because the user made the decision in this review, and add the `Source:` line.
- If it overturns an existing ADR, set that ADR's status to `superseded by ADR-NNNN` and link both ways.
- Add `ADR: [NNNN](<relative path>)` to the finding's decision notes.

**Glossary.** When the user settles a `Fix glossary` finding, or another decision settles a term, draft the `CONTEXT.md` change using [CONTEXT_FORMAT.md](CONTEXT_FORMAT.md), show it, and write it once approved. Fix format problems only in the entries you touch. Questions outside the audit's scope go in the decision notes as open, not into `CONTEXT.md`. In the decision notes, say whether code must change to match and which findings already cover that code.

## 7. Finish

When the area has no pending findings, or the user wants to stop:

1. If nothing in the area is `Pending`, set its findings file's `Reviewed:` date.
2. Report the decisions by type, changed severities and buckets, the ADRs written, the `CONTEXT.md` changes, and any findings left `Pending`. Remind the user to commit the ADRs and `CONTEXT.md` with the audit folder.
3. Tell the user the next step: the next area to review, or `/perform-audit` for the next unaudited area. `/findings-to-issues` can run for any reviewed area.
