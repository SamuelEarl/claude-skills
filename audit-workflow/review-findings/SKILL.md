---
name: review-findings
description: Walk the user through an audit's proposed verdicts area by area, record each decision in the findings files, and write accepted ADRs and CONTEXT.md terms the decisions settle. Use when the user wants to review, approve or decide audit findings written by /perform-audit, before creating issues.
argument-hint: "path/to/AUDIT_PLAN.md [AREA-PREFIX]"
disable-model-invocation: true
---

# Review Findings

The audit proposes; the user decides. Go through one area's pending findings, record the user's decisions in the format in [FINDINGS_FORMAT.md](FINDINGS_FORMAT.md), and write the ADRs and glossary terms those decisions settle.

Never change project code, never create GitHub issues, and never commit.

## 1. Pick the area

- Read the plan given as the argument and its `FINDINGS.md`. If no path was given, list `docs/audits/*/AUDIT_PLAN.md` and ask which one.
- Only review areas that are ticked in the plan. An unticked area hasn't been fact-checked yet.
- Use the area the user named. Otherwise use the first ticked area that still has `Pending` findings.
- If no ticked area has pending findings: if every area is ticked, tell the user the review is done and to run `/findings-to-issues`. Otherwise tell them to run `/perform-audit` for the next area.

## 2. Load the context

Read the area's `findings/<AREA>.md`, the plan's verdicts, fixed constraints and decisions the user owns, plus `CONTEXT.md` and `docs/adr/`. Tell the user the area and how many findings are pending.

## 3. Batch the no-action findings

Show the pending findings that lead to no work (verdict `Already covered` or `Skip`, or severity `Info`) as one list, with a one-line reason each:

> These 8 findings need no action: SEC-004 Already covered (CSRF tokens on all forms), SEC-007 Skip (no file uploads exist), … Accept all, or name the ones you want to discuss.

Record the accepted ones (step 5). Any the user names join the one-at-a-time queue.

## 4. Decide the rest one at a time

Take the remaining pending findings, most severe first. For each one, show:

- the ID, title and severity
- the evidence in two or three lines, with a link to the finding
- the proposed verdict and recommendation, or for a question the user owns, the options and trade-offs
- your recommendation: accept, change (to which verdict or severity) or reject, and why

Then wait for the answer. The user may accept, change the verdict or severity, reject, ask you to check something, or skip the finding for now (it stays `Pending`). If the user shows a claim is wrong, check it, correct the evidence, and say so in the decision notes.

Record each decision right away, before the next question.

## 5. Record the decision

In the same step, update:

- the finding's `Decision` line: `Accepted`, `Changed to <verdict>` or `Rejected`
- its `### Decision notes`: the date, what was decided, the reason (required for `Rejected` and for any change to `Skip`), and any changed severity
- its summary row in `FINDINGS.md`

## 6. Write what the decision settles

**ADRs.** When a decision passes all three tests in [ADR_FORMAT.md](ADR_FORMAT.md) (hard to reverse, surprising without context, the result of a real trade-off), draft the ADR and show it to the user. A decided `Needs ADR` finding usually passes, but not always. Once the user approves the text:

- Write it to `docs/adr/` using the repo's existing file-name style and the next number.
- Set `Status: accepted`, because the user made the decision in this review. Name the finding ID it came from.
- If it overturns an existing ADR, set that ADR's status to `superseded by ADR-NNNN` and link both ways.
- Add the ADR's path to the finding's decision notes.

**Glossary.** When the user settles a `Fix glossary` finding, update `CONTEXT.md` right away using [CONTEXT_FORMAT.md](CONTEXT_FORMAT.md). If code has to be renamed to match, the finding stays `Accepted` so `/findings-to-issues` creates an issue for it.

## 7. Finish

When the area has no pending findings, or the user wants to stop:

1. Report the decisions by type, the ADRs written, the `CONTEXT.md` terms added, and any findings left `Pending`.
2. Tell the user the next step: clear context and run `/review-findings <plan path>` for the next area. Once every area is reviewed, run `/findings-to-issues <plan path>`.
