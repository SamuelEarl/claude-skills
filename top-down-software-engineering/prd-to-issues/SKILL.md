---
name: prd-to-issues
description: Break a PRD into independently-grabbable issues on the project issue tracker using UI-first layered slices, created as sub-issues of the PRD. Requires a GitHub PRD issue number or link as input. Safe to run more than once. Use when user wants to convert a PRD into issues, create implementation tickets, or break down work into issues.
argument-hint: <PRD issue number or link>
disable-model-invocation: true
---

# PRD To Issues

Break a PRD into independently-grabbable issues using UI-first layered slices: build the UI first against stubs returning dummy data, then the API, then the DB.

The slices are sub-issues of the PRD. Board commands are in [BOARD.md](BOARD.md). Never change project code and never commit.

## Input

The user must provide the PRD's GitHub issue number or link as an argument. If neither is provided, ask the user for it with these instructions:

**How to find the issue link:**
1. Open the PRD issue in GitHub
2. Click the "Issue body actions" button at the top of the issue (i.e. the three dots at the top of the issue)
3. Select "Copy link"
4. Paste that link here

## Process

### 1. Check the setup and gather context

**Setup:**

- `docs/agents/ISSUE_TRACKER.md` and `docs/agents/KANBAN_BOARD.md` must exist. If not, stop and tell the user to run `/setup-ai-skills`.
- Get the repo and the board configuration (BOARD.md).
- These labels must exist (BOARD.md, "Check labels"): `category:feature`, `status:ready-for-agent`, `status:ready-for-human`, `status:in-progress`.

**The PRD:**

- Fetch it, with its full body and comments, and every document it links to: `gh issue view <n> --json number,title,body,comments,labels,state,subIssues,subIssuesSummary`
- It must be open and labelled `category:prd`. If it isn't, stop and tell the user what it is. A backlog idea or an audit's "Needs PRD" issue goes through `/ideas-interview` first.
- If it links to an `IDEAS.md`, read the local copy for the UI flows, stub seams and decisions behind the PRD. If the two disagree, the PRD wins; list the differences in step 4. Older PRDs have no `IDEAS.md`; carry on with the PRD alone.

**Slices that already exist:**

- List the PRD's sub-issues, and read the body of each one. They already exist, open or closed: don't propose or create them again.
- Look for older slices that aren't linked as sub-issues: `gh issue list --label "category:feature" --state all --limit 500 --json number,title,state,body`, and keep the ones whose `## Parent` section names this PRD. If there are any, offer to link them in your step 4 message, even if no slice is missing. The command is `gh issue edit <PRD> --add-sub-issue <n>[,<n>...]`.
- Check the column and blockers of each open slice (BOARD.md, "Check an issue's column and blockers"). Note what is wrong, and fix it in step 6.

### 2. Explore the codebase

Explore the code this feature touches, so the slices fit its current state. Read `docs/agents/DOMAIN.md`, if it exists, to find `CONTEXT.md` and the ADRs. Issue titles and descriptions should use the project's domain glossary vocabulary, and respect ADRs in the area you're touching.

Look for opportunities to prefactor the code to make the implementation easier. "Make the change easy, then make the easy change."

Also check:

- **Can the project run its UI?** A UI slice must be demoable. If there is no way to run the UI, propose a prefactoring slice that adds one.
- **Is the work of each closed slice in the code?** If it isn't (e.g. it is on another branch), warn the user in step 4.

### 3. Draft UI-first layered slices

Work top-down, one feature at a time. Deliver each feature as an ordered sequence of **layer slices** — UI first, then API, then DB — so something visible and demoable exists before any backend is built.

Slices may be 'HITL' or 'AFK'. HITL slices require human interaction, such as an architectural decision or a design review. AFK slices can be implemented and merged without human interaction. Prefer AFK over HITL where possible.

<layered-slice-rules>
- Build each feature in up to three layer passes, in this order:
  1. **UI** — build the screens and interactions first, against a **stub that returns dummy data**. This slice is demoable on its own with no real backend. Name the stub seam explicitly (what is faked, and which later slice replaces it).
  2. **API** — replace the stub with the real endpoint/service. *Blocked by* its UI slice.
  3. **DB** — add real persistence behind the API. *Blocked by* its API slice.
- Include only the layers a feature actually touches — not every feature needs all three passes.
- Each layer slice is still narrow and independently verifiable/demoable.
- Each layer slice is sized to fit in a single fresh context window. This is not a hard requirement, but when it is possible to do this, then this is the preferred approach.
- Prefer many thin slices over few thick ones.
- Dependencies flow **UI → API → DB**: the UI leads and the backend follows. Never make a UI slice blocked by its own API or DB slice.
- Any prefactoring should be done first
</layered-slice-rules>

**An API slice built before the database exists** keeps its data in an in-memory store. Give the store a name, e.g. "the in-memory member store", and use that name in every slice that touches it. The DB slice that replaces it is blocked by **every** API slice that uses it, so nothing is left on the old store.

Two other kinds of slice are allowed:

- **Prefactoring:** makes later slices easier, or lets the project run its UI. It replaces no stub and blocks the slices that rely on it.
- **Decision** (always HITL): settles a question the PRD leaves open. It says what to decide, the options, and where to record the answer: an ADR, or a comment on the slice. It is closed once the answer is recorded. It blocks only the slices that need the answer.

**Check that the breakdown is complete.** Go through every user story, implementation decision and stub seam in the PRD. Each must be covered by a slice, existing or proposed. If an existing slice already names a later slice that doesn't exist yet, use that title for it.

**List the undecided points** that no existing slice already settles or asks about: anything under "Not decided yet" in the PRD, and anything two developers would build differently in a way users would notice.

### 4. Quiz the user

If some slices already exist, list them first (number, title, state), then propose only what is missing. Also tell the user about:

- Older slices you can link to the PRD
- Closed slices whose work isn't in the code
- Places where the PRD and `IDEAS.md` disagree

If no slice is missing and nothing is undecided, say so, wait for an answer to anything you asked, link any older slices the user agreed to, and go to step 6.

**Settle the undecided points first.** Ask about them one at a time, with a recommended answer. Put each answer in the slices it affects. If the user can't settle one now, propose a decision slice for it.

Present the proposed breakdown as a numbered list. Say that these are list numbers, not issue numbers. For each slice, show:

- **Title**: short descriptive name
- **Layer**: UI / API / DB / Prefactoring / Decision
- **Type**: HITL / AFK
- **Stub seam**: for a UI slice, what is faked with dummy data and which slice replaces it. For an API or DB slice, the stub or in-memory store it replaces. Otherwise "Replaces no stub"
- **Blocked by**: which other slices (if any) must complete first
- **User stories covered**: which user stories this addresses (if the source material has them)

Ask the user the questions that apply to this breakdown:

- Does the granularity feel right? (too coarse / too fine)
- Are the layer passes right, and does each UI slice stub the right seam?
- Are the dependency relationships correct? (UI → API → DB)
- Are the blocking issues correct: does each issue only depend on issues that genuinely gate it?
- Should any slices be merged or split further?
- Are the correct slices marked as HITL and AFK?

Iterate until the user approves the breakdown.

A PRD can hold at most 100 sub-issues. If the existing ones plus the new ones would go over, stop and tell the user before creating anything. Suggest merging slices, or moving part of the PRD to a new idea.

### 5. Publish the slices

If the user agreed to link older slices, link them first.

Write issue bodies to a temporary folder outside the repo, using the template below. Publish in dependency order, blockers first, so you can use real issue numbers. In a body, name an earlier slice by its number and a later slice, which has no number yet, by its title. For each approved slice:

1. Create it as a sub-issue of the PRD, with its labels and blockers (BOARD.md, "Create an issue as a sub-issue"):
   - AFK slice: `category:feature,status:ready-for-agent`
   - HITL slice: `category:feature,status:ready-for-human`
2. Move it to the Ready column with `AGENT_OPTION_ID` or `HUMAN_OPTION_ID` (BOARD.md, "Move an issue to a column").

If a command fails, stop, and report which slices were created and which weren't. Running this skill again creates only the missing ones.

<issue-template>
## Parent

#<PRD number>

## Layer

**UI**, **API**, **DB**, **Prefactoring**, or **Decision**. For a UI slice, name the **stub** it stands on (what is faked with dummy data) and which later slice replaces it. For an API or DB slice, name the stub/seam it replaces. If an API slice keeps its data in memory, name the in-memory store and the DB slice that replaces it. For any slice that replaces nothing, write "Replaces no stub".

## What to build

A concise description of this layer slice. Describe the observable behavior for this layer — for a UI slice, what the user sees and can click through against dummy data; for an API/DB slice, what real behavior now backs the layer above it.

For a Decision slice: the question, the options with a recommendation, and where to record the answer (an ADR, or a comment on this issue). End with "Close this issue once the answer is recorded."

## User stories

The numbers of the PRD's user stories this slice covers, e.g. "1, 4, 5", or "None" for a Prefactoring or Decision slice that covers none.

## Acceptance criteria

- [ ] Criterion 1
- [ ] Criterion 2
- [ ] Criterion 3

## Blocked by

- #<issue number>, one line for each blocking issue

Or "None - can start immediately" if no blockers.

</issue-template>

Avoid specific file paths or code snippets — they go stale fast. Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it here and note briefly that it came from a prototype. Trim to the decision-rich parts — not a working demo, just the important bits.

### 6. Update the parent PRD issue

Once every approved slice exists:

1. Change the PRD's status to `status:in-progress`, which also moves it to the In progress column with `IN_PROGRESS_OPTION_ID` (BOARD.md, "Change an issue's status"). Skip this if it is already there.
2. If slices existed before this run, fix what you noted in step 1: move only the ones whose column doesn't match their status label, and add any blockers that are in the body but not recorded.

Don't close the PRD and don't list the slices in its body. `/qa` offers to close it when its last slice is closed.

### 7. Finish

- Report the slices created, in the order to build them.
- List every slice that can start now, including ones that existed before: open, not started, and with every blocker closed.
- Mention the board's progress fields (BOARD.md, "Show progress on the board").
- If no AFK slice can start yet, say which decision or HITL slice the user needs to deal with first. A decision slice is answered by the user; don't run `/implement` on it.
- Otherwise give the next command, for the first AFK slice that can start now. Each slice gets its own fresh session:

```
/implement #<slice number>
```
