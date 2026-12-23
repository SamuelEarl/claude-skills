---
name: prd-to-issues
description: Break a PRD into independently-grabbable issues on the project issue tracker using UI-first layer issues, created as sub-issues of the PRD. Requires a GitHub PRD issue number or link as input. Safe to run more than once. Use when user wants to convert a PRD into issues, create implementation tickets, or break down work into issues.
argument-hint: <PRD issue number or link>
disable-model-invocation: true
---

# PRD To Issues

Break a PRD into independently-grabbable issues using UI-first layer issues: build the UI first against stubs returning dummy data, then the API, then the DB.

Each issue is a sub-issue of the PRD. Board commands are in [BOARD.md](BOARD.md). Never change project code and never commit.

## Input

The argument is the PRD's GitHub issue number (e.g. `#12`) or its link. If there is none, ask for it.

## Process

### 1. Check the setup and gather context

**Setup:**

- `records/agents/ISSUE_TRACKER.md` and `records/agents/KANBAN_BOARD.md` must exist. If not, stop and tell the user to run `/setup-ai-skills`.
- Get the repo and the board configuration (BOARD.md).
- These labels must exist (BOARD.md, "Check labels"): `category:feature`, `status:ready-for-agent`, `status:ready-for-human`, `status:in-progress`.

**The PRD:**

- Fetch it, with its full body and comments, and every document it links to: `gh issue view <n> --json number,title,body,comments,labels,state,subIssues,subIssuesSummary`
- It must be open and labelled `category:prd`. If it isn't, stop and tell the user what it is. A backlog idea needs planning first: copy it into `records/ideas/<idea-name>/IDEAS_DRAFT.md` and run `/ideas-interview` on that file.
- If it links to an `IDEAS.md`, read the local copy for the UI flows, stub seams and decisions behind the PRD. If the two disagree, the PRD wins; list the differences in step 4. Older PRDs have no `IDEAS.md`; carry on with the PRD alone.

**Issues that already exist:**

- List the PRD's sub-issues, and read the body of each one. They already exist, open or closed: don't propose or create them again.
- Look for older issues that aren't linked as sub-issues: `gh issue list --label "category:feature" --state all --limit 500 --json number,title,state,body`, and keep the ones whose `## Parent` section names this PRD. If there are any, offer to link them in your step 4 message, even if no issue is missing. The command is `gh issue edit <PRD> --add-sub-issue <n>[,<n>...]`.
- Check the column and blockers of each open issue (BOARD.md, "Check an issue's column and blockers"). Note what is wrong, and fix it in step 6.

### 2. Explore the codebase

Explore the code this feature touches, so the issues fit its current state. Read `records/agents/DOMAIN.md`, if it exists, to find `CONTEXT.md` and the ADRs. Issue titles and descriptions should use the project's domain glossary vocabulary, and respect ADRs in the area you're touching.

Look for opportunities to prefactor the code to make the implementation easier. "Make the change easy, then make the easy change."

Also check:

- **Can the project run its UI?** A UI issue must be demoable. If there is no way to run the UI, propose a prefactoring issue that adds one.
- **Is the work of each closed issue in the code?** If it isn't (e.g. it is on another branch), warn the user in step 4.

### 3. Draft UI-first layer issues

Work top-down, one feature at a time. Deliver each feature as an ordered sequence of **layer issues** — UI first, then API, then DB — so something visible and demoable exists before any backend is built.

Issues may be 'HITL' or 'AFK'. HITL issues require human interaction, such as a design review or a choice only the user can make. AFK issues can be implemented and merged without human interaction. Prefer AFK over HITL where possible.

<layer-issue-rules>
- Build each feature in up to three layer passes, in this order:
  1. **UI** — build the screens and interactions first, against a **stub that returns dummy data**. This issue is demoable on its own with no real backend. Name the stub seam explicitly (what is faked, and which later issue replaces it).
  2. **API** — replace the stub with the real endpoint/service. *Blocked by* its UI issue.
  3. **DB** — add real persistence behind the API. *Blocked by* its API issue.
- Include only the layers a feature actually touches — not every feature needs all three passes.
- Each layer issue is still narrow and independently verifiable/demoable.
- Each layer issue is sized to fit in a single fresh context window. This is not a hard requirement, but when it is possible to do this, then this is the preferred approach.
- Prefer many small issues over a few large ones.
- Dependencies flow **UI → API → DB**: the UI leads and the backend follows. Never make a UI issue blocked by its own API or DB issue.
- Any prefactoring should be done first
</layer-issue-rules>

**An API issue built before the database exists** keeps its data in an in-memory store. Give the store a name, e.g. "the in-memory member store", and use that name in every issue that touches it. The DB issue that replaces it is blocked by **every** API issue that uses it, so nothing is left on the old store.

One other kind of issue is allowed:

- **Prefactoring:** makes later issues easier, or lets the project run its UI. It replaces no stub and blocks the issues that rely on it.

**Check that the breakdown is complete.** Go through every user story, implementation decision and stub seam in the PRD. Each must be covered by a issue, existing or proposed. If an existing issue already names a later issue that doesn't exist yet, use that title for it.

**List the undecided points** that no existing issue already settles or asks about: anything under "Not decided yet" in the PRD, and anything two developers would build differently in a way users would notice.

### 4. Quiz the user

If some issues already exist, list them first (number, title, state), then propose only what is missing. Also tell the user about:

- Older issues you can link to the PRD
- Closed issues whose work isn't in the code
- Places where the PRD and `IDEAS.md` disagree

If no issue is missing and nothing is undecided, say so, wait for an answer to anything you asked, link any older issues the user agreed to, and go to step 6.

**Settle the undecided points first.** Ask about them one at a time, with a recommended answer. Every point gets an answer: if the user can't decide, use your recommendation and say that `/update-prd` can change it later. Put each answer in the issues it affects, and in the PRD (step 6).

Present the proposed breakdown as a numbered list. Say that these are list numbers, not issue numbers. For each issue, show:

- **Title**: short descriptive name
- **Layer**: UI / API / DB / Prefactoring
- **Type**: HITL / AFK
- **Stub seam**: for a UI issue, what is faked with dummy data and which issue replaces it. For an API or DB issue, the stub or in-memory store it replaces. Otherwise "Replaces no stub"
- **Blocked by**: which other issues (if any) must complete first
- **User stories covered**: which user stories this addresses (if the source material has them)

Ask the user the questions that apply to this breakdown:

- Does the granularity feel right? (too coarse / too fine)
- Are the layer passes right, and does each UI issue stub the right seam?
- Are the dependency relationships correct? (UI → API → DB)
- Are the blocking issues correct: does each issue only depend on issues that genuinely gate it?
- Should any issues be merged or split further?
- Are the correct issues marked as HITL and AFK?

Iterate until the user approves the breakdown.

A PRD can hold at most 100 sub-issues. If the existing ones plus the new ones would go over, stop and tell the user before creating anything. Suggest merging issues, or moving part of the PRD to a new idea.

### 5. Publish the issues

If the user agreed to link older issues, link them first.

Write issue bodies to a temporary folder outside the repo, using [ISSUE_TEMPLATE.md](ISSUE_TEMPLATE.md). Publish in dependency order, blockers first, so you can use real issue numbers. In a body, name an earlier issue by its number and a later issue, which has no number yet, by its title. For each approved issue:

1. Create it as a sub-issue of the PRD, with its labels and blockers (BOARD.md, "Create an issue as a sub-issue"):
   - AFK issue: `category:feature,status:ready-for-agent`
   - HITL issue: `category:feature,status:ready-for-human`
2. Move it to the Ready column with `AGENT_OPTION_ID` or `HUMAN_OPTION_ID` (BOARD.md, "Move an issue to a column").

If a command fails, stop, and report which issues were created and which weren't. Running this skill again creates only the missing ones.


### 6. Update the parent PRD issue

Once every approved issue exists:

1. Change the PRD's status to `status:in-progress`, which also moves it to the In progress column with `IN_PROGRESS_OPTION_ID` (BOARD.md, "Change an issue's status"). Skip this if it is already there.
2. If issues existed before this run, fix what you noted in step 1: move only the ones whose column doesn't match their status label, and add any blockers that are in the body but not recorded.
3. If you settled undecided points in step 4, record them in the PRD, so it stays the current version. Fetch its body, replace each "Not decided yet" entry (or add one line under "Further Notes" for a point that wasn't listed) with the answer, and save it with `gh issue edit <PRD> --body-file <file>`. Change nothing else in the body.

Don't close the PRD and don't list the issues in its body. `/qa` offers to close it when its last issue is closed.

### 7. Finish

- Report the issues created, in the order to build them.
- List every issue that can start now, including ones that existed before: open, not started, and with every blocker closed.
- Mention the board's progress fields (BOARD.md, "Show progress on the board").
- If no AFK issue can start yet, say which HITL issue the user needs to deal with first.
- Otherwise give the next command, for the first AFK issue that can start now. Each issue gets its own fresh session:

```
/implement #<issue number>
```
