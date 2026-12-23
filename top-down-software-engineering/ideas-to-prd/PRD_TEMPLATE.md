# PRD File Template

The PRD file is `records/ideas/<idea-name>/PRD_<IDEA_NAME>.md`. `/ideas-to-prd` writes it and publishes it as a GitHub issue.

- **Title of the issue:** the H1.
- **Body of the issue:** everything after the `Published:` line.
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
| Member list | Three dummy members, one per role | API issue: list members |

## Testing Decisions

- <Test seams, and which modules are tested>
- <How each layer is tested: UI issues against the stub, API and DB issues where they replace it>
- <Similar tests already in the codebase>

## Out of Scope

- <The title of each idea in IDEAS_OUT_OF_SCOPE.md, or "None">

## Further Notes

<Optional. Anything else a reader needs. If the user published with undecided points, list them here under "Not decided yet:".>

## Source

- Idea: [IDEAS.md](https://github.com/<owner>/<repo>/blob/<default-branch>/records/ideas/<idea-name>/IDEAS.md)
- ADRs: <links to every ADR that touches this feature, or "None">
- Out of scope: [IDEAS_OUT_OF_SCOPE.md](https://github.com/<owner>/<repo>/blob/<default-branch>/records/ideas/<idea-name>/IDEAS_OUT_OF_SCOPE.md) <Leave this line out if the file doesn't exist>
- Audit findings: <links. Leave this line out if the draft doesn't link to any>

```

## Rules

- **User stories:** a long, numbered list that covers every part of the feature, including error cases, permissions and empty states. Group a long list under `###` subheadings, and keep the numbering going across them.
- **Good tests** check what a user or caller can observe, not how the code does it.
- **No code paths or code snippets**: they go out of date quickly. The exception is a snippet from a prototype that says something more precisely than prose can (a state machine, a schema, a type shape). Keep only the parts that encode the decision, and say it came from a prototype. Links to documents, such as `IDEAS.md` and ADRs, are fine.
- **Don't change the `Idea:` link.** A later run uses it to find this PRD.
