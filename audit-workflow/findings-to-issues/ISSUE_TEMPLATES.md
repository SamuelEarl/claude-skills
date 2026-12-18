# Issue Templates

Use the glossary's terms. Link findings as `https://github.com/<owner>/<repo>/blob/<default-branch>/<findings file>#<id>`.

## Work issue

```md
## Parent

#<tracking issue>

## Findings

- [SEC-001: <title>](<link to the findings file>#sec-001) (<severity or bucket>)

## Decisions

- <ADR links, or "None">

## What to change

<The observable change, in the glossary's terms. No file paths or code snippets; the findings hold the evidence.>

## Notes

<Optional: what waits for which unaudited area, old behavior kept until then and any bug it leaves open, the bucket and AFK/HITL if in Backlog.>

## Acceptance criteria

- [ ] <criterion>

## Blocked by

- #<issue>, or "None - can start immediately"
```

## Needs PRD issue

```md
## Parent

#<tracking issue>

## Problem

<What's missing, in the glossary's terms. Bucket: <bucket>. Scope decided in review: <scope>.>

## Findings

- [ORD-013: <title>](<link>#ord-013)

Start with `/ideas-interview` and this issue's number.
```

Leave out `## Notes` when it would be empty.
