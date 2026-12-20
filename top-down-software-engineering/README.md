# Top-Down Software Engineering Skills

The most current instructions for these skills are in my Google Doc titled "AI-Assisted Software Engineering". 

---

These skills are borrowed from other people and tweaked to fit my workflows. I have renamed many of them to distinguish them from the original versions to make it easier for me to compare my skills to any updates from the originals, which will make it easier for me to make periodic updates when necessary.

## Contents

- [What this workflow does](#what-this-workflow-does)
- [One-time setup](#one-time-setup)
- [The workflow, step by step](#the-workflow-step-by-step)
  - [Step 1: `/ideas-interview`](#step-1-ideas-interview)
  - [Step 2: `/ideas-to-prd`](#step-2-ideas-to-prd)
  - [Step 3: `/prd-to-issues`](#step-3-prd-to-issues)
  - [Step 4: `/implement`](#step-4-implement)
  - [Step 5: `/qa`](#step-5-qa)
- [Starting from an issue that already exists](#starting-from-an-issue-that-already-exists)
- [Stopping, resuming and re-running](#stopping-resuming-and-re-running)
- [Common problems](#common-problems)
- [Reference](#reference)

## What this workflow does

It takes one feature from a rough idea to finished, tested code. You make the decisions. The agent asks the questions, writes the documents, creates the GitHub issues and builds the code.

| Step | Command | What you do | What you get |
|---|---|---|---|
| 1 | `/ideas-interview` | Answer questions about your idea | `IDEAS.md`, with every decision |
| 2 | `/ideas-to-prd` | Review the PRD | A PRD issue on GitHub |
| 3 | `/prd-to-issues` | Approve the list of slices | One issue per slice*, under the PRD |
| 4 | `/implement` | Run it once per issue | Code and tests for that issue |
| 5 | `/qa` | Test the issue's code and close the issue | A closed issue, and a closed PRD after the last one |

- *A slice is one issue. `/prd-to-issues` splits the PRD into small pieces called slices and creates one GitHub issue for each.
- Run steps 1 to 3 once per feature. Then repeat steps 4 and 5 for each issue that step 3 created, except decision slices (explained below).

### Words used here

- **PRD** (product requirements document): describes one feature, why it is needed and what was decided about it.
- **Slice:** a small piece of the feature with its own issue, ideally small enough to build in one session.
- **Layer:** the part of the app a slice builds. The order is **UI → API → DB** (screens, then the server, then the database).
- **Stub:** a stand-in that returns made-up data, so a screen works before its server exists.
- **AFK slice:** the agent can build it without you ("away from keyboard").
- **HITL slice:** it needs you, for example for a design review ("human in the loop").
- **Decision slice:** a HITL slice with no code, only a question for you to answer.

### Why top-down

The UI comes first, running on a stub. You can click through the feature and change your mind while that is still cheap. The API then replaces the stub, and the database comes last.

## One-time setup

Do 1 to 3 once on your computer, and 4 to 6 once for each project.

### 1. Install the skills

Copy or link these folders into `~/.claude/skills/`, so that each one is at `~/.claude/skills/<skill-name>/SKILL.md`:

- **The workflow:** `ideas-interview`, `ideas-to-prd`, `prd-to-issues`, `implement`, `qa`
- **Setup:** `setup-ai-skills`
- **Used by `/implement`:** `tdd`, `code-review`
- **Helpers:** `plain-english`, `compact-summarization-instructions`, `write-a-skill`

Always copy the whole folder. The other files in it are needed too.

If you used an older version, remove the installed `requirements-clarification`, `requirements-to-prd` and `summarize` skills. `/ideas-interview` and `/ideas-to-prd` replace them.

### 2. Set up `plain-english`

_This skill is a copy of @poteto's `unslop` skill: https://github.com/cursor/plugins/blob/main/pstack/skills/unslop/SKILL.md_

Setup your AI agent so that every response is written in plain English. To make every Claude Code response follow a writing style persistently, add the rules to your global `~/.claude/CLAUDE.md` file. That file is loaded in every session across all projects, so adding the writing guidelines from that skill directly into `~/.claude/CLAUDE.md` will cause Claude Code to follow them automatically.

Create the following files:

* `~/.claude/CLAUDE.md`
* `~/.claude/skills/plain-english/SKILL.md`

Add this inside the `~/.claude/CLAUDE.md`:

```md
@skills/plain-english/SKILL.md
```

Check if you configured this skill correctly by opening a new Claude Code session and running this prompt: "Describe your writing instructions." The response should mention the `plain-english` skill rules. To test it, you can run this prompt in the same Claude Code session: "Show me a before and after example."

You can also invoke the `/plain-english` and ask Claude to rewrite difficult-to-understand or jargon-filled files or documentation so they are easier to understand.

### 3. Set up the GitHub CLI

The skills use the [GitHub CLI](https://cli.github.com) (`gh`) and were written for version 2.102.1. Older versions may not support sub-issues and blockers.

```bash
gh --version
gh auth login
gh auth refresh -s project
```

The last command gives `gh` permission to use project boards.

### 4. Run `/setup-ai-skills` in your project

Your project needs a GitHub remote. Open Claude Code in the project and run:

```
/setup-ai-skills
```

It asks about your issue tracker, labels, documents and project board. Choose **GitHub** as the issue tracker, because steps 2 to 5 of this workflow need it. The skill then creates:

- `docs/agents/KANBAN_BOARD.md`: your labels and columns
- `docs/agents/ISSUE_TRACKER.md`: the board settings the skills read
- `docs/agents/DOMAIN.md`: where your glossary and decision records are
- The labels and the project board on GitHub

You can change the labels' colors and descriptions when it asks you to review them. Keep the names, because the skills look for them.

### 5. Check the result

- The repo's **Labels** page on GitHub has the `category:*` and `status:*` labels.
- The project board has the columns Backlog, Ready, In progress, In review and Done.
- Every row of the "Label to column mapping" table in `docs/agents/ISSUE_TRACKER.md` has an option ID.

Commit and push `docs/agents/` and the change to `CLAUDE.md` or `AGENTS.md`.

### 6. Optional: show progress on the board

In the board's table view, click **+** in the rightmost column header. Under "Hidden fields", click **Parent issue**, then do the same for **Sub-issue progress**. You can now see how many slices of each PRD are done.

## The workflow, step by step

Start a fresh session for each step, and for each slice. Everything the next step needs is recorded in the files and issues, so nothing is lost, and the agent works better with an uncluttered context. Run `/implement` and `/qa` for the same slice in separate sessions too.

None of the workflow skills commit your code. Each step below says when to do it yourself.

### Step 1: Flesh out your ideas

You have an idea for an app, feature or refactor and now you need to flesh it out in detail with your AI assistant. The result will be an `IDEAS.md` file that will be used to create a Product Requirements Document (PRD).

### Create a new branch
If things go completely wrong, this will enable you to destroy this branch and start again.

### Run Claude Code in a Docker Sandbox
See the instructions under the heading “Run Claude Code in a Docker Sandbox”.

### Clear the context window
Clear the context window with the `/clear` command before starting this stage.

### Select the higher (thinking) model
Select Opus - the second to last version: 

`/model claude-opus-5-5`

Refer to the section “How to use the models that are one version behind the latest” in this doc.

### Invoke the `/ideas-interview` skill
The `/ideas-interview` skill forces you to think through the details of your ideas.

Run one of following commands:

```
/ideas-interview Owners should be able to invite people to their team
/ideas-interview path/to/IDEAS_DRAFT.md
/ideas-interview docs/ideas/team-members/IDEAS.md
/ideas-interview #57
```

You can pass it an idea written as a statement, the path to an `IDEAS_DRAFT.md` file, the path to an `IDEAS.md` file to continue working through "Later ideas", or a GitHub issue number. If you do not pass any of these, it will ask you for one.

**What happens:**

1. If your idea holds several features, then you will pick one. The others will be saved in the "Later ideas" table in the `IDEAS.md` file.
2. It reads your code and documents, so it doesn't ask what it can find out.
3. It creates `docs/ideas/<idea-name>/IDEAS.md`.
4. It asks one question at a time, each with a recommended answer. If you gave it a draft, it checks **every** statement with you.
5. It saves each answer to the `IDEAS.md` file before asking the next question.

It may also add terms to your glossary (`CONTEXT.md`), and offer to record a big decision as an ADR (architecture decision record) in `docs/adr/`.

**Check the result:** the file says `Status: Ready`, "Open questions" says `None`, and nothing is marked `(unconfirmed)`.

### Commit your code
This interview stage can take a long time to work through. When you feel good about the documentation that has been created, then commit your code. You will create a new branch in the implementation stage before you start generating any code.


## Step 2: Create a Product Requirements Document (PRD)

You will create a markdown file (the PRD) to describe the expected outcomes, including user stories and implementation notes.

### Clear the context window

### Select the higher (thinking) model

### Invoke the `/ideas-to-prd` skill

When your `IDEAS.md` is `Ready`, invoke the following command:

```
/ideas-to-prd path/to/IDEAS.md
```

1. This skill looks for points that are still undecided. If it finds any, it lists them and recommends going back to `/ideas-interview`. Or you can move forward, and the PRD will list them as "Not decided yet".
2. It writes the PRD to a file next to `IDEAS.md`, for example `PRD_NAME_OF_IDEA.md`. Nothing will be posted to GitHub yet.
3. You review the PRD file. Edit it directly or ask for changes. To skip a "Later ideas" issue, delete its section at the end of the file.
4. When you say yes, it publishes exactly what the file says:
   - The PRD, in the **Ready** column of the kanban board
   - One issue for each later idea, in the **Backlog** column

### Review the PRD

The file says `Published: #<number>`, and the PRD is on the kanban board.

### Commit your code

From now on the GitHub issue is the current version of the PRD, and the file is a record.


## Step 3: Create issues on your kanban board

This skill will break the PRD down into independently-workable GitHub issues. Each issue should be a UI-first layered slice: small enough to implement without getting blocked, but complete enough to be demo-able on its own. When necessary, each slice will include a UI layer, an API layer, and a DB layer in the slice. The UI will be built first against stubs returning dummy data, then build the API, then the DB.

The UI-first approach is a top-down approach to development and works well for visual learners where you can test each layer in the slice (UI → API → DB) from the user’s perspective before implementing and testing the next layer in the slice.

The /prd-to-issues skill will guide you through this process. It helps you identify the right granularity for your slices, spot dependency relationships, and distinguish between human-in-the-loop (HITL) and away-from-keyboard (AFK) work.

### Clear the context window
Clear the context window with the /clear command before starting this stage.

### Select the higher (thinking) model

### Invoke the `/prd-to-issues` skill

Invoke the `/prd-to-issues` skill and pass it the link to the PRD in GitHub or the issue number, like this:

```
/prd-to-issues https://<github-prd-issue-link>
/prd-to-issues #42
```

**How to find the issue link:**
1. Open the PRD issue in GitHub
2. Click the "Issue body actions" button at the top of the issue (i.e. the three dots at the top of the issue)
3. Select "Copy link"
4. Paste that link after `/prd-to-issues` in Claude Code


1. It reads the PRD and your code, and asks about anything still undecided. If you can't answer yet, it suggests a decision slice.
2. It shows a numbered list of slices. Each has a layer, whether it is AFK or HITL, what it stubs and what blocks it.
3. You ask for changes until the list is right. Check that no slice is too big, and that each one waits only for slices it really needs.
4. It creates the issues as sub-issues of the PRD in the **Ready** column, and moves the PRD to **In progress**.

**Check the result:** the PRD issue lists the slices under "Sub-issues". Blocked slices have a "Blocked" icon on the board.

**Then:** build the slice it suggests.

**If there is a decision slice:** there is nothing to build, so it skips `/implement` and `/qa`. If you run `/implement` on it by mistake, it shows you the question and stops. Answer it yourself:

1. Record the answer where the issue says: a comment on the issue, or an ADR.
2. If the answer changes the slices waiting for it, update their descriptions and acceptance criteria, because `/implement` builds from those. If it contradicts the PRD, update the PRD too.
3. Change the issue's label to `status:complete`, move it to **Done** if your board doesn't do that for you, and close it. The slices waiting for it can then start, if nothing else blocks them.

If a decision slice is the last one to close, nothing offers to close the PRD, because `/qa` normally does that. Check that the whole feature works, then change the PRD's label to `status:complete`, move it to **Done** and close it yourself.

### Step 4: `/implement`

**When:** a slice is in the **Ready** column and nothing blocks it.

**Run:**

```
/implement #44
```

**What happens:**

1. It checks that the issue is open and that its blockers are closed.
2. It moves the issue to **In progress**.
3. It builds only that slice, writing tests as it goes (`/tdd`).
4. It reviews its own work (`/code-review`).
5. It adds an "Agent QA" section to the issue, listing the changed files, and moves it to **In review**.

**Check the result:** the issue is in the **In review** column and has the "Agent QA" section.

**Then:** run `/qa` on the same issue. You can commit now, or after QA.

> **Example.** #44 is built. The members screen shows three made-up members, and the Invite button works with made-up data.

### Step 5: `/qa`

**When:** a slice is in the **In review** column.

**Run:**

```
/qa #44
```

**What happens:**

1. **The agent checks the work.** It compares the code with each acceptance criterion, runs the tests and reviews the changes.
2. **You choose what to fix.** It lists the problems it found, by severity. It fixes the ones you pick, then checks again.
3. **It writes a Human QA Plan** in the issue: exact steps for you to test, with the result to expect.
4. **You test the feature** and say how it went. If something fails, it can fix it now or create a follow-up issue.
5. **You close the issue.** Before you confirm, it lists any code you haven't committed. Commit that first. It then ticks the acceptance criteria it verified and moves the issue to **Done**.

**Check the result:** the issue is closed, and it is in the **Done** column.

**Then:** go back to step 4 with the next slice, which `/qa` suggests. After the last slice, `/qa` checks that the whole feature works and offers to close the PRD.

> **Example.** You close #44, then build and check #45 and #46 in the same way. After #46, `/qa` checks every user story in PRD #42 and asks whether to close it. You say yes, and the feature is done. "Billing" (#43) waits in the Backlog.

## Starting from an issue that already exists

**A later idea in the Backlog**, or any other issue that needs planning:

```
/ideas-interview #43
```

The issue's text and comments become the draft. `/ideas-to-prd` then turns **that same issue** into the PRD, with the same number. Its old text stays in the issue's edit history.

**An audit's "Needs PRD" issue** works the same way. The interview also reads the audit findings it links to, and the PRD stays a sub-issue of the audit. These issues come from the [audit workflow](../audit-workflow/README.md).

**An audit's work issue** (it has a "What to change" section) needs no PRD. Start at step 4 with `/implement`. These issues aren't split into layers, so nothing is stubbed.

## Stopping, resuming and re-running

You can stop at any time. To carry on, run the same command again.

| Skill | What happens when you run it again |
|---|---|
| `/ideas-interview <IDEAS.md>` | It looks for gaps, then continues with the first open question. If the file is `Ready`, it asks before reopening it |
| `/ideas-to-prd <IDEAS.md>` | It keeps your edits to the PRD file, finds what was already published and creates only what is missing |
| `/prd-to-issues #<PRD>` | It lists the existing slices and creates only the missing ones |
| `/implement #<slice>` | It starts from the issue and the code as they are now. Tell it what is already done |
| `/qa #<slice>` | If the issue already has a Human QA Plan, it asks whether you have tested it |

**To change a feature after its PRD is published:**

- **No slices yet:** reopen the idea with `/ideas-interview`, then run `/ideas-to-prd` again. It offers to update the PRD.
- **Slices exist:** the PRD is already being built, so start a new idea for the change.

**If a session gets long**, run `/compact-summarization-instructions`. It writes instructions to use with `/compact`, so the important points are kept.

## Common problems

| Problem | What to do |
|---|---|
| "Run `/setup-ai-skills`" | The files in `docs/agents/` are missing or incomplete. Run it in this project |
| A label is missing | Run the `gh label create` command the skill prints, then run the skill again |
| `gh` can't see the project board | Run `gh auth refresh -s project` |
| `gh` doesn't know `--parent` or `--blocked-by` | Upgrade `gh` |
| Links in an issue give a 404 | Commit and push `docs/ideas/`, `docs/adr/` and `CONTEXT.md`. The links point to your default branch, so they work once the files are there |
| `/ideas-to-prd` refuses your file | It is still a `Draft`. Finish it with `/ideas-interview <path>` |
| `/implement` says the issue is blocked | Finish the slices it names first, or tell it to carry on anyway |
| `/qa` says the issue wasn't prepared | Run `/implement` on it first |
| A step stopped halfway | Run the same command again |
| An older PRD's slices aren't under "Sub-issues" | Run `/prd-to-issues #<PRD>`. It offers to link them |

## Reference

### Files created in your project

```
CONTEXT.md                      glossary of your project's terms
docs/
├── adr/                        big decisions, one file each
├── agents/                     settings from /setup-ai-skills
└── ideas/
    └── team-members/
        ├── IDEAS.md            every decision from the interview
        └── PRD_TEAM_MEMBERS.md the PRD as it was published
```

### Labels and columns

[`setup-ai-skills/KANBAN_BOARD.md`](setup-ai-skills/KANBAN_BOARD.md) is the single source of truth for the category labels, status labels and board columns, so this README does not repeat them. An issue's column follows its `status:*` label, and the skills change both together.

### Supporting skills

| Skill | What it is for |
|---|---|
| [`/tdd`](tdd/SKILL.md) | Builds code by writing a failing test first. `/implement` uses it |
| [`/code-review`](code-review/SKILL.md) | Reviews changes against your standards and the issue. `/implement` uses it |
| [`/plain-english`](plain-english/SKILL.md) | Keeps the agent's writing easy to read |
| [`/compact-summarization-instructions`](compact-summarization-instructions/SKILL.md) | Writes instructions for `/compact` |
| [`/write-a-skill`](write-a-skill/SKILL.md) | Helps you create a new skill |

### The `triage` skill

This skill isn't part of the workflow, and it is now in [`unused-software-engineering-skills/triage/`](../unused-software-engineering-skills/triage/). Install it from there if you want it.

Most skill-based setups are great for solo developers, but they are not so great when working with a team. When working with others (e.g. at work or on open source projects), you will often need to triage other people's ideas to figure out if they are good or not, to determine if they are worth building, to determine if it is a bug report that needs to be reproduced, etc.

You can run this skill, for example, on open source repos, when working through GitHub issues, or run it against a backlog to flesh-out that backlog and categorize the issues (e.g. turn them into actionable tasks that can be picked up by an AI agent, reject the tasks).

Watch Matt Pocock do a demo with this skill: [Burn through the backlog from hell with /triage](https://www.youtube.com/watch?v=MzWIIlx0Gpc)

### If you edit these skills

Each skill's folder holds its own copy of the files it needs, so that it can be installed alone. If you change one of these files, copy it over every other copy:

| File | Copies in this folder | Copies in `audit-workflow/` |
|---|---|---|
| `BOARD.md` | `ideas-to-prd/`, `prd-to-issues/`, `implement/`, `qa/` | `findings-to-issues/` |
| `CONTEXT_FORMAT.md` | `ideas-interview/` | `audit-interview/`, `review-findings/` |
| `ADR_FORMAT.md` | `ideas-interview/` | `review-findings/` |

After a change, update your installed copy of the skill too, unless it is linked to this repo.
