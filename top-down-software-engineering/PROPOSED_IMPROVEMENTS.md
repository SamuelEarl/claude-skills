**Prompt:** `Read top-down-software-engineering/PROPOSED_IMPROVEMENTS.md and let's brainstorm the improvements together.`

# Proposed Updates to the Top-down Software Engineering Workflow

I would like to improve the skills in the `top-down-software-engineering` directory to use some of the concepts that the skills in the `audit-workflow` directory use.

These are a few ideas. Please suggest any other improvements that you think could be made and let's brainstorm these improvements together.

1. Combine the `/requirements-clarification` and `/summarize` skills into one skill named `/ideas-interview`. The output would be an `IDEAS.md` file. This would be similar to the `/audit-interview` skill.
2. The `/requirements-to-prd` skill should be renamed to `/ideas-to-prd` and should take an `IDEAS.md` file as input instead of a `REQUIREMENTS_CLARIFICATION_SUMMARY.md` file. 
3. Should the PRD use sub-issues, like the Audit Workflow does?
4. `/ideas-interview` should write each decision to `IDEAS.md` as soon as it is made, not keep decisions in the conversation until the end. This is how the audit-workflow skills work: `/audit-interview` updates `AUDIT_PLAN.md` after each decision and adds it to the plan's Interview log, with the alternatives the user rejected, and `/review-findings` records each decision before asking the next question. Nothing is lost if the conversation is compacted or stops early, and a later session can resume from the file.

## Context for the next session

The `audit-workflow` skills were built and dry-run tested in an earlier session. Read `audit-workflow/README.md` and the four skills before brainstorming. Concepts that may carry over:

- **One interview skill, one planning file.** `/audit-interview` writes `AUDIT_PLAN.md`, which has a `Status: Draft | Ready` line. Later skills refuse a Draft.
- **Decisions are written down as they are made.** Each answer goes into the file right away, so nothing depends on the conversation's memory.
- **A review checkpoint.** `/review-findings` has the user decide every proposed verdict before anything reaches GitHub, and writes the ADRs and `CONTEXT.md` terms those decisions settle.
- **A tracking issue with sub-issues.** `/findings-to-issues` creates one parent issue and creates every work issue as its sub-issue (`gh issue create --parent`), with GitHub issue dependencies (`--blocked-by`).
- **A quiz before publishing, and safe re-runs.** The user approves the grouping, order, categories and AFK/HITL marks first. Each finding's Issue column records `#n` or `None: <reason>`, so a re-run only picks up new work.
- **Self-contained skill folders.** Format files are copied into each skill that needs them, and every copy is kept identical.

Lessons from the dry runs that may apply here:

- Give rules exact values (e.g. the `None: <reason>` forms), not just descriptions.
- Say what each step does on a re-run, and what happens to work that is only partly done.
- Check every label and setup file before creating anything on GitHub.
- No stopgap designs for work that belongs to a later step. Keep the old behavior and note what waits.
- Test each skill with a cold-start dry run: a fresh agent runs it on a throwaway repo, prints every gh command, and publishes nothing.
