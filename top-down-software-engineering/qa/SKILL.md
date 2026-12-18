---
name: qa
description: Perform agent quality assurance and generate a Human QA Plan for implemented issues. Requires a GitHub issue number or link with an "Agent QA" section. Use when user wants to QA implemented code, review changes, or create a QA handoff plan.
argument-hint: <issue number or link>
disable-model-invocation: true
---

# QA

Perform quality assurance on implemented code and create a detailed Human QA Plan.

## Input

The user must provide a GitHub issue number or link as an argument. If neither is provided, ask the user for it with these instructions:

**How to find the issue link:**
1. Open the issue in GitHub
2. Click the "Issue body actions" button at the top of the issue (i.e. the three dots at the top of the issue)
3. Select "Copy link"
4. Paste that link here

The issue must have an "Agent QA" section that lists the files changed during implementation.

Board commands are in [BOARD.md](BOARD.md).

## Process

### Phase 1: Initial Agent QA

#### 1. Check the setup

Check that `docs/agents/ISSUE_TRACKER.md` exists. If it does not, stop and tell the user to run `/setup-ai-skills` first.

Get the repo and the board configuration (BOARD.md).

#### 2. Fetch the issue and gather context

1. Fetch the issue: `gh issue view <n> --json number,title,body,comments,labels,state,parent`
2. **Check its state and label.** If it is closed, stop and tell the user. If it is a **Decision** slice (in its `## Layer` section), there is no code to review: stop, and tell the user to record the decision where the issue says and then close it. If its label isn't `status:in-review`, tell the user what it is and ask whether to carry on.
3. **Find the "Agent QA" section** and extract the list of files that were changed. If the section is missing, tell the user that this issue was not prepared for QA (it needs to go through `/implement` first), and stop.
4. **Compare that list with the code**: `git status`, and the diff or commits for this issue. Review files that belong to this issue even if the list leaves them out, and tell the user about any difference.
5. **Read the context:** the parent issue (for a slice, its PRD), `docs/agents/DOMAIN.md` if it exists, and the `CONTEXT.md` and ADRs it points to.

If the issue already has a "Human QA Plan" or "Agent Code Review Findings" section, this is a re-run. Read them; step 11 replaces them. If there is a plan, ask whether the Human QA is done. If it is, take the result to step 12 ("When the user comes back") instead of reviewing again.

#### 3. Perform agent code review (initial round)

First check whether the issue has a `## Layer` section.

**With a layer:** A **UI-layer** issue is built and QA'd **against a stub returning dummy data** — do not flag "talks to a stub instead of the real API/DB" or "no persistence" as a defect; that is by design and is delivered by the later API/DB passes. Review the UI's behavior down to its stub seam. For an API/DB issue, verify it correctly replaces the stub the layer above it stood on.

A **Prefactoring** slice replaces no stub: check that it changed only what it says and that existing behavior still works.

**Without a layer** (e.g. an audit work issue, which has `## What to change`): review the whole change through every layer it touches. Nothing should be stubbed, so a leftover stub is a defect. For an audit issue, also check that the change settles the findings it links to and follows the linked ADRs. Work that `## Notes` says is waiting for another area is not a defect.

**Check every acceptance criterion against the code**, one by one, and note the evidence (a test, or the code that does it). An unmet criterion is a finding of at least High severity.

**Run the tests:** the project's full test suite, plus typechecking and linting if it has them. A failure this change causes is a finding of at least High severity. If a failure was there before, say so. If tests can't be run, tell the user why.

Then review each changed file. Focus on:

**Correctness:**
- Logic errors or bugs
- Edge cases not handled
- Incorrect assumptions
- Error handling gaps

**Code Quality:**
- Readability and maintainability
- Naming clarity
- Code duplication
- Unnecessary complexity
- Adherence to project patterns (`CONTEXT.md`, ADRs)
- Formatting and style compliance (check eslint.config.js, .prettierrc, or similar config files)

**Testing:**
- Test coverage for critical paths
- Test quality (behavior vs implementation testing)
- Missing test cases
- Test clarity and maintainability

**Security:**
- Input validation
- Authentication/authorization
- Data sanitization
- Common vulnerabilities (SQL injection, XSS, etc.)

**Performance:**
- Obvious inefficiencies
- Resource leaks
- Unnecessary computations

For each issue found, note:
- File and approximate location
- Severity (Critical, High, Medium, Low)
- Description of the issue
- Suggested fix (if straightforward)

#### 4. Report findings

Report the acceptance criteria (met or not met) and the test results. Then display all findings organized by severity:

**Critical/High Severity Issues:**
Print to terminal with:
- File and location
- Description of the issue
- Why it's critical/high severity
- Suggested fix

**Medium/Low Severity Issues:**
Print to terminal with:
- File and location
- Description of the issue
- Suggested fix (if straightforward)

**If no issues found:**
Report that agent code review passed with no issues.

Give each finding a number, so the user can pick findings by number.

### Phase 2: Agent QA Iteration Loop

#### 5. Ask what to do next

Show the options that apply, with "(recommended)" after the one you recommend:

```
Agent QA round complete. What would you like to do?

1. Fix all findings
2. Fix only the Critical and High findings
3. Fix specific findings (tell me which numbers)
4. Re-run agent QA
5. Create the Human QA Plan
6. Close the issue as complete
```

**For you, not the user:**

| Option | Show it when | Go to |
|---|---|---|
| Fix all | There are unfixed findings | Step 6 |
| Fix Critical and High | There are unfixed findings both at and below High | Step 6 |
| Fix specific findings | There is more than one unfixed finding | Step 6 |
| Re-run agent QA | Always | Step 8 |
| Create the Human QA Plan | Always | Step 9 |
| Close the issue | No Critical or High findings remain | Step 13. If findings are unfixed, record them first (steps 10 and 11, without a plan) |

Recommend fixing while any Critical or High finding remains. Recommend the Human QA Plan only when none do.

Wait for the user's choice.

#### 6. Fix agent-identified issues (if selected)

The user already chose what to fix in step 5 or step 12, so don't ask again.

1. If a fix needs a fact or a decision only the user has, ask for it first. Don't guess.

2. Fix the selected issues. **A bug fix needs a test** that fails without the fix and passes with it. If it can't be tested, say why.

3. Run the tests again, as in step 3

4. Run another agent code review on the changed files (or all files if user requests)

5. Add any files you changed to the issue's "Agent QA" section

6. Report new findings, and the ones still unfixed

7. **Check context window** (see step 7)

8. Return to step 5 (ask what to do next)

#### 7. Context window monitoring

Skip this step if you can't see how full the context window is. Don't guess.

After each QA round (review or fix), check the approximate token count:

- If context window is approaching **~120k tokens**, ask:
  ```
  Context window is at ~120k tokens. Would you like to run the `/compact` command to condense the conversation?
  
  Options:
  - Run /compact now [recommended to prevent context overflow]
  - Continue without compacting [if close to finishing]
  ```

- If user selects "Run /compact now":
  - Instruct user to type `/compact` in the chat
  - Wait for user to run the command
  - Continue after compact completes

#### 8. Re-run agent QA (if selected)

If user selected "Re-run agent QA" in step 5:

1. Ask which files to review:
   - **All files** — Review all files in the "Agent QA" section
   - **Specific files** — User specifies which files

2. Run agent code review on selected files, and run the tests again

3. Report findings

4. Check context window (step 7)

5. Return to step 5 (ask what to do next)

### Phase 3: Human QA Plan Creation

#### 9. Create Human QA Plan (only when user selects "Create the Human QA Plan")

Generate a detailed, step-by-step Human QA Plan that a human can follow to thoroughly test the implemented changes.

For a **UI-layer** issue, the plan tests the UI against the **stub / dummy data** (that is what exists) and must explicitly state what is **deferred to the API and DB passes** (e.g. "real persistence, real invitations, and the enforced limit are verified in issues #X/#Y"), so the human does not test — or fail — behavior that is intentionally still stubbed.

If an earlier slice's Human QA Plan deferred a test to this issue, include that test. The earlier slices are the PRD's other sub-issues.

**If there is no UI or no server to use**, give commands the human can copy, with the output to expect. Run each one yourself first. If a command would be long, write a small script outside the repo and put its contents in the plan.

The plan should include:

1. **Setup steps** — How to prepare the environment for testing
2. **Core functionality tests** — Step-by-step instructions to verify each acceptance criterion
3. **Edge case tests** — Specific scenarios to test boundary conditions
4. **Integration tests** — How this change affects related features
5. **Regression tests** — Verify nothing broke
6. **User experience tests** — Real-world usage scenarios
7. **Performance tests** — If applicable, how to verify performance
8. **Security tests** — If applicable, security validation steps
9. **Clean up** — If testing leaves anything behind, how to remove it

Each test should be:
- **Concrete** — Exact steps to follow, exact inputs to use
- **Observable** — Clear expected outcomes
- **Ordered** — Logical progression from setup to advanced scenarios

**Format for the Human QA Plan section:**

```markdown
## Human QA Plan

### Setup
1. [Exact setup steps]
2. [Environment configuration]

### Core Functionality
**Test 1: [Test name]**
1. [Step-by-step instructions]
2. [Include exact inputs, clicks, commands]
3. **Expected result:** [What should happen]

**Test 2: [Test name]**
1. [Step-by-step instructions]
...

### Edge Cases
**Test 3: [Edge case name]**
1. [Steps to trigger edge case]
2. **Expected result:** [How it should handle this case]

### Integration
**Test 4: [Related feature name]**
1. [Steps to verify integration]
...

### Regression
- [ ] [Feature X still works as expected]
- [ ] [Feature Y is unaffected]

### User Experience
**Scenario: [Real-world use case]**
1. [End-to-end user workflow]
2. **Expected result:** [Smooth user experience]

### Performance (optional)
**Test 5: [What is measured]**
1. [Steps]
2. **Expected result:** [A number or limit to compare with]

### Security (optional)
**Test 6: [What must not be possible]**
1. [Steps]
2. **Expected result:** [How it is refused]

### Clean up (optional)
1. [What to remove or undo after testing]
```

Leave out an optional heading that has nothing under it.

#### 10. Add findings section to GitHub issue (if applicable)

If any issues found during Agent QA weren't fixed, whatever their severity, record all of them in an "Agent Code Review Findings" section. Leave out severities with no findings:

```markdown
## Agent Code Review Findings

### Critical Severity
- **File: `path/to/file.ts`**
  - Issue: [Description]
  - Suggested fix: [Fix recommendation]

### High Severity
- **File: `path/to/file.ts`**
  - Issue: [Description]
  - Suggested fix: [Fix recommendation]

### Medium Severity
- **File: `path/to/file.ts`**
  - Issue: [Description]
  - Suggested fix: [Fix recommendation]

### Low Severity
- **File: `path/to/file.ts`**
  - Issue: [Description]
  - Suggested fix: [Fix recommendation]
```

#### 11. Update GitHub issue with Human QA Plan

Add the sections to the issue's body with `gh issue edit`: the Human QA Plan first, then the findings (step 10).

Start from the current body and keep everything else in it. If a section already exists, replace it; don't add a second one. If every finding is now fixed, remove the old findings section.

### Phase 4: Post-QA Actions

#### 12. Ask what to do after Human QA Plan creation

Present final options:

```
Human QA Plan has been added to the issue. What would you like to do?

1. Do the Human QA now (you test it with the plan, then tell me the result)
2. Create follow-up issues (for unfixed findings or new items)
3. Close the issue as complete (if Human QA is done or not needed)
```

Recommend option 1. Wait for the user's choice. Option 2 goes to step 14, and option 3 to step 13.

**If the user does the Human QA now:** show the link to the issue and wait. The issue stays in `status:in-review`; change nothing. When the user comes back, in this session or by running `/qa` again:

- **Everything passed:** go to step 13.
- **Something failed:** ask whether to fix it now (step 6, then update the plan if the behavior changed) or create a follow-up issue (step 14). Recommend fixing it now if it breaks an acceptance criterion. After a fix, ask the user to repeat the tests it affects.

#### 13. Close issue workflow (if selected)

If user selects "Close the issue as complete":

1. **Look for uncommitted code.** Run `git status`, and list the uncommitted files that belong to this issue in the confirmation below. Never commit them. The user can still close the issue.

2. **Confirm with user**, using the issue's real status label:
   ```
   Confirm close? This will:
   - Remove the `<current status label>` label and add `status:complete`
   - Tick the acceptance criteria I verified: <n> of <total>
   - Move the issue to "Done" column
   - Close the issue

   Not committed yet:
   - <file>

   Proceed? (yes/no)
   ```
   Leave out "Not committed yet" if there is nothing to list. If a criterion isn't verified, name it.

3. **If confirmed:**
   - Tick the verified acceptance criteria in the issue's body (`- [x]`). Leave the others unticked.
   - Change the issue's status to `status:complete`, which also moves it to the Done column with `COMPLETE_OPTION_ID` (BOARD.md, "Change an issue's status")
   - Close it: `gh issue close <issue-number>`

4. **Report completion:**
   ```
   ✓ Issue #<number> closed successfully
   ✓ Moved to Done
   ✓ Updated labels to status:complete
   ```

5. **Check the parent.** Read it with `gh issue view <issue-number> --json parent`. If there is one, get its labels and sub-issues with a second command, because the first doesn't include them:
   ```bash
   gh issue view <parent-number> --json number,title,state,labels,subIssues,subIssuesSummary
   ```
   - **`category:audit`:** never close it. It stays open for the whole audit. Say how many of its sub-issues are closed.
   - **`category:prd`, with open sub-issues:** say how many are closed, and suggest the next `status:ready-for-agent` one whose blockers are all closed: `/implement #<n>`. If there isn't one, name the `status:ready-for-human` slice the user needs to deal with.
   - **`category:prd`, open, and every sub-issue is closed:** this was the last slice.
     1. Check the PRD's user stories end to end, against the real code rather than the slices' descriptions. Look for leftover stubs and in-memory stores, and run the full test suite.
     2. Tell the user the result: which stories work, and which don't or couldn't be checked.
     3. If they all work, ask whether to mark the PRD complete too. If some don't, recommend follow-up issues first (step 14), as sub-issues of the PRD.
     4. A "yes" is enough; don't ask for a second confirmation. Change the PRD's status to `status:complete` (BOARD.md) and close it. If the user still has work to add, leave it open.
   - **No parent, but the body's `## Parent` section names an issue:** an older slice that was never linked. Don't close that parent, because GitHub can't tell whether its other slices are done. Tell the user, and suggest running `/prd-to-issues #<parent>`, which offers to link older slices.
   - **Anything else:** leave it alone.

#### 14. Create follow-up issues (if selected)

If user selects "Create follow-up issues":

1. Ask what type of follow-up issues to create:
   - **From Agent QA findings** — Create issues from the unfixed findings
   - **From Human QA results** — Create issues from manual testing discoveries
   - **Both** — Create issues from both sources

2. For each issue to create:
   - Propose a title and details from what you already know, and ask the user to confirm or correct them
   - Create the GitHub issue
   - Apply labels: `category:bug` for QA findings, `category:enhancement` for new items; plus `status:needs-triage`
   - Link to the original issue (e.g., "Follow-up from #123")
   - Move it to Backlog with `BACKLOG_OPTION_ID` (BOARD.md, "Move an issue to a column")
   - If it must be fixed before the parent PRD can count as finished, ask the user whether to make it a sub-issue of that PRD (`--parent <PRD>`). Otherwise leave it without a parent

3. After creating follow-up issues, return to step 12 (ask what to do next). If the issue is already closed, finish here.

## QA Principles

- **Be thorough but pragmatic** — Flag real issues, not nitpicks
- **Focus on behavior** — Does it work correctly for users?
- **Consider context** — What's the risk if this breaks? What's the usage pattern?
- **Provide actionable feedback** — Vague concerns aren't helpful
- **Respect project conventions** — Check `CONTEXT.md` and ADRs for project-specific standards
