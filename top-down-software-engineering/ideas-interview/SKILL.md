---
name: ideas-interview
description: Interview the user about one feature idea and write every decision to docs/ideas/<idea-name>/IDEAS.md for /ideas-to-prd. Accepts an idea as text, a draft file, an existing IDEAS.md, or a GitHub issue. Use when the user wants to plan a feature, work through a rough idea, or start the top-down workflow.
argument-hint: "[your idea | path/to/IDEAS_DRAFT.md | path/to/IDEAS.md | issue number or link]"
disable-model-invocation: true
---

# Ideas Interview

Turn one feature idea into an `IDEAS.md` that `/ideas-to-prd` can turn into a PRD without asking any design questions. The file uses the format in [IDEAS_FORMAT.md](IDEAS_FORMAT.md). One `IDEAS.md` becomes one PRD.

**Ask one question at a time, in every step**, and wait for the answer. Give your recommended answer and the reason with each question.

This skill only writes `IDEAS.md`, `CONTEXT.md` and ADRs. Never change project code, create or edit GitHub issues, or commit.

## 1. Get the idea

### No input

Print this, then stop and wait. Do nothing else first: don't explore the repo, look for drafts, or use the earlier conversation.

> What would you like to work on? Give me one of these:
>
> - **An idea**, in your own words, with as much detail as you can
> - **A draft file**, e.g. `IDEAS_DRAFT.md`
> - **An existing `IDEAS.md`**, to carry on with it
> - **A GitHub issue** number or link

Handle the reply as if it had been the argument.

### An idea as text, or a draft file

Treat the text or the file's contents as the draft. Never edit the draft file.

### An issue number or link

Read the issue with `gh issue view <n> --json number,title,body,comments,labels,state,parent`.

- **An `IDEAS.md` already has `Source: #<n>` or `PRD: #<n>`** (check `docs/ideas/*/IDEAS.md`): handle it as an existing `IDEAS.md`, below.
- **Labelled `category:prd`:** stop. It is already a PRD. The next step is `/prd-to-issues`.
- **Labelled `category:audit`:** stop. It tracks a whole audit. Ask for one of its `category:enhancement` sub-issues instead.
- **Closed, has `## Layer` or `## What to change` in its body, or is `status:in-progress` or `status:in-review`:** stop. It is finished or already a work issue. Tell the user which, and suggest `/implement` if it is ready to build.
- **Anything else:** its title, body and comments are the draft. If it links to audit findings, also read those findings, their decision notes and their ADRs from `docs/audits/` and `docs/adr/`.

Tell the user that this issue will become the PRD: `/ideas-to-prd` will replace its text and keep its number.

### An existing `IDEAS.md`

If its `PRD:` line has a number, check that issue first: `gh issue view <PRD> --json state,labels,subIssuesSummary`. If it is closed, has sub-issues, or is labelled `status:in-progress`, the PRD is already being built. Stop, and suggest a new idea for the change.

Otherwise:

- **`Status: Draft`:** read the whole file, say in two or three lines what is settled and what is left. Then, before you ask anything:
  1. Explore the repo (step 2, "Explore before asking").
  2. Recheck the sections that are already filled in for anything missing, such as a screen, a state or a step. Add each gap to "Open questions".
  3. Add settled terms that are missing from `CONTEXT.md`.

  Carry on at step 4 with the first open item.
- **`Status: Ready`:** ask whether to reopen it. If yes, set it back to `Draft`, ask what should change, and carry on as for a `Draft`. If no, give the next command from step 5.

## 2. Pick one feature and explore

1. **One feature only.** If the draft holds several features, list them and ask which one to work on now, with a recommendation. The rest go under "Later ideas". If B needs A but A works without B, B is a later idea. Two things belong together only if neither is useful without the other. Record the choice in the Interview log once the file exists.
2. **Explore before asking**, so you don't ask what the repo already answers:
   - `CONTEXT.md` (or `CONTEXT_MAP.md` and the context files it points to) for domain terms
   - `docs/adr/`, and any `docs/adr/` folder inside a context, for decisions this feature must respect or may challenge
   - The code, existing screens and tests in the area this feature touches
   - Other ideas in `docs/ideas/`, and open GitHub issues that overlap (`gh issue list --search "<keywords>"`)
3. If another idea or issue already covers this feature, show it to the user and ask how to proceed.

## 3. Create the file early

1. Propose a kebab-case name (e.g. `team-members`) and confirm it. The file is `docs/ideas/<idea-name>/IDEAS.md`. If it already exists, ask whether to resume it or pick a new name.
2. Create it from [IDEAS_FORMAT.md](IDEAS_FORMAT.md) with `Status: Draft`. Fill in `Source:` and leave `PRD: None`.
3. Copy every statement the draft makes about this feature into the section it belongs to, each marked `(unconfirmed)`. Keep the draft's wording, even where it conflicts with the glossary; settle that in the interview. If a statement fits several sections, put it in the earliest one.
4. Fill in "Open questions" with:
   - the draft's own questions
   - decisions the draft leaves out that would block the work
   - conflicts with the glossary, an ADR or the code
5. Put the other features under "Later ideas". Don't mark them `(unconfirmed)`; you confirm them at the end of the interview.

A section with nothing in it yet is only its heading. `None` means the user confirmed there is nothing to say.

## 4. Interview

Interview me relentlessly about every aspect of this feature until we reach a shared understanding. Walk down each branch of the design tree and settle decisions in the order they depend on each other.

- **Confirm every `(unconfirmed)` statement**, even the clear ones. Closely related statements may be confirmed in one question, as long as you list each one. A clear statement needs only a quick check; a vague or risky one needs a real question.
- **One checklist item can be one question** when its parts belong together.
- **If the code can answer a question, explore the code instead.**
- **Update `IDEAS.md` after every answer, before asking the next question**, so nothing is lost if the session stops. Update the section, remove the `(unconfirmed)` mark, and add each decision to the Interview log with the options the user rejected.

Cover every section of the format in the order below, not the order of the file. Within each item, settle its `(unconfirmed)` statements, open questions and empty sections before moving on. Remove an open question once it is answered, and add new ones as they come up.

- [ ] **Problem and users:** who has the problem, and why it matters now
- [ ] **Solution:** what the feature does for them
- [ ] **UI and flows, before any backend detail:** what the user sees, every state, every step, and the rules (who can do what, and any limits)
- [ ] **Layers and stub seams:** see below
- [ ] **Implementation decisions:** modules, interfaces, schema, API contracts, permissions, failure handling
- [ ] **Testing decisions:** the seams the feature is tested at. Prefer existing seams, and the highest one possible. The fewer, the better; one is ideal.
- [ ] **Out of scope and later ideas:** for each later idea, what it is and why it waits. Confirm the ones already listed, and ask whether each should become a backlog issue.

### UI first, then stub seams

Features are built top-down, as ordered layer slices: **UI → API → DB**. The UI is built first against a stub that returns dummy data, so there is something to demo before any backend exists.

For each thing the UI depends on, settle the stub seam: "This screen needs the member list. What dummy data does the UI slice stand on until the API slice makes it real?" Record what is faked and which later slice makes it real. List only the layers the feature touches.

### Challenge the idea

- **Against the glossary.** When a term conflicts with `CONTEXT.md`, say so: "Your glossary defines 'cancellation' as X, but you seem to mean Y. Which is it?"
- **Vague words.** Propose a precise term: "You're saying 'account'. Do you mean the Customer or the User?"
- **With concrete scenarios.** Invent specific cases that test the edges: "An owner removes themselves and they're the only owner. What happens?"
- **Against the code.** When the user says how something works, check it. "Your code cancels entire Orders, but you just said partial cancellation is possible. Which is right?"

### Capture prototype snippets

When the user sketches something concrete (a state machine, a schema, a type shape), put it under "Implementation decisions" with the decision it encodes, marked "From a prototype". Trim it to the parts that encode the decision.

### Update `CONTEXT.md` as terms are settled

When a domain term is settled, update `CONTEXT.md` right away, using [CONTEXT_FORMAT.md](CONTEXT_FORMAT.md). Create the file when the first term is settled. It is a glossary and nothing else: no implementation details, no decisions.

### Offer ADRs sparingly

Offer one only when the decision is **hard to reverse**, **surprising without context**, and **the result of a real trade-off**. If any of these is missing, the Interview log is enough. Use [ADR_FORMAT.md](ADR_FORMAT.md), with `Source: docs/ideas/<idea-name>/IDEAS.md`, and link it under "ADRs".

## 5. Finish

When you run out of questions, or the user says the interview is done:

1. Check the file against [IDEAS_FORMAT.md](IDEAS_FORMAT.md). Every section is filled in or says `None`, no `(unconfirmed)` marks are left, and "Open questions" is `None`.
2. If something is still open, list it and ask whether to settle it now or leave the file as a `Draft`. Don't mark it `Ready` with anything open. For a draft, tell the user how to resume: `/ideas-interview docs/ideas/<idea-name>/IDEAS.md`.
3. Otherwise set `Status: Ready` and give a short summary: what the feature does, its layers and stubs, and the later ideas.
4. Tell the user to commit and push `docs/ideas/<idea-name>/`, `CONTEXT.md` and any new ADRs, because the PRD will link to them. Then give the next command:

```
/ideas-to-prd docs/ideas/<idea-name>/IDEAS.md
```

Everything is in the file, so the user can start a fresh session for it.
