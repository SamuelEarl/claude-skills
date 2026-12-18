# PRD File Template

The PRD file is `docs/ideas/<idea-name>/PRD_<IDEA_NAME>.md`. `/ideas-to-prd` writes it and publishes it as a GitHub issue.

- **Title of the issue:** the H1.
- **Body of the issue:** everything after the `Published:` line and before `## Later-idea issues`.
- **`Published:`** is `Not published`, `#42`, or `#42 (update pending)` when the file has changes that aren't on GitHub yet.

Every PRD section is required unless it is marked optional. If a section has nothing to say, write `None`.

## Template

```md
# <Feature title>

Published: Not published

## Problem Statement

<The problem the user is facing, from the user's perspective.>

## Solution

<The solution, from the user's perspective.>

## User Stories

1. As an <actor>, I want <a feature>, so that <benefit>

## Implementation Decisions

- <Modules to build or change, and their interfaces>
- <Architecture, schema changes, API contracts, specific interactions>

### Layers and stub seams

Built top-down, UI first, in the order UI → API → DB. Layers: <the layers this feature touches>

| The UI needs | Stub (what is faked) | Made real by |
|---|---|---|
| Member list | Three dummy members, one per role | API slice: list members |

## Testing Decisions

- <Test seams, and which modules are tested>
- <How each layer is tested: UI slices against the stub, API and DB slices where they replace it>
- <Similar tests already in the codebase>

## Out of Scope

- <What this PRD will not do>
- <Each later idea from IDEAS.md, marked "Later idea">

## Further Notes

<Optional. Anything else a reader needs. If the user published with undecided points, list them here under "Not decided yet:".>

## Source

- Idea: [IDEAS.md](https://github.com/<owner>/<repo>/blob/<default-branch>/docs/ideas/<idea-name>/IDEAS.md)
- ADRs: <links to every ADR that touches this feature, or "None">
- Audit findings: <links. Leave this line out if the idea didn't come from an audit>
- This issue's original text was replaced by the PRD and is in its edit history. <Leave this line out for a new issue>

## Later-idea issues

Not part of the PRD issue. Each one below becomes its own backlog issue. Delete a section if you don't want an issue for it.

### <Title of the later idea>

<What the idea is, in the glossary's terms.>

Why later: <reason>

Came up while planning #<PRD>. See "Later ideas" in [IDEAS.md](https://github.com/<owner>/<repo>/blob/<default-branch>/docs/ideas/<idea-name>/IDEAS.md).

Start with `/ideas-interview` and this issue's number.
```

## Rules

- **User stories:** a long, numbered list that covers every part of the feature, including error cases, permissions and empty states. Group a long list under `###` subheadings, and keep the numbering going across them.
- **Good tests** check what a user or caller can observe, not how the code does it.
- **No code paths or code snippets**: they go out of date quickly. The exception is a snippet from a prototype that says something more precisely than prose can (a state machine, a schema, a type shape). Keep only the parts that encode the decision, and say it came from a prototype. Links to documents, such as `IDEAS.md` and ADRs, are fine.
- **Don't change the `Idea:` link.** A later run uses it to find this PRD and its later-idea issues.
- **Later-idea issues:** each section's heading becomes the issue's title, and the text below it becomes the body.
- **Keep `#<PRD>` as it is.** `/ideas-to-prd` fills in the number when it publishes.
- If there are no later ideas to publish, write `None` under `## Later-idea issues`.
