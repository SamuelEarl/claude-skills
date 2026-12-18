# IDEAS.md Format

One `IDEAS.md` covers **one feature that becomes one PRD**. It lives at `docs/ideas/<idea-name>/IDEAS.md`. `/ideas-interview` writes it, `/ideas-to-prd` turns it into a PRD, and `/prd-to-issues` reads its stub seams.

Every section is required. If a section has nothing to say, write `None`. In a `Draft`, a section nobody has discussed yet is only its heading.

## Template

```md
# <Feature title>

Status: Draft | Ready
Created: <date>
Source: <None | path to the draft file | #57>
PRD: <None | #42>

## Problem

<The problem, from the user's perspective, and why it matters now.>

## Users

- **<Actor>**: <what they need from this feature>

## Solution

<What the feature does, from the user's perspective.>

## UI and flows

### <Screen or flow>

- What the user sees: <...>
- States: <empty, loading, error, success, and any others that apply>
- Steps: <what the user does and what happens>
- Rules: <optional. Who can do what, and any limits>

## Layers and stub seams

Built top-down: UI, then API, then DB. List only the layers this feature touches.

Layers: <e.g. UI, API, DB>

| The UI needs | Stub (what is faked) | Made real by |
|---|---|---|
| Member list | Three dummy members, one per role | API slice: list members |

## Implementation decisions

- <modules, interfaces, schema, API contracts, interactions>
- <a prototype snippet, trimmed to the parts that encode the decision, marked "From a prototype">

## Testing decisions

- Test seams: <where the feature is tested, at the highest seam possible, existing seams first>
- <how each layer is tested, and similar tests already in the codebase>

## Out of scope

- <what this feature will not do, and won't become a later idea>

## Later ideas

Related ideas that get their own interview later. `/ideas-to-prd` creates a backlog issue for each one and fills in the Issue column.

| Idea | What it is | Why later | Issue |
|---|---|---|---|
| Billing | Owners pay per member | Needs members first | |

## Open questions

- <question still to settle>

## ADRs

- [0003: <title>](../../adr/<file>)

## Interview log

1. **<Decision>.** <What was decided and why.>
   *Rejected:* <alternatives, or None>
```

## Rules

- **`(unconfirmed)` marks a statement taken from a draft or issue that the user hasn't confirmed yet.** Put it at the end of the line. Remove it when the user confirms or changes the statement. A statement without the mark counts as confirmed. Later ideas don't get the mark.
- **`Status: Ready` means** there are no `(unconfirmed)` marks, Open questions is `None`, and every section is filled in. Anything else is a `Draft`.
- **`Source:`** is the draft file's path, the issue number, or `None` when the idea came from the conversation. The issue named here becomes the PRD.
- **Issue column of Later ideas:** empty until handled, then `#<n>`, or `None: <reason>` when the user doesn't want an issue (e.g. `None: too vague to track`). An idea that already has an issue gets its number straight away.
- **Out of scope or Later idea?** If someone should come back to it, it's a later idea. If the answer is "we won't do that", it's out of scope.
- **The Interview log is only added to.** If a decision changes, add a new entry that names the one it replaces, and update the section it affects.
- **Use the glossary's terms** from `CONTEXT.md`. No file paths in the decisions; they go out of date quickly.
