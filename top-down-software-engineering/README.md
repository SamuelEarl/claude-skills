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
- Run steps 1 to 3 once per feature. Then repeat steps 4 and 5 for each issue that step 3 created.
- To change a decision after the PRD is published, run `/update-prd`. It updates the PRD and its issues.

### Words used here

- **PRD** (product requirements document): describes one feature, why it is needed and what was decided about it.
- **Slice:** a small piece of the feature with its own issue, ideally small enough to build in one session.
- **Layer:** the part of the app a slice builds. The order is **UI → API → DB** (screens, then the server, then the database).
- **Stub:** a stand-in that returns made-up data, so a screen works before its server exists.
- **AFK slice:** the agent can build it without you ("away from keyboard").
- **HITL slice:** it needs you, for example for a design review ("human in the loop").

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

It asks about your issue tracker, labels, documents and project board. Choose **GitHub** as the issue tracker, because steps 2 to 5 of this workflow need it. The skill then creates:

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

In the board's table view, click **+** in the rightmost column header. Under "Hidden fields", click **Parent issue**, then do the same for **Sub-issue progress**. You can now see how many slices of each PRD are done.

---

I need to:

1. Read through these steps and make sure that they are well-documented and make sense.
2. Ask the agent to check these steps for accuracy and report any discrepancies between the skills and the documentation.
3. Ask the agent if there are any improvements that should be made to these skills (e.g. are there steps that could be automated).
4. Ask the agent if they are missing any important information (e.g. how the /ideas-interview skill behaves when running it again on the same draft, how the IDEAS_OUT_OF_SCOPE work).
5. Test the updated skills with dry-runs.

---

# The workflow, step by step

Start a fresh session for each step, and for each slice. Everything the next step needs is recorded in the files and issues, so nothing is lost, and the agent works better with an uncluttered context. Run `/implement` and `/qa` for the same slice in separate sessions too.

None of the workflow skills commit your code. Each step below says when to do it yourself.

## Step 1: Flesh out your ideas

You have an idea for an app, feature or refactor and now you need to flesh it out in detail with your AI assistant. The result will be an `IDEAS.md` file that will be used to create a Product Requirements Document (PRD).

### Create an `IDEAS_DRAFT.md` file

Record your ideas in a `/records/ideas/<idea-name>/IDEAS_DRAFT.md` file. The AI agent will reference this file during the interview process.

You will store the documentation for your ideas in the `/records/ideas/<idea-name>` folder. You will be able to handoff the applicable documentation files to the next skill in your development workflow.

NOTE: You will delete the `<feature-name>` folder once the feature is done so you don’t have feature rot (this is where the AI agent will read through old documentation that can be outdated and could confuse the AI and cause hallucinations).


### Create a new branch

If things go completely wrong, this will enable you to destroy this branch and start over.

### Run Claude Code in a Docker Sandbox

See the instructions under the heading “Run Claude Code in a Docker Sandbox”.

### Clear the context window

Clear the context window with the `/clear` command before starting this stage.

### Select the higher (thinking) model

Select Opus - the second to last version: 

`/model claude-opus-5-5`

Refer to the section “How to use the models that are one version behind the latest” in this doc.

### Invoke the `/ideas-interview` skill

The `/ideas-interview` skill forces you to think through the details of your ideas. Run the following command:

```
/ideas-interview path/to/IDEAS_DRAFT.md
```

1. If your idea holds several features, then you will pick one. The others, and anything else that is out of scope, will be saved in an `IDEAS_OUT_OF_SCOPE.md` file next to `IDEAS.md`. To work on one of them later, copy it into its own `IDEAS_DRAFT.md` and start again from step 1.
2. It reads your code and documents, so it doesn't ask what it can find out.
3. It creates `records/ideas/<idea-name>/IDEAS.md`.
4. It asks one question at a time, each with a recommended answer. If you gave it a draft, it checks **every** statement with you.
5. It saves each answer to the `IDEAS.md` file before asking the next question.

It may also add terms to your glossary (`CONTEXT.md`), and offer to record a big decision as an ADR (architecture decision record) in `records/adr/`.

NOTE: If your session drops during the interview process, then you can run `/ideas-interview path/to/IDEAS_DRAFT.md` again it will pick up where it left off based on the answers that are recorded in the `IDEAS.md` file.


### Check the `IDEAS.md` file

The `IDEAS.md` file should say `Status: Ready`, "Open questions" says `None`, and nothing is marked `(unconfirmed)`.

### Commit your code

This interview stage can take a long time to work through. When you feel good about the documentation that has been created, then commit and push your code. You will also create a new branch in the implementation stage before you start generating any code.


### Tips

#### How to reference skills in the terminal

* You can type the beginning of the skill (e.g. /ide), select the correct skill from the options shown, and press the Tab key (not the Enter key). 
* Then you can reference the file with the `@` symbol, type the file name, select the correct file from the options shown, and press the Tab key (not the Enter key).
* Then press the Enter key to invoke the skill.
* Pressing the Tab key, instead of the Enter key, will allow you to pass files or URLs to the skill that you select. You could also pass other instructions to the skill, if necessary, before pressing Enter.

#### If you are running up against the context window token limit

As of this writing (Dec 2026), the context window token limit is around 120k to 140k.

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


## Step 2: Create a Product Requirements Document (PRD)

In Step 1 you had a conversation with the `/ideas-interview` skill that clarified what you actually want to build. Now it's time to turn that conversation into a proper PRD. A PRD transforms a rough idea into a structured, actionable blueprint. 

The `/ideas-to-prd` skill is designed to guide you through this process systematically. It asks detailed questions, explores your codebase, and ultimately produces a GitHub issue with your PRD that becomes your north star for implementation.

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

From now on the GitHub issue is the current version of the PRD, and the file is a record.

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


## Step 3: Create issues on your kanban board

Turn the PRD into individual issues with blocking/dependent relationships. The user stories that are outlined in the PRD will be organized into GitHub issues. That means that some user stories could be combined and others could be split up to create issues that are a layered slice of associated UI, API, and/or DB stories.

This skill will break the PRD down into independently-workable GitHub issues. Each issue should be a UI-first layered slice: small enough to implement without getting blocked, but complete enough to be demo-able on its own. When necessary, each slice will include a UI layer, an API layer, and a DB layer in the slice. The UI will be built first against stubs returning dummy data, then build the API, then the DB.

The UI-first approach is a top-down approach to development and works well for visual learners where you can test each layer in the slice (UI → API → DB) from the user’s perspective before implementing and testing the next layer in the slice.

The /prd-to-issues skill will guide you through this process. It helps you identify the right granularity for your slices, spot dependency relationships, and distinguish between human-in-the-loop (HITL) and away-from-keyboard (AFK) work.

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
2. It shows a numbered list of slices. Each has a layer, whether it is AFK or HITL, what it stubs and what blocks it.
3. You ask for changes until the list is right. Check that no slice is too big, and that each one waits only for slices it really needs.
4. It creates the issues as sub-issues of the PRD in the **Ready** column, and moves the PRD to **In progress**.

### Review the proposed layered slices

This skill will present a numbered list of potential issues. For each one, it shows:

* The title and description
* Whether it's HITL or AFK
* What it depends on (if anything)
* Which user stories it addresses

The PRD issue lists the slices under "Sub-issues". Blocked slices will have a "Blocked" icon on the board. Read through the slices carefully. Do they feel like the right size? Can you imagine implementing each one independently?

Pay special attention to the first slice. This might be a complete vertical slice through the entire feature, something that touches every layer (UI, API, database, tests) but implements just one narrow path. All subsequent slices might be based on the patterns that are established this slice.

Don't worry about getting it "perfect" on the first try. Iteration is part of the process. Feel free to ask the agent to split slices that feel too thick or merge ones that feel too thin. Reorder dependencies if needed. Once you're happy with the breakdown, approve it and move forward.

The skill will then create all the issues in GitHub and label them. Each issue will have:

* A link back to the parent PRD
* A description of the layered slice
* Acceptance criteria (checkboxes)
* Blocked-by relationships (referencing other issue files)
* User stories addressed

### Verify the issues were created

Check your Kanban board and/or the Issues tab in your GitHub repo. You should see numbered issues in dependency order. Open a few and scan the content. Does each one feel like something you could grab and implement without being stuck?

### Invoke the `/update-prd` skill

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


## Step 4: `/implement`

Now that you have issues on your kanban board, it is time to start implement them.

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

The `/implement` skill explains test-driven development (TDD) and teaches the AI how to perform TDD. The tests are critical to the AI agent writing good code because they offer feedback to the AI. If your AI is writing bad code, then one of the best ways to improve that is to improve the quality of the tests. That probably means that you need to give the AI agent better explanations for your test requirements.

### Approve permission requests as they come up

The agent will ask for permission to run bash scripts. You'll need to approve these requests as usual.

### Review the code the agent wrote

Look at the actual implementation. Does it make sense? Is it testable? Did it follow the TDD approach (test first, minimal implementation)? Did it produce good or bad tests?

### Check your issues in GitHub

At the end of the implementation stage you will be asked to verify the acceptance criteria. After you have verified all the acceptance criteria, the AI agent will prepare the issue for QA. At this point you should check your issue in GitHub and verify that the issue has been updated.

### Refine the agent, if necessary

If the agent struggled, then identify where the agent struggled. Did it:

* Misunderstood the requirements?
* Wrote poor tests?
* Skipped feedback loops (i.e. skipped tests)?

If necessary, update the `/implement` skill to help the agent do better next time. Take a moment to look at the skill files to understand the workflow:

* `SKILL.md` defines the test-driven development process
* Supporting files like `TESTS.md` and `MOCKING.md` provide guidance on writing good tests


## Step 5: Run your code through quality assurance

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

When the AI agent discovers bugs, you will be given some options for how you want to handle those bugs (e.g. Do you want to fix them now? Do you want to create issues in GitHub and address them later?).

### Perform Human QA

Once all of the Agent QA is complete, you will be given the option to proceed with a Human QA Plan. The `/qa` skill will record a detailed, step-by-step plan under the heading "Human QA Plan" in your GitHub issue. You can follow that plan to perform manual testing yourself.

Sometimes you will find it hard to trace the data flow in particular parts of the app as it is being built. So in order to help you understand what to look for in your QA checks, you can ask your AI agent something like this:

_I am ready for the Human QA, but I want to understand the data flow so I can run the app in development and trace a request/response cycle and understand what is happening in the code all along the way. Can you place numbered console.log statements throughout the code that will tell what is happening at each step?_

This should help bring clarity to this QA step.

However, if you feel like manual testing is unnecessary at this point, then you can move on by telling the agent to close the issue as complete.

### Verify updates to your GitHub issue

At the end of the QA stage you will be asked what you would like to do next with the GitHub issue and you will be provided with some options along with recommendations. Regardless of what you decide to do at this point you should read through your issue in GitHub and verify that it has been updated and/or closed and move to the **Done** column.

### Merge branch or raise a PR and close the GitHub issue

After you have completed all of the QA steps, you can merge your feature branch into your integration branch (e.g. dev) or raise a PR and close the GitHub issue. 

Congratulations! Now it’s time to move onto the next issue!


## Step 6: Remove old files

Once you are done implementing all the issues from your PRD(s), then remove any old files from the `/records/ideas` directory. If you leave them in there, then you will run the risk of confusing your AI agents because they can refer to those old files. This would be especially bad if your design decisions had changed over time and you still had old files from a previous design.

NOTE: The Architecture Design Records (ADRs) are often system-wide decisions rather than specific to a particular feature request. So the ADRs are stored in the `records/adr/` directory instead of the `records/ideas/<idea-name>/` directory. When necessary, some ADRs might be stored inside the directories for specific features, like `src/billing/`. Since the ADRs and the `CONTEXT.md` file are used for the project’s architectural decisions, they do not get removed once the feature request is complete. Read the `/ideas-interview` skill for more details.

---

# An example 

This example starts from an issue that already exists.

**An issue that needs planning**, such as an audit's "Needs PRD" issue from the [audit workflow](../audit-workflow/README.md):

1. Copy the issue's text, with its link, into `records/ideas/<idea-name>/IDEAS_DRAFT.md`.
2. Run `/ideas-interview records/ideas/<idea-name>/IDEAS_DRAFT.md`. It also reads the audit findings the issue links to.
3. Carry on with `/ideas-to-prd`. It creates a new issue for the PRD.
4. Close the old issue, with a comment that links to the PRD.

**An audit's work issue** (it has a "What to change" section) needs no PRD. Start at step 4 with `/implement`. These issues aren't split into layers, so nothing is stubbed.

## Stopping, resuming and re-running

You can stop at any time. To carry on, run the same command again.

| Skill | What happens when you run it again |
|---|---|
| `/ideas-interview <IDEAS_DRAFT.md>` | It reads the `IDEAS.md` next to the draft, adds anything new from the draft, looks for gaps, then continues with the first open question. If the file is `Ready`, it asks before reopening it |
| `/ideas-to-prd <IDEAS.md>` | It keeps your edits to the PRD file, finds what was already published and creates only what is missing |
| `/prd-to-issues #<PRD>` | It lists the existing slices and creates only the missing ones |
| `/implement #<slice>` | It starts from the issue and the code as they are now. Tell it what is already done |
| `/qa #<slice>` | If the issue already has a Human QA Plan, it asks whether you have tested it |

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
| `/implement` says the issue is blocked | Finish the slices it names first, or tell it to carry on anyway |
| `/qa` says the issue wasn't prepared | Run `/implement` on it first |
| A step stopped halfway | Run the same command again |
| An older PRD's slices aren't under "Sub-issues" | Run `/prd-to-issues #<PRD>`. It offers to link them |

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
