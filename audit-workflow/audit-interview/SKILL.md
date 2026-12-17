---
name: audit-interview
description: Interview the user about an audit they want to run, then write docs/audits/<audit-name>/AUDIT_PLAN.md for /perform-audit. Accepts an optional draft file with rough audit ideas. Use when the user wants to plan an audit (code, architecture, security, accessibility, platform comparison) or start the audit workflow.
argument-hint: "[path/to/AUDIT_DRAFT.md]"
disable-model-invocation: true
---

# Audit Interview

Turn the user's audit idea into an `AUDIT_PLAN.md` that `/perform-audit` can run one area at a time. This skill plans the audit. It does not perform it, change code, create GitHub issues or commit.

## 1. Get the idea

- If the user passed a draft file, read it. Otherwise ask: "What do you want to audit, and why now? Give me as much detail as you can."
- Propose an audit name in kebab-case (e.g. `platform-audit`) and confirm it. The audit's folder is `docs/audits/<audit-name>/`.
- If `AUDIT_PLAN.md` already exists there, ask whether to revise it or pick a new name.

## 2. Explore before asking

Read what already answers questions, so you don't ask them:

- `CONTEXT.md` (or `CONTEXT_MAP.md` and the context files it points to) for domain terms
- `docs/adr/` for decisions the audit must respect or may challenge
- The code, READMEs and TODO notes in the area being audited
- Other audits in `docs/audits/`, and open GitHub issues that overlap this audit (`gh issue list --search "<keywords>"`)

## 3. Start the plan file early

Once the name is settled, create `docs/audits/<audit-name>/AUDIT_PLAN.md` from [AUDIT_PLAN_FORMAT.md](AUDIT_PLAN_FORMAT.md) with `Status: Draft`. Update it after each decision, so nothing is lost if the conversation is compacted. Add each decision to the Interview log, with the alternatives the user rejected.

## 4. Interview

Interview me relentlessly about every aspect of this audit until we reach a shared understanding. Ask one question at a time and wait for the answer. Give your recommended answer with every question. If the code can answer a question, explore the code instead of asking.

Cover every section of the plan format:

- [ ] Goal: what decision or outcome the audit should support
- [ ] Scope and out of scope, including links to related audits
- [ ] Areas: propose a split where each area fits in one fresh context window. Prefer a split where each area can get its verdicts on its own (by topic, not by comparison project). Give each area a finding-ID prefix (e.g. `SEC`) and a findings file name.
- [ ] Compare against (optional): other projects or standards (e.g. OWASP ASVS, WCAG). Pin each one: a release tag and commit SHA, or a standard's version and level.
- [ ] Evidence standard: what makes a finding done (e.g. `file:line` citations, permalinks at the pinned SHA, doc sections, scratch builds or runs only when sources don't settle it)
- [ ] Verdicts: offer the default list in the format file and ask whether this audit needs different ones
- [ ] Severity or priority scale: the default, or buckets that fit this audit (e.g. "must-have for launch")
- [ ] Fixed constraints that no verdict may challenge, and what is open to challenge
- [ ] Decisions the user owns, and the questions the audit should answer with options and a recommendation
- [ ] Method: sources to read, things to install or run, where scratch work lives (a folder outside the repo that won't be cleared), network access needed
- [ ] Deliverables beyond the findings (e.g. a ledger, a checklist file, measurements)
- [ ] Overlapping open issues and how findings affect them

Challenge vague words and propose a precise term. If the user settles a **domain** term (not an audit-process term), update `CONTEXT.md` right away using [CONTEXT_FORMAT.md](CONTEXT_FORMAT.md). Do not write ADRs: decisions about how the audit runs belong in the plan.

## 5. Finish the plan

When the user says the interview is done:

1. Check the plan against the format file. Every required section is filled, every area has an ID prefix and a findings file, and the area checklist is unticked.
2. Set `Status: Ready`.
3. Show the user a short summary: the areas in order, what they compare against, and anything still open.
4. Tell the user the next step:

```
/perform-audit docs/audits/<audit-name>/AUDIT_PLAN.md
```

`/perform-audit` runs one area per session and picks the next unticked area by itself, so the user can clear context between runs.
