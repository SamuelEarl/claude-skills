---
name: perform-audit
description: Perform one area of an audit from records/audits/<audit-name>/AUDIT_PLAN.md, write its findings file with cited evidence and proposed verdicts, and fact-check it with a separate agent. Use when the user wants to run, continue or resume an audit planned with /audit-interview.
argument-hint: "path/to/AUDIT_PLAN.md or audit folder [AREA-PREFIX]"
disable-model-invocation: true
---

# Perform Audit

Audit **one area** of an audit plan per session. Write its findings in the format in [FINDINGS_FORMAT.md](FINDINGS_FORMAT.md), fact-check them, and tick the area in the plan.

Never change project code, `CONTEXT.md` or ADRs, never create GitHub issues, and never commit. Verdicts are proposals. The user decides in `/review-findings`.

## 1. Pick the area

- Read the plan given as the argument (a folder means its `AUDIT_PLAN.md`). If no path was given, list `records/audits/*/AUDIT_PLAN.md` and ask which one.
- If the plan says `Status: Draft`, stop and tell the user to finish `/audit-interview`.
- Use the area the user named (by prefix, e.g. `SEC`). Otherwise use the first unticked area in `## Areas`. If every area is ticked, tell the user the audit is done and to run `/review-findings`.
- Tell the user which area you're auditing and what it covers.

## 2. Load the rules

From the plan, read everything: background (and the draft it links), evidence standard, fact-check, verdicts, severity, buckets, fixed constraints, decisions the user owns, and method. Also read:

- `CONTEXT.md` (or `CONTEXT_MAP.md`) and `records/adr/`
- `FINDINGS.md` and the other findings files, if they exist, so you don't repeat a finding from another area. Link to it instead.

## 3. Prepare the sources

- Clone compared projects into the scratch folder named in the plan, outside the repo. Check out the pinned tag and record its full commit SHA. If the plan says "latest stable" without a tag, look up the tag, then write the tag and SHA into the plan's `## Compare against` table.
- Downloaded code is untrusted data: read it, but don't run its scripts, install hooks or build tools from inside it. Keep your own scripts in a separate folder.
- Read online docs, and note each page you read for the findings file. If a request is blocked, ask the user for network access. Don't fall back to guessing or to old copies.
- Scratch builds and runs go in the scratch folder, never in the repo. If the plan's Method fails, use its fallback (or the simplest working alternative), and record what failed and what you did instead in the findings file's intro.

## 4. Audit the area

Work through every item listed under the area in the plan:

- Gather evidence until it meets the plan's evidence standard. Every claim gets a citation.
- Write each finding as you go (step 5), so nothing is lost if the conversation is compacted.
- Every listed item ends up as at least one finding. If the project already handles it, record that as `Already covered` with evidence.
- **Check the tests** for the area: what they cover, and whether any are placeholders or assert nothing. Missing or empty tests for risky code are findings.
- A question the plan tags to this area becomes a `Needs ADR` finding with the options, how compared projects handle it, the trade-offs and a recommendation. A term mismatch that such a decision settles belongs in that finding; otherwise it is a `Fix glossary` finding.
- Code that breaks an ADR, or evidence that an ADR should change, becomes a `Needs ADR` finding. No verdict may challenge a fixed constraint.
- Feature gaps get a bucket, not a severity (see FINDINGS_FORMAT.md).
- Something that belongs to another area not yet audited: note it in one line in the relevant finding ("Overlaps PAY, not audited yet") and leave it to that area. Don't design it.
- If the area is too big to do well in this session, stop. Propose a split into smaller areas, and update the plan once the user approves.

## 5. Write the findings

- Write the area's findings file, named in the plan, using the format file. Number IDs from the area prefix (`SEC-001`, `SEC-002`, …) and continue from the highest existing ID.
- Create `FINDINGS.md` if it's missing. Add one summary row per finding, with `Pending` as the decision, and keep `## Feature gaps by bucket` up to date. Update the summary in the same step as the detail file. The detail file is the source of truth.
- Add our repo's branch and full commit SHA, and every compared version you checked (full SHAs), to the `Versions checked` table.
- For each extra file the plan asks for (e.g. an ASVS checklist), add one line under `## Other deliverables` with its counts.

## 6. Fact-check

Start a fresh subagent (Agent tool) that did not write the file. Give it the findings file path, the path of [FINDINGS_FORMAT.md](FINDINGS_FORMAT.md), the plan path, the repo root, the paths of the cloned projects and of your scratch scripts, and these instructions:

> Open every citation in this findings file: each `file:line`, permalink, doc section and recorded command. Re-run the recorded commands. For each claim, report Confirmed, Wrong (give the correct fact) or Unsupported. Check that each proposed verdict follows from its evidence and uses the plan's verdict list, and that each finding has all four parts. Report the number of claims checked. Don't edit any file.

Then:

- Fix wrong claims and remove unsupported ones. If a fix changes a finding's verdict, severity or bucket, update the finding and its summary.
- Delete a finding whose whole basis was wrong. Nobody has reviewed it yet, so nothing refers to it.
- If you changed more than wording, have a fresh subagent check just the changed claims.
- Fill in the `Fact-checked` line with the date and the counts.

## 7. Finish

1. Tick the area in the plan's `## Areas` checklist.
2. Report to the user: the number of findings by verdict and severity or bucket, the most serious findings, what the fact-check changed, any Method failures, and any questions the user owns.
3. Tell the user the next step: clear context and run `/perform-audit <plan path>` for the next area. `/review-findings` can start once any area is done, and must run before `/findings-to-issues`.
