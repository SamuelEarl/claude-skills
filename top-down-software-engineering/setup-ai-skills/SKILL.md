---
name: setup-ai-skills
description: Sets up an `## Agent skills` block in AGENTS.md/CLAUDE.md and `records/agents/` so the engineering skills know this repo's issue tracker, labels, Kanban board layout, and domain doc structure. Run before using the AI-assisted software engineering workflow to create context about the issue tracker and domain docs.
disable-model-invocation: true
---

# Setup AI Skills

Set up the per-repo configuration the engineering skills need.

- **Issue tracker.** Where issues live (GitHub by default; local markdown is also supported).
- **Labels.** Category and status labels defined in `KANBAN_BOARD.md`.
- **Domain docs.** Where `CONTEXT.md` and ADRs live, and how skills should read them.

This is a prompt-driven skill, not a deterministic script. Explore, present what you found, confirm with the user, then write.

## Files

| File | Location | Purpose |
| ---- | -------- | ------- |
| `KANBAN_BOARD.md` | `records/agents/KANBAN_BOARD.md` | Human-editable label config — edit this to add, rename, or recolor labels |
| `ISSUE_TRACKER.md` | `records/agents/ISSUE_TRACKER.md` | Issue tracker config and the label-to-column mapping skills read at runtime |
| `DOMAIN.md` | `records/agents/DOMAIN.md` | Domain doc layout |

`KANBAN_BOARD.md` is the source of truth for labels. `ISSUE_TRACKER.md` is what skills read — it holds the GitHub-generated option IDs that `KANBAN_BOARD.md` cannot. If you edit `KANBAN_BOARD.md` after setup, re-run this skill to regenerate `ISSUE_TRACKER.md`.

## Process

### 1. Explore

Look at the repo to understand its starting state. Read whatever exists; don't assume.

- Check `git remote -v` and `.git/config`. Is this a GitHub repo, and which one?
- Check `AGENTS.md` and `CLAUDE.md` at the repo root. Does either exist? Is there already an `## Agent skills` section in either?
- `CONTEXT.md` and `CONTEXT_MAP.md` at the repo root.
- `records/adr/` and any `src/*/records/adr/` directories.
- `records/agents/`: does this skill's prior output already exist?
- `.scratch/`: does this indicate a local-markdown issue tracker is in use?
- Monorepo signals: a `pnpm-workspace.yaml`, a `workspaces` field in `package.json`, or a populated `packages/*` with its own `src/`. These are present only in a genuinely large multi-package repo; their absence means single-context, which is almost every repo.
- If the remote is GitHub, run `gh project list --owner <owner>` to check whether a project board already exists for this repo.
- `records/agents/KANBAN_BOARD.md`: does it exist? If not, copy the seed template from this skill folder to `records/agents/KANBAN_BOARD.md` and ask the user to review it before continuing.

### 2. Present findings and ask

Summarise what's present and what's missing. Then walk the user through the three decisions one at a time: present a section, get the user's answer, then move to the next. Don't present all three at once.

Assume the user does not know what these terms mean. Each section starts with a short explainer (what it is, why these skills need it, what changes if they pick differently). Then show the choices and the default.

Skip Section C if there is no monorepo. Skip Section D if the issue tracker isn't GitHub.

**Section A: Issue tracker**

> The "issue tracker" is where issues live for this repo. Skills like `ideas-to-prd`, `prd-to-issues`, `implement`, and `qa` read from and write to it. They need to know whether to call `gh issue create`, write a markdown file under `.scratch/`, or follow some other workflow you describe. Pick the place you actually track work for this repo.

Default: these skills were designed for GitHub. If a `git remote` points at GitHub, propose that. If it points at GitLab, propose GitLab. Otherwise, offer:

- **GitHub.** Issues live in the repo's GitHub Issues (uses the `gh` CLI).
- **GitLab.** Issues live in the repo's GitLab Issues (uses the [`glab`](https://gitlab.com/gitlab-org/cli) CLI).
- **Local markdown.** Issues live as files under `.scratch/<feature>/` in this repo (good for solo projects or repos without a remote).
- **Other** (Jira, Linear, etc.): ask the user to describe the workflow in one paragraph. The skill records it as freeform prose.

**Section B: Labels**

> `KANBAN_BOARD.md` defines two kinds of labels. Category labels (`category:*`) classify issues by type and don't change once assigned. Status labels (`status:*`) track state and determine which column an issue sits in on the board.

Show the user the labels found in `records/agents/KANBAN_BOARD.md` and ask them to confirm or edit the file before continuing. Don't proceed until the user is happy with the label definitions.

**Section C: Domain docs**

> Some skills (`ideas-interview`, `prd-to-issues`, `tdd`) read a `CONTEXT.md` file to learn the project's domain language, and `records/adr/` for past architectural decisions. They need to know whether the repo has one global context or multiple (e.g. a monorepo with separate frontend/backend contexts) so they look in the right place.

Confirm the layout:

- **Single-context.** One `CONTEXT.md` and `records/adr/` at the repo root. Most repos are this.
- **Multi-context.** `CONTEXT_MAP.md` at the root pointing to per-context `CONTEXT.md` files (typically a monorepo).

**Section D: GitHub project board** (GitHub issue tracker only)

> A GitHub project board gives you a Kanban view of your issues. Setting one up here links it to this repo so issues appear on the board automatically.

If the Explore step found an existing project board, ask whether to use it or create a new one.

Derive the columns from the unique values in the Column column of `records/agents/KANBAN_BOARD.md` (preserving order of first appearance). Show the derived list and ask the user to confirm or edit.

### 3. Confirm and edit

Show the user a draft of:

- The `## Agent skills` block to add to whichever of `CLAUDE.md` / `AGENTS.md` is being edited (see step 4 for selection rules).
- The contents of `records/agents/ISSUE_TRACKER.md` and `records/agents/DOMAIN.md`.

When GitHub is the issue tracker and Section D was answered, the draft of `ISSUE_TRACKER.md` should include a `## Project board` section with the confirmed title and columns. Leave the project number, URL, and Status option IDs as placeholders — they get filled in during step 5 after the project is created.

The `## Agent skills` block in CLAUDE.md/AGENTS.md should reference `KANBAN_BOARD.md` for labels:

```markdown
### Labels

Labels and column mappings are in `records/agents/KANBAN_BOARD.md`. Status labels (prefix `status:`) drive column placement; category labels (prefix `category:`) classify issues.
```

Let them edit before writing.

### 4. Write

**Pick the file to edit:**

- If `CLAUDE.md` exists, edit it.
- Else if `AGENTS.md` exists, edit it.
- If neither exists, ask the user which one to create; don't pick for them.

Never create `AGENTS.md` when `CLAUDE.md` already exists (or vice versa). Always edit the one that's already there.

If an `## Agent skills` block already exists in the chosen file, update its contents in place rather than appending a duplicate. Don't overwrite user edits to the surrounding sections.

The block:

```markdown
## Agent skills

### Issue tracker

[one-line summary of where issues are tracked]. See `records/agents/ISSUE_TRACKER.md`.

### Labels

Labels and column mappings are in `records/agents/KANBAN_BOARD.md`. Status labels (prefix `status:`) drive column placement; category labels (prefix `category:`) classify issues.

### Domain docs

[one-line summary of layout, "single-context" or "multi-context"]. See `records/agents/DOMAIN.md`.
```

Then write the docs files using the seed templates in this skill folder as a starting point:

- [ISSUE_TRACKER_GITHUB.md](./ISSUE_TRACKER_GITHUB.md): GitHub issue tracker
- [ISSUE_TRACKER_GITLAB.md](./ISSUE_TRACKER_GITLAB.md): GitLab issue tracker
- [ISSUE_TRACKER_LOCAL.md](./ISSUE_TRACKER_LOCAL.md): local-markdown issue tracker
- [DOMAIN.md](./DOMAIN.md): domain doc consumer rules and layout

For "other" issue trackers, write `records/agents/ISSUE_TRACKER.md` from scratch using the user's description.

### 5. Create the GitHub project board (GitHub only)

Skip this step if the issue tracker isn't GitHub.

**5a. Create labels**

List the repo's existing labels first:

```
gh label list --limit 200 --json name,color,description
```

Compare each label in `KANBAN_BOARD.md` with the list.

- **Missing:** create it:

  ```
  gh label create "<name>" --color "<hex without #>" --description "<description>"
  ```

- **Exists and matches** (same color, ignoring case and the `#`, and the same description): leave it alone.
- **Exists but differs:** don't edit it yet. Show the user a table of every differing label, with its current color and description next to the `KANBAN_BOARD.md` values. Ask which to keep for each one:
  - **Keep GitHub's:** change that row in `records/agents/KANBAN_BOARD.md` to match GitHub, and leave the label alone.
  - **Use KANBAN_BOARD.md's:** `gh label edit "<name>" --color "<hex without #>" --description "<description>"`

Never edit or delete labels that aren't in `KANBAN_BOARD.md`.

**5b. Create the project** (skip if the user chose an existing one)

```
gh project create --owner <owner> --title "<project-title>"
```

Note the project number from the output.

**5c. Link the repo**

```
gh project link <number> --owner <owner> --repo <owner>/<repo>
```

**5d. Set up the columns**

GitHub Projects v2 stores columns as options on the built-in Status single-select field. The default options are "Todo", "In Progress", and "Done"; replace them with the confirmed column list.

First, get the Status field's node ID:

```
gh api graphql -f query='
  query($owner: String!, $number: Int!) {
    user(login: $owner) {
      projectV2(number: $number) {
        fields(first: 20) {
          nodes {
            ... on ProjectV2SingleSelectField {
              id
              name
              options { id name }
            }
          }
        }
      }
    }
  }
' -f owner=<owner> -F number=<number>
```

If the owner is an org, replace `user` with `organization` in the query. Note the `id` of the `Status` field.

Replace all options in one call — GitHub has no `deleteProjectV2FieldOption` mutation. Instead, pass the full list of desired columns to `updateProjectV2Field`; it overwrites all existing options.

Build the inline mutation with the confirmed column names. Assign a `color` value from: `GRAY`, `BLUE`, `GREEN`, `YELLOW`, `ORANGE`, `RED`, `PINK`, `PURPLE`. Set `description` to `""` unless the user gave one. Do not include `id` — omitting it creates fresh options.

```
gh api graphql -f query='
  mutation {
    updateProjectV2Field(input: {
      fieldId: "<status-field-id>"
      singleSelectOptions: [
        {name: "Backlog",     color: GRAY,   description: ""}
        {name: "Ready",       color: BLUE,   description: ""}
        {name: "In progress", color: YELLOW, description: ""}
        {name: "In review",   color: ORANGE, description: ""}
        {name: "Done",        color: GREEN,  description: ""}
      ]
    }) {
      projectV2Field {
        ... on ProjectV2SingleSelectField {
          options { id name }
        }
      }
    }
  }
'
```

Replace the example options with the confirmed column list derived from the unique values in the Column column of `records/agents/KANBAN_BOARD.md` (preserving order of first appearance). The response's `options` array gives the GitHub-generated IDs for each column — use them in step 5e.

**5e. Update `records/agents/ISSUE_TRACKER.md`**

Fill in the `## Project board` section with the project number and URL from step 5b.

Then write the `## Label to column mapping` section. Build the table by joining the `status:*` rows from `KANBAN_BOARD.md` (which supply the label name and target column) with the option IDs returned by step 5d (which supply the GitHub-generated ID for each column). Skills read this table to move a card: look up the label just applied, find its column, use the option ID in the GraphQL mutation.

```
| Status label                  | Column      | Status option ID |
| ----------------------------- | ----------- | ---------------- |
| status:needs-triage           | Backlog     | <option-id>      |
| status:needs-info             | Backlog     | <option-id>      |
| status:ready-to-create-issues | Ready       | <option-id>      |
| status:ready-for-agent        | Ready       | <option-id>      |
| status:ready-for-human        | Ready       | <option-id>      |
| status:in-progress            | In progress | <option-id>      |
| status:in-review              | In review   | <option-id>      |
| status:no-action              | Done        | <option-id>      |
| status:complete               | Done        | <option-id>      |
```

The rows come from `KANBAN_BOARD.md`; only the option IDs are new. Multiple labels can share a column — they get the same option ID.

### 6. Done

Tell the user the setup is complete and which engineering skills will now read from these files. Mention they can edit `records/agents/*.md` directly later. Re-running this skill is only needed if they want to switch issue trackers or restart from scratch.
