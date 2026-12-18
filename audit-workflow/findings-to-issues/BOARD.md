# Project Board Commands

Tested with gh 2.102.1. If gh rejects a flag used here (e.g. `--parent` or `--blocked-by`), tell the user to upgrade gh; don't work around it.

## Get the repo

```bash
REPO_DATA=$(gh repo view --json owner,name,defaultBranchRef,isInOrganization)
OWNER=$(echo "$REPO_DATA" | jq -r '.owner.login')
REPO=$(echo "$REPO_DATA" | jq -r '.name')
DEFAULT_BRANCH=$(echo "$REPO_DATA" | jq -r '.defaultBranchRef.name')
OWNER_TYPE=$(echo "$REPO_DATA" | jq -r 'if .isInOrganization then "organization" else "user" end')
```

If `gh repo view` fails, the repo has no GitHub remote. Stop and tell the user.

## Get the board configuration

Read `docs/agents/ISSUE_TRACKER.md` and extract:

- `PROJECT_NUMBER`: from the `## Project board` section, e.g. `(#42)`
- From the `## Label to column mapping` table, the Status option IDs on these rows:
  - `AGENT_OPTION_ID`: `status:ready-for-agent`
  - `HUMAN_OPTION_ID`: `status:ready-for-human`
  - `IN_PROGRESS_OPTION_ID`: `status:in-progress`
  - `BACKLOG_OPTION_ID`: `status:needs-triage`

If any option ID is empty, `/setup-ai-skills` did not finish. Stop and tell the user to re-run it.

Then fetch the project node ID and the Status field ID (these are not cached):

```bash
PROJECT_DATA=$(gh api graphql -f query='
  query($owner: String!, $number: Int!) {
    user(login: $owner) {
      projectV2(number: $number) {
        id
        fields(first: 20) {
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

If `OWNER_TYPE` is `organization`, replace `user` with `organization` in the query. The `jq` paths work for both.

## Create an issue as a sub-issue

```bash
gh issue create --title "<title>" --body-file <body file> \
  --label "<category label>,<status label>" \
  --parent <tracking-issue-number> \
  --blocked-by <n>[,<n>...]
```

- `--parent` links the new issue to the tracking issue as it is created. Don't list children in the tracking issue's body.
- `--blocked-by` records GitHub issue dependencies, so the board shows a "Blocked" icon. Leave it out when nothing blocks the issue. Keep the `## Blocked by` section in the body too. To add one later: `gh issue edit <n> --add-blocked-by <m>`.
- To link an issue that already exists: `gh issue edit <tracking-issue-number> --add-sub-issue <n>[,<n>...]`.
- To list the tracking issue's sub-issues and progress: `gh issue view <tracking-issue-number> --json state,subIssues,subIssuesSummary`.
- To update the tracking issue's body (Areas line, Deferred list): `gh issue edit <tracking-issue-number> --body-file <body file>`.
- Limits: 100 sub-issues per parent, 8 levels of nesting, and a sub-issue must have the same owner as its parent.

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

## Show audit progress on the board

The project's optional "Parent issue" and "Sub-issue progress" fields group items by tracking issue and show how many sub-issues are done. They are hidden by default. Tell the user they can turn them on once, in the project's table view, under the field menu's hidden fields. This is done in the GitHub UI; don't try to do it from the CLI.
