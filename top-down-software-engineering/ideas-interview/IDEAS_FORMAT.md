# IDEAS.md Format

One `IDEAS.md` covers **one feature that becomes one PRD**. It lives at `records/ideas/<idea-name>/IDEAS.md`, next to the `IDEAS_DRAFT.md` it came from. `/ideas-interview` writes it, `/ideas-to-prd` turns it into a PRD, and `/prd-to-issues` reads its stub seams.

Ideas that are not part of the feature go to `IDEAS_OUT_OF_SCOPE.md` in the same folder. Its format is at the end of this file.

Every section is required. If a section has nothing to say, write `None`. In a `Draft`, a section nobody has discussed yet is only its heading.

## Template

```md
# <Feature title>

Status: Draft | Ready
Created: <date>
Source: records/ideas/<idea-name>/IDEAS_DRAFT.md
Draft read: <git hash of the draft as last read>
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
| Member list | Three dummy members, one per role | API issue: list members |

## Implementation decisions

- <modules, interfaces, schema, API contracts, interactions>
- <a prototype snippet, trimmed to the parts that encode the decision, marked "From a prototype">

## Testing decisions

- Test seams: <where the feature is tested, at the highest seam possible, existing seams first>
- <how each layer is tested, and similar tests already in the codebase>

## Out of scope

See [IDEAS_OUT_OF_SCOPE.md](IDEAS_OUT_OF_SCOPE.md). <Or `None` when nothing is out of scope.>

## Open questions

- <question still to settle>

## ADRs

- [0003: <title>](../../adr/<file>)

## Interview log

1. **<Decision>.** <What was decided and why.>
   *Rejected:* <alternatives, or None>
```

## Rules

- **`(unconfirmed)` marks a statement taken from the draft that the user hasn't confirmed yet.** Put it at the end of the line. Remove it when the user confirms or changes the statement. A statement without the mark counts as confirmed. Ideas in `IDEAS_OUT_OF_SCOPE.md` don't get the mark.
- **`Status: Ready` means** there are no `(unconfirmed)` marks, Open questions is `None`, and every section is filled in. Anything else is a `Draft`.
- **`Source:`** is the draft file's path.
- **`Draft read:`** is the git hash of the draft as `/ideas-interview` last read it, from `git hash-object -w`. The next run compares the draft against it to find what changed.
- **Out of scope** means anything that is not part of this feature: other features from the draft, ideas worth doing later, and things the feature will never do. They all go to `IDEAS_OUT_OF_SCOPE.md`, each marked `Kind: Later` or `Kind: Won't do`.
- **The Interview log is only added to.** If a decision changes, add a new entry that names the one it replaces, and update the section it affects.
- **Use the glossary's terms** from `CONTEXT.md`. No file paths in the decisions; they go out of date quickly.

## IDEAS_OUT_OF_SCOPE.md

Created only when something is out of scope. `/ideas-interview` adds to it during the interview, and `/ideas-to-prd` copies each idea's title into the PRD's "Out of Scope" section.

```md
# Out of scope: <Feature title>

Ideas that are not part of [IDEAS.md](IDEAS.md). To work on a `Later` idea, copy it into its own `records/ideas/<new-idea-name>/IDEAS_DRAFT.md` and run `/ideas-interview` on that file. `Won't do` ideas are never built.

## <Idea title>

<What the idea is, in the draft's or the user's words.>

Kind: <Later | Won't do>
Why out of scope: <e.g. "needs members first", "we will never charge per seat">
```
