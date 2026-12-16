# Audit Workflow - Initial Ideas

## Step 1: Create an audit plan

### Invoke the `/audit-interview` skill

This skill will interview you and ask questions about the audit that you want to perform. It will start by asking for your general ideas for the audit. You need to describe to Claude what you want to audit and provide as much detail as you can. Then Claude will perform a deep interview with clarifying questions until all the ideas for the audit have been gathered.

This skill is similar to the `/requirements-clarification` skill only it doesn’t take a file as input.

### Invoke the `/interview-to-audit-plan` skill

When you are done with the interview, invoke the `/interview-to-audit-plan` skill.

This skill will take the audit plan that has been created in Claude’s memory and create a `@/docs/audits/<name-of-audit>/AUDIT_PLAN.md` file.


## Step 2: Perform the audit

### Invoke the `/perform-audit` skill

Invoke the `/perform-audit` skill and feed it the `AUDIT_PLAN.md` file from the previous step.

This skill will perform the actual audit. The output of the audit should be a `@docs/audits/<audit-name>/findings/AUDIT_FINDINGS.md` file. If this is a big audit and more files are needed to organize the findings, then those files should go in the `@docs/audits/<audit-name>/findings/` folder.

## Step 3: Create a PRD

Invoke the `/audit-findings-to-prd` skill and feed it the `AUDIT_FINDINGS.md` file.

This skill is similar to the `/requirements-to-prd` skill, only this skill takes the audit findings file as input.
