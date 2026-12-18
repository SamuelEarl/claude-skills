---
name: implement
description: Implement a single issue using test-driven development. Requires a GitHub issue number or link as input, extracts what to build and acceptance criteria, then drives a red-green-refactor loop scoped to that issue. Use when user wants to implement an issue, build a feature from a ticket, or TDD a specific issue.
argument-hint: <issue number or link>
disable-model-invocation: true
---

# Implement

Implement a single issue using TDD.

There are two kinds of work issue:

- **Layer slices** have a `## Layer` section (UI, API, or DB) and are built top-down. A **UI-layer** issue is built against a **stub that returns dummy data**: do not reach for the real API or DB; implement and test the UI down to the stub seam named in the issue. An **API** or **DB** issue replaces the stub the layer above it stands on. Honor the issue's `## Layer` and stub seam: build only that layer.
  - A **Prefactoring** slice also has a `## Layer` section, but has no stub and replaces none. Build only the change it describes. Existing behavior must still work.
  - A **Decision** slice has nothing to build. See the stop list under "Input".
- **Audit work issues** have a `## What to change` section and no `## Layer`. Build the whole change, through every layer it touches, with no stubs. Read the findings and ADRs the issue links to first: they hold the evidence and the decisions. Respect `## Notes`: anything listed there as waiting for another area stays as it is.

An issue with neither section (e.g. a bug report) is built as a whole change too.

Board commands are in [BOARD.md](BOARD.md).

Use /tdd where possible, at pre-agreed seams.

Run typechecking regularly, single test files regularly, and the full test suite once at the end.


## Input

The user must provide a GitHub issue number or link as an argument. If neither is provided, ask the user for it with these instructions:

**How to find the issue link:**
1. Open the issue in GitHub
2. Click the "Issue body actions" button at the top of the issue (i.e. the three dots at the top of the issue)
3. Select "Copy link"
4. Paste that link here

Before proceeding, check that `docs/agents/ISSUE_TRACKER.md` exists. If it does not, stop and tell the user to run `/setup-ai-skills` first.

Fetch the issue: `gh issue view <n> --json number,title,body,comments,labels,state,parent,blockedBy`. Stop if it is:

- **Closed:** it is already done.
- **`category:prd` or `category:audit`:** it holds other issues and has no work of its own. List its open sub-issues that nothing blocks (BOARD.md) and ask which one to implement.
- **A Decision slice** (its `## Layer` section says Decision): the user answers it, not you. Show the question, its options and the recommendation, and say where the issue wants the answer recorded (an ADR, or a comment on the issue). Don't build anything or change the issue's status.
- **`status:needs-triage`:** it is still in the Backlog. Ask the user whether it is ready to build, or should go through `/ideas-interview` first.

Extract:

- **What to build** (or **What to change**): the scope of this issue
- **Acceptance criteria**: these become the behaviors to test
- **Blockers**: from two places, because older issues only have the second:
  - `.blockedBy.nodes[]` in the JSON
  - The `## Blocked by` section of the body. Check each number's state with `gh issue view <m> --json state,title`.

If any blocker is still open, stop and tell the user which. Continue only if they say to.

If the issue has a parent or links to related context, read those too. For a layer slice, read the parent PRD and the slice it is blocked by.

## Update issue status

Get the repo and the board configuration (BOARD.md). Before beginning implementation, change the issue's status to `status:in-progress`, which also moves it to the In progress column with `IN_PROGRESS_OPTION_ID` (BOARD.md, "Change an issue's status").

## When You Encounter Errors

**STOP. DO NOT push through with trial and error.**

When tests fail unexpectedly or you encounter errors during implementation:

1. **Stop coding immediately** — Don't attempt fixes based on guesses
2. **Research thoroughly** — Understand the root cause before proceeding:
   - Read relevant documentation
   - Search the codebase for similar patterns
   - Check error messages carefully for hints
   - Look up unfamiliar APIs or frameworks
   - Review the project's conventions and patterns
3. **Learn what to do** — Form a clear understanding of the correct approach
4. **Then proceed** — Only write code once you understand the solution

**Why this matters**: Trial and error wastes time, introduces bugs, and creates technical debt. Five minutes of research often saves an hour of debugging. If you're guessing, you're not learning.


## When implementation is complete, document changes and prepare for QA

Once done, use /code-review to review the work.

Update the GitHub issue to prepare for quality assurance:

1. **Add "Agent QA" section** to the issue body with a list of all files that were added or modified during implementation:

```markdown
## Agent QA

Files changed during implementation:
- `path/to/file1.ts` - Added new module for X
- `path/to/file2.test.ts` - Tests for X
- `path/to/file3.ts` - Updated to integrate with X
```

   Add it to the current body; don't replace the rest. If the issue already has this section, update it.

2. **Change the issue's status** to `status:in-review`, which also moves it to the In review column with `IN_REVIEW_OPTION_ID` (BOARD.md, "Change an issue's status").

3. **Inform the user**: "Implementation complete. The issue has been documented and labeled for QA. You can now run `/qa #<issue-number>` to perform quality assurance."
