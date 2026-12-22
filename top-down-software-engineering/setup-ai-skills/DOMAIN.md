# Domain docs

How the engineering skills should read this repo's domain documentation.

## Before exploring, read these

- `CONTEXT.md` at the repo root, or
- `CONTEXT_MAP.md` at the repo root if it exists. It points at one `CONTEXT.md` per context. Read each one relevant to the topic.
- `records/adr/`: read ADRs that touch the area you're about to work in. In multi-context repos, also check `src/<context>/records/adr/` for context-scoped decisions.

If any of these files don't exist, proceed silently. Don't flag their absence and don't suggest creating them upfront. The producer skill (`/ideas-interview`) creates them when terms or decisions get resolved.

## File structure

Single-context repo (most repos):

```
/
├── CONTEXT.md
├── records/adr/
│   ├── 0001_EVENT_SOURCED_ORDERS.md
│   └── 0002_POSTGRES_FOR_WRITE_MODEL.md
└── src/
```

Multi-context repo (presence of `CONTEXT_MAP.md` at the root):

```
/
├── CONTEXT_MAP.md
├── records/adr/                          ← system-wide decisions
└── src/
    ├── ordering/
    │   ├── CONTEXT.md
    │   └── records/adr/                  ← context-specific decisions
    └── billing/
        ├── CONTEXT.md
        └── records/adr/
```

## Use the glossary's vocabulary

When naming a domain concept in output (an issue title, a refactor proposal, a hypothesis, a test name), use the term as defined in `CONTEXT.md`. Don't drift to synonyms the glossary explicitly avoids.

If the concept you need isn't in the glossary, either you're inventing language the project doesn't use (reconsider) or there's a real gap (note it for `/ideas-interview`).

## Flag ADR conflicts

If your output contradicts an existing ADR, surface it rather than silently overriding:

> _Contradicts ADR-0007 (event-sourced orders), but worth reopening because…_
