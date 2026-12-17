# Audit Workflow - Initial Ideas

I want to create a new "Audit Workflow" that will require new Claude skills. I have outlined the initial steps for this workflow in this file along with a brief description of the new skills that I need for each step. However, this workflow flawed or maybe it doesn't fit an audit workflow very well. Will you suggest a workflow for performing an audit and that ultimately turns that audit into GitHub issues that can be implemented? 

I have copied some examples of audits that I want to perform in the @audit-workflow/audit-examples/ directory. The @audit-workflow/audit-examples/design-engine-audit/ directory contains an audit that I actually completed, but it used the top-down-software-engineering workflow, which worked fine but wasn't a great workflow for performing an audit, recording the findings, turning the findings into a PRD, and then finally turning the PRD into issues.

Once we get the workflow figured out, then I need your help to create the new skills for the workflow. Those skills should be placed in the @audit-workflow/ directory. Let's work through each skill one at a time. Ask me any clarifying questions.

The following is a question I had about my original workflow idea, but it might not apply very well anymore. If it does, then please address it. Otherwise, you can say it doesn't apply anymore.

Question: I want to know if my idea for the `/audit-findings-to-prd` skill will work and if I can use the PRD file that will be created from that skill as input for the @top-down-software-engineering/prd-to-issues/SKILL.md skill.

---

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
