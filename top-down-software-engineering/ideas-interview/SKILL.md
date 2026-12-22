---
name: ideas-interview
description: Interview the user about the feature in an IDEAS_DRAFT.md file and write every decision to the IDEAS.md file next to it, for /ideas-to-prd. Ideas outside the feature go to IDEAS_OUT_OF_SCOPE.md. Run it again on the same draft to carry on. Use when the user wants to plan a feature from a draft, or start the top-down workflow.
argument-hint: "records/ideas/<idea-name>/IDEAS_DRAFT.md"
disable-model-invocation: true
---

# Ideas Interview

Turn the feature in an `IDEAS_DRAFT.md` into an `IDEAS.md` that `/ideas-to-prd` can turn into a PRD without asking any design questions. One `IDEAS.md` becomes one PRD. The files use the formats in [IDEAS_FORMAT.md](IDEAS_FORMAT.md).

**Ask one question at a time, in every step**, and wait for the answer. Give your recommended answer and the reason with each question.

This skill only writes `IDEAS.md`, `IDEAS_OUT_OF_SCOPE.md`, `CONTEXT.md` and ADRs. Never edit the draft, change project code, create or edit GitHub issues, or commit.

## 1. Read the draft

**Input:** the path of an `IDEAS_DRAFT.md`.

- **No path:** ask for it, then stop and wait. Don't look for drafts or use the earlier conversation. Tell the user that the draft goes in `records/ideas/<idea-name>/IDEAS_DRAFT.md`, where `<idea-name>` is a kebab-case name such as `team-members`.
- **The file isn't at `records/ideas/<idea-name>/IDEAS_DRAFT.md`:** stop, and tell the user to move or rename it to that path.

Read the draft, and every file and issue it links to, such as audit findings and ADRs. The draft's folder holds every file this skill writes:

- `records/ideas/<idea-name>/IDEAS.md`
- `records/ideas/<idea-name>/IDEAS_OUT_OF_SCOPE.md`, only if something is out of scope

If `IDEAS.md` doesn't exist yet, go to step 2. If it exists, this is a later run on the same draft:

1. **The PRD is being built.** If the `PRD:` line has a number, check that issue: `gh issue view <PRD> --json state,labels,subIssuesSummary`. If it is closed, has sub-issues, or is labelled `status:in-progress`, stop, and tell the user that changes go through `/update-prd #<PRD>`.
2. **`Status: Ready`:** ask whether to reopen it. If yes, set it back to `Draft`, ask what should change, and carry on as below. If no, give the next command from step 5.
3. **`Status: Draft`:** carry on where the interview stopped:
   1. Read `IDEAS.md` and `IDEAS_OUT_OF_SCOPE.md`, and say in two or three lines what is settled and what is left.
   2. If the draft has changed, add each new statement about this feature to `IDEAS.md`, marked `(unconfirmed)`, and each new idea outside it to `IDEAS_OUT_OF_SCOPE.md`.
   3. Explore the repo (step 2, "Explore before asking").
   4. Recheck the sections that are already filled in for anything missing, such as a screen, a state or a step. Add each gap to "Open questions".

   Then carry on at step 4 with the first open item.

## 2. Pick one feature and explore

1. **One feature only.** If the draft holds several features, list them and ask which one to work on now, with a recommendation. If B needs A but A works without B, B is out of scope. Two things belong together only if neither is useful without the other. Record the choice in the Interview log once the file exists.
2. **Explore before asking**, so you don't ask what the repo already answers:
   - `CONTEXT.md` (or `CONTEXT_MAP.md` and the context files it points to) for domain terms
   - `records/adr/`, and any `records/adr/` folder inside a context, for decisions this feature must respect or may challenge
   - The code, existing screens and tests in the area this feature touches
   - Other ideas in `records/ideas/`, and open GitHub issues that overlap (`gh issue list --search "<keywords>"`)
3. If another idea or issue already covers this feature, show it to the user and ask how to proceed.

## 3. Create the files early

1. Create `IDEAS.md` from [IDEAS_FORMAT.md](IDEAS_FORMAT.md) with `Status: Draft`, `Source:` the draft's path, and `PRD: None`.
2. Copy every statement the draft makes about this feature into the section it belongs to, each marked `(unconfirmed)`. Keep the draft's wording, even where it conflicts with the glossary; settle that in the interview. If a statement fits several sections, put it in the earliest one.
3. Fill in "Open questions" with:
   - the draft's own questions
   - decisions the draft leaves out that would block the work
   - conflicts with the glossary, an ADR or the code
4. **Everything else in the draft goes to `IDEAS_OUT_OF_SCOPE.md`:** the other features, and anything the draft says this feature won't do. Create it from the format in [IDEAS_FORMAT.md](IDEAS_FORMAT.md), and link it under "Out of scope" in `IDEAS.md`. Tell the user the file was created and what is in it.

A section with nothing in it yet is only its heading. `None` means the user confirmed there is nothing to say.

## 4. Interview

Interview me relentlessly about every aspect of this feature until we reach a shared understanding. Walk down each branch of the design tree and settle decisions in the order they depend on each other.

- **Confirm every `(unconfirmed)` statement**, even the clear ones. Closely related statements may be confirmed in one question, as long as you list each one. A clear statement needs only a quick check; a vague or risky one needs a real question.
- **One checklist item can be one question** when its parts belong together.
- **If the code can answer a question, explore the code instead.**
- **Update `IDEAS.md` after every answer, before asking the next question**, so nothing is lost if the session stops. Update the section, remove the `(unconfirmed)` mark, and add each decision to the Interview log with the options the user rejected.
- **An idea outside this feature that comes up during the interview** goes to `IDEAS_OUT_OF_SCOPE.md` straight away. Create the file if it doesn't exist yet, and tell the user.

Cover every section of the format in the order below, not the order of the file. Within each item, settle its `(unconfirmed)` statements, open questions and empty sections before moving on. Remove an open question once it is answered, and add new ones as they come up.

- [ ] **Problem and users:** who has the problem, and why it matters now
- [ ] **Solution:** what the feature does for them
- [ ] **UI and flows, before any backend detail:** what the user sees, every state, every step, and the rules (who can do what, and any limits)
- [ ] **Layers and stub seams:** see below
- [ ] **Implementation decisions:** modules, interfaces, schema, API contracts, permissions, failure handling
- [ ] **Testing decisions:** the seams the feature is tested at. Prefer existing seams, and the highest one possible. The fewer, the better; one is ideal.
- [ ] **Out of scope:** confirm that each idea in `IDEAS_OUT_OF_SCOPE.md` stays out of this feature, and ask whether anything else should be out of scope. If nothing is, write `None` under "Out of scope" in `IDEAS.md`.

### UI first, then stub seams

Features are built top-down, as ordered layers: **UI → API → DB**. The UI is built first against a stub that returns dummy data, so there is something to demo before any backend exists.

For each thing the UI depends on, settle the stub seam: "This screen needs the member list. What dummy data does the UI issue stand on until the API issue makes it real?" Record what is faked and which later layer makes it real. List only the layers the feature touches.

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

Offer one only when the decision is **hard to reverse**, **surprising without context**, and **the result of a real trade-off**. If any of these is missing, the Interview log is enough. Use [ADR_FORMAT.md](ADR_FORMAT.md), with `Source: records/ideas/<idea-name>/IDEAS.md`, and link it under "ADRs".

## 5. Finish

When you run out of questions, or the user says the interview is done:

1. Check the file against [IDEAS_FORMAT.md](IDEAS_FORMAT.md). Every section is filled in or says `None`, no `(unconfirmed)` marks are left, and "Open questions" is `None`.
2. If something is still open, list it and settle it now. Don't mark the file `Ready` with anything open. If the user wants to stop, leave it as a `Draft` and tell them to run the same command again to carry on.
3. Otherwise set `Status: Ready` and give a short summary: what the feature does, and its layers and stubs.
4. If `IDEAS_OUT_OF_SCOPE.md` exists, list the titles of its ideas. Tell the user that to work on one later, they copy it into its own `records/ideas/<new-idea-name>/IDEAS_DRAFT.md` and run `/ideas-interview` on that file.
5. Tell the user to commit and push `records/ideas/<idea-name>/`, `CONTEXT.md` and any new ADRs, because the PRD will link to them. Then give the next command:

```
/ideas-to-prd records/ideas/<idea-name>/IDEAS.md
```

Everything is in the files, so the user can start a fresh session for it.
