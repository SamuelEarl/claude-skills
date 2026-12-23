# Top-Down Software Engineering Skills

The most current instructions for these skills are in my Google Doc titled "AI-Assisted Software Engineering". 

---

These skills are borrowed from other people and tweaked to fit my workflows. I have renamed many of them to distinguish them from the original versions to make it easier for me to compare my skills to any updates from the originals, which will make it easier for me to make periodic updates when necessary.

## Contents

- [What this workflow does](#what-this-workflow-does)
- [One-time setup](#one-time-setup)
- [The workflow, step by step](#the-workflow-step-by-step)
  - [Stage 1: Flesh out your ideas](#stage-1-flesh-out-your-ideas)
  - [Stage 2: Create a PRD](#stage-2-create-a-product-requirements-document-prd)
  - [Stage 3: Create issues on your kanban board](#stage-3-create-issues-on-your-kanban-board)
  - [Stage 4: Implement code](#stage-4-implement-code)
  - [Stage 5: Run your code through quality assurance](#stage-5-run-your-code-through-quality-assurance)
  - [Stage 6: Remove old files](#stage-6-remove-old-files)
- [An example starting from an audit](#an-example-starting-from-an-audit)
- [Stopping, resuming and re-running](#stopping-resuming-and-re-running)
- [Common problems](#common-problems)
- [Reference](#reference)

## What this workflow does

It takes one feature from a rough idea to finished, tested code. You make the decisions. The agent asks the questions, writes the documents, creates the GitHub issues and builds the code.

| Stage | Command | What you do | What you get |
|---|---|---|---|
| 1 | `/ideas-interview` | Answer questions about your idea | `IDEAS.md`, with every decision |
| 2 | `/ideas-to-prd` | Review the PRD | A PRD issue on GitHub |
| 3 | `/prd-to-issues` | Approve the list of issues | Issues for each layer, under the PRD* |
| 4 | `/implement` | Run it once per issue | Code and tests for that issue |
| 5 | `/qa` | Test the issue's code and close the issue | A closed issue, and a closed PRD after the last one |

- *`/prd-to-issues` splits the PRD into small pieces and creates one GitHub issue for each.
- Run Stages 1 to 3 once per feature. Then repeat Stages 4 and 5 for each issue that Stage 3 created.
- To change a decision after the PRD is published, run `/update-prd`. It updates the PRD and its issues.

### Words used here

- **PRD** (product requirements document): describes one feature, why it is needed and what was decided about it.
- **Issue:** a small piece of the feature, ideally small enough to build in one session.
- **Layer:** the part of the app an issue builds. The order is **UI → API → DB** (screens, then the server, then the database).
- **Stub:** a stand-in that returns made-up data, so a screen works before its server exists.
- **Stub seam:** the point where the UI meets its stub. Each UI issue names what it fakes and which later issue replaces it.
- **In-memory store:** where an API issue keeps its data until the DB issue is built. The data may be lost whenever the server restarts.
- **Prefactoring issue:** changes existing code to make later issues easier, or so that you can run the UI. It is built first and has no stub.
- **AFK issue:** the agent can build it without you ("away from keyboard").
- **HITL issue:** it needs you, for example for a design review ("human in the loop"). Run `/implement` on it as usual and stay at the keyboard. The issue says what it needs from you.

### Why top-down

The UI comes first, running on a stub. You can click through the feature and change your mind while that is still cheap. The API then replaces the stub, and the database comes last.

## One-time setup

Do 1 to 3 once on your computer, and 4 to 6 once for each project.

### 1. Install the skills

Copy or link these folders into `~/.claude/skills/`, so that each one is at `~/.claude/skills/<skill-name>/SKILL.md`:

- **The workflow:** `ideas-interview`, `ideas-to-prd`, `prd-to-issues`, `implement`, `qa`, `update-prd`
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

It asks about your issue tracker, labels, documents and project board. Choose **GitHub** as the issue tracker, because Stages 2 to 5 of this workflow need it. The skill then creates:

- `records/agents/KANBAN_BOARD.md`: your labels and columns
- `records/agents/ISSUE_TRACKER.md`: the board settings the skills read
- `records/agents/DOMAIN.md`: where your glossary and decision records are
- The labels and the project board on GitHub

You can change the labels' colors and descriptions when it asks you to review them. Keep the names, because the skills look for them.

### 5. Check the result

- The repo's **Labels** page on GitHub has the `category:*` and `status:*` labels.
- The project board has the columns Backlog, Ready, In progress, In review and Done.
- Every row of the "Label to column mapping" table in `records/agents/ISSUE_TRACKER.md` has an option ID.

Commit and push `records/agents/` and the change to `CLAUDE.md` or `AGENTS.md`.

### 6. Optional: show progress on the board

In the board's table view, click **+** in the rightmost column header. Under "Hidden fields", click **Parent issue**, then do the same for **Sub-issue progress**. You can now see how many issues of each PRD are done.

---

# The workflow, step by step

Start a fresh session for each Stage, and for each issue. Everything the next Stage needs is recorded in the files and issues, so nothing is lost, and the agent works better with an uncluttered context. Run `/implement` and `/qa` for the same issue in separate sessions too.

None of the workflow skills commit your code. Each Stage below says when to do it yourself.

## Stage 1: Flesh out your ideas

You have an idea for an app, feature or refactor and now you need to flesh it out in detail with your AI assistant. The result will be an `IDEAS.md` file that will be used to create a Product Requirements Document (PRD).

### Create an `IDEAS_DRAFT.md` file

Record your ideas in a `records/ideas/<idea-name>/IDEAS_DRAFT.md` file. The AI agent will reference this file during the interview process.

You will store the documentation for your ideas in the `records/ideas/<idea-name>` folder. You will be able to handoff the applicable documentation files to the next skill in your development workflow.

_NOTE: You will delete the `<idea-name>` folder once the feature is done so you don’t have feature rot (this is where the AI agent will read through old documentation that can be outdated and could confuse the AI and cause hallucinations)._


### Create a new branch

If things go completely wrong, this will enable you to destroy this branch and start over.

### Run Claude Code in a Docker Sandbox

See the instructions under the heading “Run Claude Code in a Docker Sandbox”.

### Clear the context window

Clear the context window with the `/clear` command before starting this stage.

### Select the higher (thinking) model

Select the higher (thinking) model: 

`/model claude-opus-5-5`

Refer to the section “How to use the models that are one version behind the latest” in this doc.

### Invoke the `/ideas-interview` skill

The `/ideas-interview` skill forces you to think through the details of your ideas. Run the following command:

```
/ideas-interview records/ideas/<idea-name>/IDEAS_DRAFT.md
```

1. If your idea holds several features, then you will pick one. The others are saved in `IDEAS_OUT_OF_SCOPE.md` (see "How `IDEAS_OUT_OF_SCOPE.md` works" below).
2. It reads your code and documents, so it doesn't ask what it can find out.
3. It creates `records/ideas/<idea-name>/IDEAS.md`.
4. It asks one question at a time, each with a recommended answer, and it checks **every** statement in the draft with you.
5. It saves each answer to the `IDEAS.md` file before asking the next question.

It may also add terms to your glossary (`CONTEXT.md`), and offer to record a big decision as an ADR (architecture decision record) in `records/adr/`.

The draft must be at exactly `records/ideas/<idea-name>/IDEAS_DRAFT.md`, with the name in kebab-case (such as `team-members`). Otherwise the skill stops and asks you to move it.

The questions come in this order:

1. Problem and users
2. Solution
3. Screens and flows, before any backend
4. The stub seams: what dummy data each screen uses until the API is built
5. Implementation
6. Testing
7. Out of scope

#### How `IDEAS_OUT_OF_SCOPE.md` works

- **What goes in it:**
  - the other features in your draft
  - anything the draft says this feature won't do
  - ideas outside the feature that come up during the interview. These are added right away, and it tells you.
- **How it decides:** if B needs A, and A solves your draft's problem without B, then B is out of scope. If A doesn't solve the problem without B, they belong in one feature.
- Near the end of the interview, it asks you to confirm that each idea stays out, and whether anything else should be out.
- When it finishes, it lists the titles in two groups, Later and Won't do. The PRD's "Out of Scope" section lists them too, so the agents don't build them.
- Nothing is created from it automatically. To build a Later idea, copy that idea into a new `records/ideas/<new-idea-name>/IDEAS_DRAFT.md` and start at Stage 1. Won't-do entries are never built.

#### Running it again on the same draft

- You can stop at any time and run the same command again. It carries on from `IDEAS.md`.
- **To add ideas, edit `IDEAS_DRAFT.md` and run it again.** It never edits your draft. New statements about this feature are added to `IDEAS.md` marked `(unconfirmed)`, and it asks you about each one. New ideas outside the feature go to `IDEAS_OUT_OF_SCOPE.md`.
- It also rechecks the finished sections for gaps, such as a missing screen, state or step.
- **If `IDEAS.md` is `Ready`**, it first checks whether the draft changed since. If it did, it shows the changed lines and recommends reopening. Then it asks whether to reopen it. Yes sets it back to `Draft`. No gives you the next command, with a warning if the PRD won't include the draft's changes.
- **If the PRD already has issues, or is in progress or closed**, it stops and tells you to run `/update-prd #<PRD>` instead.


### Check the `IDEAS.md` file

The `IDEAS.md` file should say `Status: Ready`, "Open questions" says `None`, and nothing is marked `(unconfirmed)`.

What the marks mean:

- `Status: Draft` while the interview is going on, and `Ready` when nothing is left open. `/ideas-to-prd` accepts only a `Ready` file.
- `(unconfirmed)` marks a statement copied from your draft that you haven't confirmed yet.
- An empty heading means the section hasn't been discussed yet. `None` means you confirmed there is nothing to say.
- The Interview log records each decision and the options you turned down.

### Commit your code

This interview stage can take a long time to work through. When you feel good about the documentation that has been created, then commit and push your code. You will also create a new branch in the implementation stage before you start generating any code.


### Tips

#### How to reference skills in the terminal

* You can type the beginning of the skill (e.g. /ide), select the correct skill from the options shown, and press the Tab key (not the Enter key). 
* Then you can reference the file with the `@` symbol, type the file name, select the correct file from the options shown, and press the Tab key (not the Enter key).
* Then press the Enter key to invoke the skill.
* Pressing the Tab key, instead of the Enter key, will allow you to pass files or URLs to the skill that you select. You could also pass other instructions to the skill, if necessary, before pressing Enter.

#### If you are running up against the context window token limit

As of this writing (Dec 2026), the smart zone for the context window token limit is around 120k to 140k.

1. Press the Escape button to pause the AI agent.
2. Invoke the `/compact-summarization-instructions` skill.
3. `/compact` the context window and pass it the summary that was printed.

#### Important tip regarding token usage

When you start a new session (e.g. after using the `/clear` command), if you notice that your context window fills up quite a bit after invoking a skill, then you may want to dig into that a little bit. You can ask your AI agent for some tips to cut your token usage. For example:

_When I start working in a new context window, why does my context window fill up with a lot of tokens after running the first command/skill? What are some tips for cutting back on token usage?_

#### Tips to cut back on token usage
You can ask your AI agent to perform any of these tasks or explain how they help to cut down on token usage:

1. Run `/context` — it shows the authoritative breakdown by category (system, tools, skills, MCP, messages). Start there; don't optimize blind.
    1. Example prompt: _Check the context command for me and offer suggestions for cutting back on token usage._
2. Prune unused skills/plugins. Remove any irrelevant skills (disable the plugin or delete the symlinks in .claude/skills). This could be a high-leverage change since it adds tokens to each session at the beginning.
    1. Example prompt: _Prune any unused skills._
3. Disable unused MCP servers — each adds tool schemas to the baseline token usage amount.
4. Scope your first commands. For example, instead of `git diff main...HEAD --stat` on a 284-file branch, keep the target paths focused: `git diff main -- env.ts vite.config.ts` or list just the files from the issue that you are working on. Avoid dumping binary/font-heavy diffs.
5. Batch doc-fetching skills. If you are using a documentation skill like `solidjs-v2`, ask grouped questions so it fetches fewer pages, rather than one fetch per small question.
6. Use `/compact` mid-session when a long task has accumulated a lot of tokens from file reads/tool output that you no longer need. `/compact` will summarize the session instead of resetting it.

#### If the agent is using too much jargon

The `plain-english` skill should eliminate most of this, but if you keep running into a lot of jargon, then this might help:

Say so with something like this:

_You are using a lot of jargon that I don't understand (e.g. the app chrome, one canonical way out, surface the membership list, snapshot). Please speak to me like a normal person, not like someone who is up on the latest jargon._

The agent will probably tell you what the jargon means and then simplify the language so you can work through the prompts quicker.

#### Ask the agent to perform research, if necessary

If the agent asks a question that requires more information before you can make a decision, then go ahead and ask the agent to perform some research and come back with the necessary information.


## Stage 2: Create a Product Requirements Document (PRD)

In Stage 1 you had a conversation with the `/ideas-interview` skill that clarified what you actually want to build. Now it's time to turn that conversation into a proper PRD. A PRD transforms a rough idea into a structured, actionable blueprint. 

The `/ideas-to-prd` skill is designed to guide you through this process systematically. It checks for undecided points, explores your code, and writes the PRD. Your PRD becomes your north star for implementation.

The `/ideas-to-prd` skill will create a markdown file (the PRD) to describe the expected outcomes, including user stories and implementation notes. Its "Out of Scope" section lists the ideas from your `IDEAS_OUT_OF_SCOPE.md` file, so the AI agents know not to build them.


### Clear the context window

### Select the higher (thinking) model

### Invoke the `/ideas-to-prd` skill

When your `IDEAS.md` is `Ready`, invoke the following command:

```
/ideas-to-prd path/to/IDEAS.md
```

1. This skill looks for points that are still undecided. If it finds any, it lists them and recommends going back to `/ideas-interview`. Or you can move forward, and the PRD will list them as "Not decided yet".
2. It writes the PRD to a file next to `IDEAS.md`, for example `PRD_NAME_OF_IDEA.md`. Nothing will be posted to GitHub yet.
3. You review the PRD file. Edit it directly or ask for changes.
4. When you say yes, it publishes exactly what the file says: the PRD, in the **Ready** column of the kanban board.

### Review the PRD 

The quality of your PRD directly impacts the quality of your issues, which impacts the quality of your implementation. So take time to get it right. Read through the PRD (markdown file) carefully and look for:

* **Problem Statement:** Does it accurately reflect the user's pain point?
* **User Stories:** Are they comprehensive and realistic?
* **Implementation Decisions:** Do they match what you discussed?
* **Testing Decisions:** Are the testing guidelines clear?

If revisions are needed, then edit the PRD directly or ask for changes.

Check that the PRD has been created as an issue. After you say "yes" to publishing the PRD, the markdown file should say `Published: #<number>` and the PRD should be turned into an issue on your GitHub kanban board.

### Commit your code

From now on the GitHub issue is the current version of the PRD, and the file is a record. The GitHub links in the PRD will point to the default branch, so they will work once the PRD is merged into the default branch.

### Tips

#### How to Display Labels on GitHub Kanban/Project Boards

If your labels are not showing up on your GitHub Projects kanban board, they might just be hidden by default.

1. Open your Project board.
2. Look just above and to the right of the columns and you will see a button labeled “View” with a gear icon.
3. Click that button → click “Fields” in the dropdown menu.
4. Look under the “Hidden fields” heading and click on “Labels,” which will move it under the “Visible fields” heading.
5. Click the “Save view” button.
6. In the popup that says “Saving these display options will make it the default for everyone in this view.” click “Save”.

Now your labels will appear on your issues.


## Stage 3: Create issues on your kanban board

The user stories in the PRD are turned into GitHub issues. Some stories are combined and others are split. Each issue builds one layer of a feature: the UI first, against a stub that returns dummy data, then the API that replaces the stub, then the database. Each layer's issue is blocked by the one before it, so you can test each layer in the app before the next one is built.

The /prd-to-issues skill will guide you through this process. It helps you identify the right size for your issues, spot dependency relationships, and distinguish between human-in-the-loop (HITL) and away-from-keyboard (AFK) work.

### Clear the context window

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


1. This skill reads the PRD and your code, and asks about anything still undecided.
2. It shows a numbered list of issues. Each has a layer, whether it is AFK or HITL, what it stubs and what blocks it.
3. You ask for changes until the list is right. Check that no issue is too big, and that each one waits only for issues it really needs.
4. It creates the issues as sub-issues of the PRD in the **Ready** column, and moves the PRD to **In progress**.

### Review the proposed issues

This skill will present a numbered list of potential issues. For each one, it shows:

* The title and description
* Whether it's HITL or AFK
* What it depends on (if anything)
* Which user stories it addresses

Pay special attention to the first issues. The UI issues set the patterns the later layers follow.

Don't worry about getting it "perfect" on the first try. Iteration is part of the process. Feel free to ask the agent to split issues that feel too thick or merge ones that feel too thin. Reorder dependencies if needed. Once you're happy with the breakdown, approve it and move forward.

The skill will then create all the issues in GitHub and label them. Each issue will have:

* A link back to the parent PRD
* The layer (UI, API, DB)
* What to build
* Acceptance criteria (checkboxes)
* GitHub "blocked-by" links to other issues
* User stories addressed

### Verify the issues were created

Check your Kanban board and/or the Issues tab in your GitHub repo. The PRD issue lists its issues under "Sub-issues". Blocked issues will have a "Blocked" icon on the board. You should also see numbered issues on the board in dependency order. Open a few issues and scan the content. 

* Does each one feel like something you could grab and implement without being stuck?
* Do they feel like the right size? 
* Can you imagine implementing each one independently?


### Invoke the `/update-prd` skill

_NOTE: You can run this at any point after Stage 2._

If you want to change a decision that was made in a PRD or update an issue that is tied to a PRD, then invoke the following command:

```
/update-prd [PRD issue number] [Description of decision you want to change]
```

For example:

```
/update-prd #42 Invited members can invite other people after all.
```

This skill will:

1. Read the PRD and all its issues, and check where each one is on the board.
2. Ask about the change if you didn't describe it, then ask any follow-up questions one at a time, each with a recommended answer. As in `/prd-to-issues`, every question gets an answer.
3. Show the proposed changes before making any:
    - The new PRD text
    - Edits to issues that haven't been started yet
    - New issues to change code that's already built (issues in review or closed). Each one is a sub-issue of the same PRD.
    - Issues in progress: it warns you, because someone is working on them, and recommends finishing that issue first and then adding a new issue for the change.
4. Apply the changes once you approve them, and put the new issues in the Ready column.
5. Report what changed and which issue to build next.

This skill never touches code. `IDEAS.md` stays unchanged as the record of the original interview, and the PRD issue stays the current version.


## Stage 4: Implement code

Now that you have issues on your kanban board, it is time to start implementing them.

### Create a new branch

Pick the first/next issue that you need to work on based on the dependency order and create a branch for the implementation work. This way, if anything goes wrong, you can destroy the branch and start again. For example:

```
git switch -c feature/#<issue-number>
```

Or

```
git switch -c feature/issue-title-from-github
```

### Clear the context window for a new session

### Select the higher (thinking) model

### Invoke the `/implement` skill

In your new branch, invoke the `/implement` skill to instruct the LLM to work on one specific issue at a time from your Github repo. For example:

```
/implement https://<github-issue-link>
/implement #47
```

This skill will:

1. Check that the issue is open and that its blockers are closed.
2. Move the issue to **In progress**.
3. Build only that issue, writing tests as it goes (`/tdd`).
4. Review its own work (`/code-review`).
5. Add an "Agent QA" section to the issue, listing the changed files, and move it to the **In review** column in the kanban board.


The `/implement` skill references the `/tdd` and `/code-review` skills. The `/tdd` skill is used throughout the implementation stage and the `/code-review` skill is used at the end of the implementation stage, which is similar to asking another developer to review your code before you submit it to the QA team.

LLMs often hallucinate and go off the rails when they are given too much to do without any oversight. The `/implement` skill handles only one issue at a time.

The `/tdd` skill explains test-driven development (TDD) and teaches the AI how to perform TDD. The tests are critical to the AI agent writing good code because they offer feedback to the AI. If your AI is writing bad code, then one of the best ways to improve that is to improve the quality of the tests. That probably means that you need to give the AI agent better explanations for your test requirements.

### Approve permission requests as they come up

The agent will ask for permission to run bash scripts. You'll need to approve these requests as usual.

### Review the code the agent wrote

Look at the actual implementation. Does it make sense? Is it testable? Did it follow the TDD approach (test first, minimal implementation)? Did it produce good or bad tests?

### Check your issues in GitHub

Check that the issue now has an Agent QA section and is in the "In review" column on your kanban board.

### Refine the agent, if necessary

If the agent struggled, then identify where the agent struggled. Did it:

* Write poor tests?
* Skip feedback loops (i.e. skipped tests)?
* Misunderstand the requirements? If so, then improve the issue or the PRD (`/update-prd`).

If the tests were the problem, then update the `/tdd` skill (`tdd/SKILL.md`, `tdd/TESTS.md`, `tdd/MOCKING.md`) to help the agent do better next time. Take a moment to look at the skill files to understand the workflow:

* `SKILL.md` defines the test-driven development process
* Supporting files like `TESTS.md` and `MOCKING.md` provide guidance on writing good tests


## Stage 5: Run your code through quality assurance

This is an overview of the steps this skill will go through:

1. **The agent will perform "Agent QA".** It compares the code with each acceptance criterion, runs the tests and reviews the changes.
2. **You choose what to fix.** It lists the problems it found, by severity. It fixes the ones you pick, then checks again.
3. **It writes a "Human QA Plan"** in the issue: exact steps for you to test, with the result to expect.
4. **You test the feature** and say how it went. If something fails, it can fix it now or create a follow-up issue.
5. **You close the issue.** Before you confirm, it lists any code you haven't committed. Commit that first. It then ticks the acceptance criteria it verified and moves the issue to **Done**.

### Clear the context window

### Select the right model for the job

### Perform Agent QA

The `/qa` skill will instruct the AI agent to perform “Agent QA” where the AI agent will read the “Agent QA” section in the GitHub issue and will review its own code. This can catch a lot of bugs because the AI’s code review will be performed in the smart zone. QA is how you can enforce your coding standards onto the AI agent.

Invoke the `/qa` skill and pass it the URL of the GitHub issue that you are working on:

```
/qa https://<github-issue-link>
```

Or

```
/qa #47
```

When the AI agent discovers bugs, you will be given some options for how you want to handle those bugs (e.g. Do you want to fix them now? Do you want to create issues in GitHub and address them later?).

#### Follow-up issues

- A follow-up issue goes to the **Backlog** with `status:needs-triage`. It is labelled `category:bug` for a problem or `category:enhancement` for a new item, and links to the original issue.
- If the follow-up must be finished before the PRD counts as done, `/qa` asks whether to make it a sub-issue of the PRD.
- To work on one, run `/implement #<n>`. It asks whether the issue is ready to build or needs planning. To plan a bigger item, copy it into an `IDEAS_DRAFT.md` and start at Stage 1.

### Perform Human QA

Once all of the Agent QA is complete, you will be given the option to proceed with a Human QA Plan. The `/qa` skill will record a detailed, step-by-step plan under the heading "Human QA Plan" in your GitHub issue. You can follow that plan to perform manual testing yourself.

Sometimes you will find it hard to trace the data flow in particular parts of the app as it is being built. So in order to help you understand what to look for in your QA checks, you can ask your AI agent something like this:

_I am ready for the Human QA, but I want to understand the data flow so I can run the app in development and trace a request/response cycle and understand what is happening in the code all along the way. Can you place numbered console.log statements throughout the code that will tell what is happening at each step?_

This should help bring clarity to this QA step.

#### Testing each layer

- A UI issue's Human QA Plan tests the screens with dummy data. It lists the tests that have to wait for the API and DB issues, and those tests go into the later issues' plans. Don't fail a UI issue because its data is fake or doesn't save.
- After an API issue, data may disappear when the server restarts (the in-memory store) until the DB issue is done.
- You can close an issue only when no Critical or High findings remain. Findings that weren't fixed are recorded in the issue under "Agent Code Review Findings".

However, if you feel like manual testing is unnecessary at this point, then you can move on by telling the agent to close the issue as complete.


### Merge branch or raise a PR, then let `/qa` close the issue

At the end of the QA stage you will be asked what you would like to do next with the GitHub issue and you will be provided with some options along with recommendations. You can do one of the following:

**For solo developers:** Merge your feature branch into your integration branch (e.g. dev) then ask the agent to close the GitHub issue and move it to the **Done** column.

**For development teams:** Raise a PR. After your PR has been approved and merged into your integration branch, then let the agent close the GitHub issue with this command:

```
/qa Close issue #47
```

It asks whether Human QA is done. You can tell it to close the issue as complete. It will confirm your decision to close the issue before closing.

### Closing the last issue of a PRD

When you close the last issue, `/qa`:

1. checks every user story end to end against the real code
2. looks for leftover stubs and in-memory stores
3. runs the full test suite
4. offers to close the PRD

If a story doesn't work, it recommends follow-up issues under the PRD first. Stage 6 waits for this step.


### Congratulations! 

Now it’s time to move onto the next issue!


## Stage 6: Remove old files

Once you are done implementing all the issues from your PRD(s), then you can remove any old files from the `records/ideas` directory **only after `/qa` closes the parent PRD**. Keep in mind that you don't have to remove old files until everything is complete. Before deleting the directory, ask the agent if there are any out-of-scope ideas that still need to be implemented. To be certain that you are not deleting anything that you shouldn't, you should copy any out-of-scope ideas that you still want into their own `IDEAS_DRAFT.md` files.

Keep in that that some out-of-scope entries are out-of-scope because they don't belong in your app and they will never be built. So those can be deleted without implementing them.

If you leave old files in your repo, then you can run the risk of confusing your AI agents because they can refer to those old files. This would be especially bad if your design decisions had changed over time and you still had old files from a previous design.

_NOTES:_
* _The Architecture Design Records (ADRs) are often system-wide decisions rather than specific to a particular ideas or feature request. So the ADRs are stored in the `records/adr/` directory instead of the `records/ideas/<idea-name>/` directory. When necessary, some ADRs might be stored inside the directories for specific features (the filepath follows this pattern: `src/<context>/records/adr/`; e.g. `src/billing/records/adr/`). Since the ADRs and the `CONTEXT.md` file are used for the project’s architectural decisions, they do not get removed once the idea or feature request is complete. Read the `/ideas-interview` skill for more details._
* _Remember to keep `records/audits/<audit-name>/` until every file in `findings-that-need-prds/` has become a PRD or been dropped._

---

# An example starting from an audit

This example starts from an audit made with the [audit workflow](../audit-workflow/README.md).

**A finding that needs its own PRD** is saved as a file in `records/audits/<audit-name>/findings-that-need-prds/`, such as `ORD-013_CSV_EXPORT.md`:

1. Copy the file into `records/ideas/<idea-name>/IDEAS_DRAFT.md`.
2. Run `/ideas-interview records/ideas/<idea-name>/IDEAS_DRAFT.md`. It also reads the audit findings and ADRs the file links to.
3. Carry on with `/ideas-to-prd`. It creates a new issue for the PRD.

**An audit's work issue** (it has a "What to change" section) needs no PRD. Start at Stage 4 with `/implement`. These issues aren't split into layers, so nothing is stubbed.

## Stopping, resuming and re-running

You can stop at any time. To carry on, run the same command again.

| Skill | What happens when you run it again |
|---|---|
| `/ideas-interview <IDEAS_DRAFT.md>` | It reads the `IDEAS.md` next to the draft, adds anything new from the draft, looks for gaps, then continues with the first open question. If the file is `Ready`, it asks before reopening it |
| `/ideas-to-prd <IDEAS.md>` | It keeps your edits to the PRD file, finds what was already published and creates only what is missing |
| `/prd-to-issues #<PRD>` | It lists the existing issues and creates only the missing ones |
| `/implement #<issue>` | It starts from the issue and the code as they are now. Tell it what is already done |
| `/qa #<issue>` | If the issue already has a Human QA Plan, it asks whether you have tested it |

**To change a feature after its PRD is published:**

- **No issues yet:** run `/ideas-interview` on the same `IDEAS_DRAFT.md` and reopen the idea, then run `/ideas-to-prd` again. It offers to update the PRD. Or run `/update-prd #<PRD>`.
- **Issues exist:** run `/update-prd #<PRD>`. It updates the PRD, edits issues that haven't started, and creates new issues for work that is already built.

**If a session gets long**, run `/compact-summarization-instructions`. It writes instructions to use with `/compact`, so the important points are kept.

## Common problems

| Problem | What to do |
|---|---|
| "Run `/setup-ai-skills`" | The files in `records/agents/` are missing or incomplete. Run it in this project |
| A label is missing | Run the `gh label create` command the skill prints, then run the skill again |
| `gh` can't see the project board | Run `gh auth refresh -s project` |
| `gh` doesn't know `--parent` or `--blocked-by` | Upgrade `gh` |
| Links in an issue give a 404 | Commit and push `records/ideas/`, `records/adr/` and `CONTEXT.md`. The links point to your default branch, so they work once the files are there |
| `/ideas-to-prd` refuses your file | It is still a `Draft`. Finish it by running `/ideas-interview` on its `IDEAS_DRAFT.md` |
| `/implement` says the issue is blocked | Finish the issues it names first, or tell it to carry on anyway |
| `/qa` says the issue wasn't prepared | Run `/implement` on it first |
| A step stopped halfway | Run the same command again |
| An older PRD's issues aren't under "Sub-issues" | Run `/prd-to-issues #<PRD>`. It offers to link them |

## Reference

### Files created in your project

```
CONTEXT.md                      glossary of your project's terms
records/
├── adr/                        big decisions, one file each
├── agents/                     settings from /setup-ai-skills
└── ideas/
    └── team-members/
        ├── IDEAS_DRAFT.md      your draft, which you write
        ├── IDEAS.md            every decision from the interview
        ├── IDEAS_OUT_OF_SCOPE.md  ideas that are not part of this feature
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
| `BOARD.md` | `ideas-to-prd/`, `prd-to-issues/`, `implement/`, `qa/`, `update-prd/` | `findings-to-issues/` |
| `ISSUE_TEMPLATE.md` | `prd-to-issues/`, `update-prd/` | None |
| `CONTEXT_FORMAT.md` | `ideas-interview/` | `audit-interview/`, `review-findings/` |
| `ADR_FORMAT.md` | `ideas-interview/` | `review-findings/` |

After a change, update your installed copy of the skill too, unless it is linked to this repo.
