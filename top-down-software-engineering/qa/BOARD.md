# Project Board Commands

Tested with gh 2.102.1. If gh rejects a flag used here (e.g. `--parent` or `--blocked-by`), tell the user to upgrade gh; don't work around it.

"Parent issue" below means whichever issue the work hangs from: a PRD (`category:prd`) or an audit tracking issue (`category:audit`).

Shell variables don't last from one command to the next. Set the ones you need again in the same command, or paste in their values.

## Get the repo

```bash
REPO_DATA=$(gh repo view --json owner,name,defaultBranchRef,isInOrganization)
OWNER=$(echo "$REPO_DATA" | jq -r '.owner.login')
REPO=$(echo "$REPO_DATA" | jq -r '.name')
DEFAULT_BRANCH=$(echo "$REPO_DATA" | jq -r '.defaultBranchRef.name')
OWNER_TYPE=$(echo "$REPO_DATA" | jq -r 'if .isInOrganization then "organization" else "user" end')
```

If `gh repo view` fails, the repo has no GitHub remote or gh can't reach it. Stop and show the user the error.

## Get the board configuration

Read `records/agents/ISSUE_TRACKER.md` and extract:

- `PROJECT_NUMBER`: from the `## Project board` section, e.g. `(#42)`
- From the `## Label to column mapping` table, the Status option ID of each status label you will use:

| Name used in these skills | Row in the table | Usual column |
|---|---|---|
| `BACKLOG_OPTION_ID` | `status:needs-triage` | Backlog |
| `READY_OPTION_ID` | `status:ready-to-create-issues` | Ready |
| `AGENT_OPTION_ID` | `status:ready-for-agent` | Ready |
| `HUMAN_OPTION_ID` | `status:ready-for-human` | Ready |
| `IN_PROGRESS_OPTION_ID` | `status:in-progress` | In progress |
| `IN_REVIEW_OPTION_ID` | `status:in-review` | In review |
| `COMPLETE_OPTION_ID` | `status:complete` | Done |

If an option ID you need is empty, `/setup-ai-skills` did not finish. Stop and tell the user to re-run it.

Then fetch the project node ID and the Status field ID (these are not cached). `OWNER_TYPE` makes the query work for both users and organizations:

```bash
PROJECT_DATA=$(gh api graphql -f query='
  query($owner: String!, $number: Int!) {
    '"$OWNER_TYPE"'(login: $owner) {
      projectV2(number: $number) {
        id
        fields(first: 50) {
          nodes {
            ... on ProjectV2SingleSelectField { id name }
          }
        }
      }
    }
  }
' -f owner="$OWNER" -F number="$PROJECT_NUMBER")
PROJECT_ID=$(echo "$PROJECT_DATA" | jq -r '.data[].projectV2.id')
FIELD_ID=$(echo "$PROJECT_DATA" | jq -r '.data[].projectV2.fields.nodes[] | select(.name=="Status") | .id')
```

If `PROJECT_ID` or `FIELD_ID` is empty or `null`, stop and tell the user.

## Check labels

```bash
gh label list --limit 200 --json name --jq '.[].name'
```

Without `--limit`, gh returns only 30 labels. Check every label you will use before creating or changing anything. If one is missing, stop and print its `gh label create` command, with the color (without the `#`) and description from the labels tables in `records/agents/KANBAN_BOARD.md`:

```bash
gh label create "<name>" --color "<hex without #>" --description "<description>"
```

## Create an issue as a sub-issue

```bash
gh issue create --title "<title>" --body-file <body file> \
  --label "<category label>,<status label>" \
  --parent <parent-issue-number> \
  --blocked-by <n>[,<n>...]
```

- `--parent` links the new issue to the parent issue as it is created. Don't list children in the parent issue's body. Leave it out for an issue that has no parent.
- `--blocked-by` records GitHub issue dependencies, so the board shows a "Blocked" icon. Leave it out when nothing blocks the issue. Keep the `## Blocked by` section in the body too. To add one later: `gh issue edit <n> --add-blocked-by <m>`.
- To link an issue that already exists: `gh issue edit <parent-issue-number> --add-sub-issue <n>[,<n>...]`.
- To list the parent issue's sub-issues and progress: `gh issue view <parent-issue-number> --json state,subIssues,subIssuesSummary`. The sub-issues are in `.subIssues.nodes[]`, each with a number, title and state.
- To update an issue's body: `gh issue edit <n> --body-file <body file>`. This replaces the whole body, so start from the current one (`gh issue view <n> --json body --jq .body`).
- Limits: 100 sub-issues per parent, 8 levels of nesting, one parent per issue, and a sub-issue must have the same owner as its parent.

## Move an issue to a column

```bash
ITEM_ID=$(gh project item-add "$PROJECT_NUMBER" --owner "$OWNER" \
  --url "https://github.com/$OWNER/$REPO/issues/<issue-number>" --format json --jq '.id')
if [ -z "$ITEM_ID" ]; then echo "Failed to add issue #<issue-number> to the project board"; exit 1; fi
gh project item-edit --id "$ITEM_ID" --project-id "$PROJECT_ID" --field-id "$FIELD_ID" --single-select-option-id "<option ID for the status label>"
```

- The Status field is single-select, so `--text` does not work. Use `--single-select-option-id`.
- `gh project item-add` adds the issue if it isn't on the board yet and returns its item ID either way. Don't use `gh project item-list`, which only returns 30 items.
- If `ITEM_ID` is empty, stop and tell the user. Don't carry on silently.

## Check an issue's column and blockers

Use this on a re-run, to find what an earlier run left unfinished:

```bash
gh issue view <n> --json state,labels,blockedBy,projectItems --jq '{
  state,
  labels: [.labels[].name],
  blockedBy: [.blockedBy.nodes[] | {number, state}],
  column: ([.projectItems[] | select(.title == "<project title>") | .status.name] | first)
}'
```

The project title is in the `## Project board` section of `records/agents/ISSUE_TRACKER.md`, next to the number. An empty `column` means the issue isn't on the board, or is on it with no column.

Compare `column` with the column of the issue's status label in the `## Label to column mapping` table. Move the issue only if they differ.

## Change an issue's status

An issue has one `status:*` label at a time, and its column follows that label. Change both together:

1. Read its current labels: `gh issue view <n> --json labels --jq '.labels[].name'`
2. Swap the label: `gh issue edit <n> --remove-label "<current status label>" --add-label "<new status label>"`. If it has several status labels, remove them all. If it has none, leave out `--remove-label`.
3. Move it to the new label's column ("Move an issue to a column").

## Show progress on the board

The project's optional "Parent issue" and "Sub-issue progress" fields group items by parent issue and show how many sub-issues are done. They are hidden by default. Tell the user they can turn them on once, in the project's table view, under the field menu's hidden fields. This is done in the GitHub UI; don't try to do it from the CLI.
