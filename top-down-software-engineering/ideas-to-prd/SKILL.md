---
name: ideas-to-prd
description: Turn a Ready IDEAS.md into a PRD file the user can review, then publish it as a GitHub issue, with a backlog issue for each later idea. Safe to run more than once. Use when the user wants to create a PRD after /ideas-interview.
argument-hint: "path/to/IDEAS.md or idea folder"
disable-model-invocation: true
---

# Ideas To PRD

Write a PRD from an `IDEAS.md`, let the user review it as a file, then publish exactly what the file says. Work from `IDEAS.md`, the files it links to and the code, not from the conversation.

Don't interview the user: the design was settled in `/ideas-interview`. Never change project code and never commit.

Board commands are in [BOARD.md](BOARD.md), and the PRD file's layout is in [PRD_TEMPLATE.md](PRD_TEMPLATE.md).

## 1. Check the setup

- **Input.** Read the `IDEAS.md` given as the argument (a folder means its `IDEAS.md`). If none was given, list the `docs/ideas/*/IDEAS.md` files with `Status: Ready` and ask which one.
- **It must be `Ready`.** If it is a `Draft`, or still has `(unconfirmed)` marks or open questions, stop and tell the user to run `/ideas-interview <path>`.
- **Setup files.** `docs/agents/ISSUE_TRACKER.md` and `docs/agents/KANBAN_BOARD.md` must exist. If not, stop and tell the user to run `/setup-ai-skills`.
- **GitHub.** Get the repo and the board configuration (BOARD.md).
- **Labels.** These must exist (BOARD.md, "Check labels"): `category:prd`, `category:enhancement`, `status:ready-to-create-issues`, `status:needs-triage`.

## 2. See what is already done

The PRD file is `docs/ideas/<idea-name>/PRD_<IDEA_NAME>.md`, with the idea name in capitals and underscores: `team-members` → `PRD_TEAM_MEMBERS.md`.

**Look for a PRD that was published but not recorded**, in case an earlier run stopped halfway. Do this when `PRD:` is `None`:

```bash
gh issue list --label "category:prd" --state all --limit 500 --json number,title,state,body \
  --jq '.[] | select(.body | contains("docs/ideas/<idea-name>/IDEAS.md")) | {number,title,state}'
```

If `Source:` is an issue, read that issue too: its body may already be the PRD while its labels are not changed yet. If you find the PRD either way, compare its title and body with the PRD file:

- **They match:** the user already approved it. Finish whatever is left of step 5 without asking again.
- **They differ, or there is no PRD file:** show the difference and ask which version to keep. To keep GitHub's, copy its text into the PRD file, then finish what is left of step 5. To keep the file's, get it approved in step 4 and publish it as an update, then do the same.

**If the PRD's number is already recorded**, check its state and its column:

```bash
gh issue view <n> --json state,labels,subIssues
```

If its column doesn't match its status label, move it (BOARD.md, "Check an issue's column and blockers"). Check the later-idea issues that have a number in the same way, but leave closed ones alone.

Then carry on from the first row that fits:

| State | Do this |
|---|---|
| No PRD file, `PRD: None` | Step 3 |
| PRD file says `Not published` | Reuse it, so the user's edits are kept. If `IDEAS.md` says something different, show what differs and ask before changing the PRD file. Then step 4 |
| PRD published, and it is closed, has sub-issues, or is `status:in-progress` | Leave the PRD alone. Finish any missing later-idea issues, then step 6. Changes to a PRD that is being built need a new idea |
| PRD file says `#<n> (update pending)` | Carry on with the update below |
| PRD published, no sub-issues | Finish any missing later-idea issues. If `IDEAS.md` has changed since, offer to update the PRD |

**"Something different" and "changed"** mean a decision in `IDEAS.md` that the PRD contradicts or leaves out. Ignore the `PRD:` line, the Issue column and differences in wording.

**To update a published PRD:**

1. Fetch the issue's current title, body and comments. The GitHub issue is the current version, so if it differs from the PRD file, copy its text into the file first.
2. Change the file to match `IDEAS.md`, and set `Published: #<n> (update pending)`. If an edit made on GitHub conflicts with `IDEAS.md`, show both and ask.
3. Go to step 4.

**Missing later-idea issues** are rows of the "Later ideas" table with an empty Issue column. If the PRD file has no section for one, add it and get it approved in step 4.

## 3. Write the PRD file

1. Read `IDEAS.md`, `CONTEXT.md`, and every ADR that touches this feature, even ones `IDEAS.md` doesn't link to. If `Source:` is an issue, read its body, its comments and its linked audit findings. Explore the code the feature touches.
2. **Look for undecided points before writing anything.** A point is undecided if `IDEAS.md` doesn't settle it, or the code contradicts it, and two developers could build it differently in a way users would notice. Don't settle it here. If there are any:
   - List them, recommend `/ideas-interview <path>`, and wait. Don't write the PRD file yet.
   - If the user chooses to carry on, list them in the PRD under "Further Notes" as "Not decided yet".

   Wording, and the user stories that follow from settled decisions, are yours to write.
3. Write the PRD file from [PRD_TEMPLATE.md](PRD_TEMPLATE.md). Use the glossary's terms and respect the ADRs. If a term is missing from the glossary, tell the user; don't add it here.
4. Add a section to "Later-idea issues" for each row of the "Later ideas" table whose Issue column is empty. Leave out rows that already have a number or `None: <reason>`.

## 4. Get approval

Don't print the PRD in the terminal. Tell the user:

- The path of the PRD file
- What publishing will do: create a new issue, replace the text and title of issue `#<n>`, or update PRD `#<n>`
- Which labels and board columns will change, e.g. "`category:enhancement` becomes `category:prd`, and it moves from Backlog to Ready"
- The titles of the later-idea issues it will create, or "none"
- Anything listed as "Not decided yet"
- That they can edit the file directly or ask you for changes

Wait for a clear yes. Make any changes they ask for in the file, and ask again.

## 5. Publish

**Read the PRD file again first**: the user may have edited it. Publish what it says, word for word. Write issue bodies to a temporary folder outside the repo.

### The PRD

The issue's title is the file's H1. Its body is everything after the `Published:` line and before `## Later-idea issues`.

- **New PRD** (`Source:` is a file or `None`): create the issue with labels `category:prd,status:ready-to-create-issues` and no parent.
- **`Source:` is an issue:** that issue becomes the PRD.
  1. Replace its title and body: `gh issue edit <n> --title "<title>" --body-file <body file>`
  2. Remove every `category:*` and `status:*` label it has, and add `category:prd` and `status:ready-to-create-issues`.
  3. Leave its parent alone. A PRD that came from an audit stays a sub-issue of the audit's tracking issue.
- **Update:** replace the title and body only. Leave the labels alone.

Then, in this order:

1. Write `PRD: #<n>` in `IDEAS.md` and `Published: #<n>` in the PRD file. Do this as soon as the labels are right, before any other command.
2. Move the PRD to the Ready column with `READY_OPTION_ID` (BOARD.md). Skip this for an update.

### The later-idea issues

First look for ones an earlier run created but didn't record:

```bash
gh issue list --label "category:enhancement" --state all --limit 500 --json number,title,body \
  --jq '.[] | select(.body | contains("docs/ideas/<idea-name>/IDEAS.md")) | {number,title}'
```

If one matches a later idea, record its number and check its column instead of creating it again. Then, for each section left under "Later-idea issues":

1. The issue's title is the section's heading, and its body is the text below it. Replace `#<PRD>` in the body with the PRD's number.
2. Create the issue with labels `category:enhancement,status:needs-triage`. **Don't make it a sub-issue of the PRD**: the PRD can't be finished while it has open sub-issues, and this work isn't part of it.
3. Write its number in the Issue column of `IDEAS.md` straight away.
4. Move it to Backlog with `BACKLOG_OPTION_ID` (BOARD.md).

If the user deleted an idea's section from the PRD file, don't create an issue for it. Write `None: removed in PRD review` in its Issue column.

If a command fails, stop, and report what was created and what wasn't. Running this skill again picks up where it stopped.

## 6. Finish

- Report the PRD's number and link, the later-idea issues created, and anything skipped.
- Repeat anything listed as "Not decided yet". `/prd-to-issues` will ask about it.
- Tell the user that the GitHub issue is the current version of the PRD from now on. The PRD file stays as a record of what was published.
- Tell the user to commit and push, so the links in the issues work. Name only the files under `docs/ideas/<idea-name>/` and `docs/adr/`, and `CONTEXT.md`, that `git status` shows as changed or untracked. If everything is committed but not pushed, just say to push.
- Give the next command:

```
/prd-to-issues #<PRD number>
```
