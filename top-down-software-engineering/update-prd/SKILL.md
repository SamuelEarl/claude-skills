---
name: update-prd
description: Change a decision in a published PRD and update its work issues to match. Edits the PRD issue, edits issues that haven't started, and creates new sub-issues for work that is already built. Requires a GitHub PRD issue number or link. Use when the user changes their mind about a PRD, or new information changes a decision after the PRD was published.
argument-hint: "<PRD issue number or link> [what you want to change]"
disable-model-invocation: true
---

# Update PRD

Change a decision in a published PRD, and bring its work issues in line with it. Changing decisions as you learn more is normal; this skill makes the change in one place and shows its effect on every issue before anything is changed.

Board commands are in [BOARD.md](BOARD.md). New issues use [ISSUE_TEMPLATE.md](ISSUE_TEMPLATE.md). Never change project code, `IDEAS.md` or the `PRD_*.md` file, and never commit. `IDEAS.md` and the PRD file are records of the original interview and the first published PRD. From now on, the PRD issue is the current version.

**Ask one question at a time**, and wait for the answer. Give your recommended answer and the reason with each question.

## 1. Check the setup and gather context

**Input:** the PRD's issue number or link, and optionally the change. If there is no issue, ask for it. Don't guess it from the conversation.

**Setup:**

- `records/agents/ISSUE_TRACKER.md` and `records/agents/KANBAN_BOARD.md` must exist. If not, stop and tell the user to run `/setup-ai-skills`.
- Get the repo and the board configuration (BOARD.md).
- These labels must exist (BOARD.md, "Check labels"): `category:feature`, `status:ready-for-agent`, `status:ready-for-human`, `status:in-progress`.

**The PRD:**

- Fetch it: `gh issue view <n> --json number,title,body,comments,labels,state,subIssues,subIssuesSummary`
- It must be open and labelled `category:prd`. If it isn't, stop and tell the user what it is:
  - **Closed:** the feature is finished. A change to it is a new idea: suggest writing it in a new `records/ideas/<idea-name>/IDEAS_DRAFT.md` and running `/ideas-interview` on that file.
  - **Not a PRD:** a work issue is changed through its PRD. If its `## Parent` section names one, suggest `/update-prd #<that PRD>`.
- Read its comments: earlier `/update-prd` runs leave a "PRD updated" comment, and the latest decisions may be there.
- If it links to an `IDEAS.md`, read the local copy for the background to each decision. The local path is the part of the link after `blob/<branch>/`, for example `records/ideas/<idea-name>/IDEAS.md`. Where the two disagree, the PRD wins.
- Read `records/agents/DOMAIN.md`, if it exists, to find `CONTEXT.md` and the ADRs. Read the ones that touch this feature.

**Its work issues:** for each sub-issue, read its body with `gh issue view <n> --json number,title,body,state,labels`, and check its column and blockers (BOARD.md, "Check an issue's column and blockers"). Sort each one into a group by its status label:

| Group | Status | What a change to it means |
|---|---|---|
| Not started | open, `status:ready-for-agent` or `status:ready-for-human` | Edit the issue |
| In progress | open, `status:in-progress` | Someone is building it now. Warn, don't edit |
| Built | open and `status:in-review`, or closed | The code exists. A new issue changes it |

Explore the code the change touches, so you can tell what is already built.

## 2. Settle the change

1. If the user didn't describe the change, ask what should change. Show the PRD's current decision in that area, so they can see what they are changing.
2. Ask the follow-up questions the change raises, one at a time: other decisions, user stories or stub seams it affects, and cases that are now unclear. Check each claim against the code before you ask.
3. **Every question gets an answer.** If the user can't decide, use your recommendation and say that they can change it later with `/update-prd`.
4. If the change is really a separate feature that works without this PRD, say so, and recommend a new idea instead: a new `IDEAS_DRAFT.md` and `/ideas-interview`. Carry on only if the user wants to.

## 3. Propose the changes

Don't change anything on GitHub yet. Write the proposal to a temporary folder outside the repo, and show it to the user:

1. **The new PRD text.** Change only what the decision affects: its section, the user stories, and the implementation and testing decisions. Show what is removed and what is added.
2. **Not started issues to edit**: for each one, what changes in its "What to build", acceptance criteria, stub seam or blockers.
3. **New issues** for work that is already built, using [ISSUE_TEMPLATE.md](ISSUE_TEMPLATE.md). Each one says what to change in the existing code and is a sub-issue of the PRD.
   - **Top-down order:** one layer per issue, UI first, then API, then DB. Each is blocked by the one before it.
   - **Stub seam:** if a UI change needs backend behavior that isn't built yet, the UI issue uses a stub, and names the new API or DB issue that makes it real. That issue names the stub it replaces. Otherwise write "Replaces no stub".
   - **Blockers:** a new issue is also blocked by every issue it changes that is still open (In review or In progress), so it is built after that issue is finished. Closed issues block nothing.

   Show each one with: title, layer, HITL or AFK, stub seam, blocked by, user stories.
4. **In progress issues the change affects:** a warning for each, saying what the change means for it. Recommend finishing it as it is, then building a new issue for the change. If the user would rather change the issue now, list the edit with the others, and tell them to tell whoever is building it. Say nothing about In progress issues the change doesn't touch.
5. **Issues that no longer make sense** (the change removes what they build): if not started, recommend closing them as "not planned"; if built, a new issue that removes the code.
6. **No work issues yet:** only the new PRD text. The next step will be `/prd-to-issues`.

A PRD can hold at most 100 sub-issues. If the new ones would go over, stop and tell the user before creating anything.

Ask the user to approve the proposal, or to say what to change. Repeat until they approve it.

## 4. Apply the changes

First fetch the PRD and each issue you will edit again. If any changed on GitHub since you read it, show what changed and ask before going on, so you don't overwrite someone else's edit.

Then apply the changes in this order, so the PRD is always right even if a command fails:

1. **The PRD:** `gh issue edit <PRD> --body-file <file>`.
2. **Not started issues:** `gh issue edit <n> --body-file <file>`. If a blocker changes, also run `gh issue edit <n> --add-blocked-by <m>` or `--remove-blocked-by <m>`.
3. **New issues**, blockers first, so you can use real issue numbers (BOARD.md, "Create an issue as a sub-issue"):
   - AFK: `category:feature,status:ready-for-agent`
   - HITL: `category:feature,status:ready-for-human`

   Then move each one to the Ready column with `AGENT_OPTION_ID` or `HUMAN_OPTION_ID` (BOARD.md, "Move an issue to a column").
4. **Issues to close as not planned:** `gh issue close <n> --reason "not planned" --comment "No longer needed after the PRD update on #<PRD>."`
5. **A comment on the PRD** saying what changed and why, because the old text is only in the edit history: `gh issue comment <PRD> --body-file <file>`. Start it with "PRD updated", then list the decisions changed, the reason, and the issues edited, created (with their real numbers) and closed.
6. **The PRD's column:** if it now has open work issues and is not `status:in-progress`, change it to `status:in-progress` (BOARD.md, "Change an issue's status").

If a command fails, stop, and report what was changed and what wasn't. Running this skill again with the same change shows what is still missing.

## 5. Finish

- Report what changed: the PRD, and each issue edited, created or closed.
- List every issue that can start now: open, not started, and with every blocker closed.
- Give the next command, to run in a fresh session: `/implement #<n>` for the AFK issue that can start now and comes first in build order (Prefactoring, then UI, then API, then DB). If the PRD has no work issues yet, give `/prd-to-issues #<PRD>` instead.
- If an In progress issue was affected, remind the user about it.
