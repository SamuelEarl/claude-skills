# Work Issue Template

The body of each work issue. Use the glossary's terms. Link findings as `https://github.com/<owner>/<repo>/blob/<default-branch>/<findings file>#<id>`.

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

Leave out `## Notes` when it would be empty.
