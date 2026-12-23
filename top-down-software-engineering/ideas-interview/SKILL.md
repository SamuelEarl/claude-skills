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
2. **`Status: Ready`:** first run `git hash-object records/ideas/<idea-name>/IDEAS_DRAFT.md` and compare it with `Draft read:`.
   - If the draft has changed since, list the changed lines (`git cat-file -p <Draft read hash> | diff - records/ideas/<idea-name>/IDEAS_DRAFT.md`) and recommend reopening, because `IDEAS.md` doesn't include those changes yet.
   - If `Draft read:` is missing, or git no longer has that version, say the draft can't be compared with `IDEAS.md`, and recommend reopening.

   Then ask whether to reopen it. If yes, set it back to `Draft`, ask what should change, and carry on as below. If no, and the draft has changed or can't be compared, warn the user that the PRD won't include the draft's changes. Then give the next command from step 5.
3. **`Status: Draft`:** carry on where the interview stopped:
   1. Read `IDEAS.md` and `IDEAS_OUT_OF_SCOPE.md`.
   2. Bring in the draft's changes (see "Draft changes" below).
   3. Explore the repo (step 2, "Explore before asking"), and check each new or changed statement against the glossary, the ADRs and the code. Add each conflict to "Open questions".
   4. Recheck the sections that are already filled in for anything missing, such as a screen, a state or a step. Add each gap to "Open questions".
   5. Tell the user in a few lines what is settled, what is left, what changed in the draft and where each change went, and which gaps the recheck added.

   Then carry on at step 4, with the first checklist item that still has something open.

### Draft changes

The `Draft read:` line in `IDEAS.md` holds the git hash of the draft as this skill last read it. `git hash-object -w` saves that version of the draft in git, so a later run can compare against it.

1. Run `git hash-object records/ideas/<idea-name>/IDEAS_DRAFT.md`. If it matches `Draft read:`, the draft hasn't changed. Skip the rest of this list.
2. Otherwise check that git still has the old version: `git cat-file -e <Draft read hash>`. If it does, compare the old draft with the new one: `git cat-file -p <Draft read hash> | diff - records/ideas/<idea-name>/IDEAS_DRAFT.md`. If it doesn't, or `Draft read:` is missing, don't use the diff (it would show the whole draft as new). Compare every statement in the draft with `IDEAS.md` and `IDEAS_OUT_OF_SCOPE.md` instead, and tell the user the comparison was done by hand.
3. Handle each change. Never change or delete a confirmed statement or decision here; add an open question instead, and settle it in the interview.
   - **New statement about this feature:** add it to `IDEAS.md`, marked `(unconfirmed)`, as in step 3.
   - **Changed statement:** if the old version is still `(unconfirmed)`, replace it with the new wording, still marked. If the old version was confirmed, or the new statement contradicts or changes the meaning of a confirmed section or decision, keep the confirmed line and add an open question that names both: "The draft now says X; decision 3 says Y. Which is right?" If the answer changes the decision, add an Interview log entry that names the one it replaces.
   - **Removed statement:** if it is still `(unconfirmed)` in `IDEAS.md`, remove it. If it was confirmed, or it is in `IDEAS_OUT_OF_SCOPE.md`, add an open question asking whether to drop it. If the user agrees to drop an idea from `IDEAS_OUT_OF_SCOPE.md`, delete its section.
   - **A change that answers or narrows an open question**, whether the question came from the draft or the interview, and even if the draft still lists the question: add the answer as an `(unconfirmed)` statement, and remove the question from "Open questions", or reword it to what is still open. If the question concerns a confirmed statement or decision, keep it open instead, so it is settled in the interview.
   - **New idea outside this feature:** add it to `IDEAS_OUT_OF_SCOPE.md`, marked `Kind: Later` or `Kind: Won't do`, as in step 3. Create the file and link it if it doesn't exist yet.
4. Run `git hash-object -w records/ideas/<idea-name>/IDEAS_DRAFT.md` and write the hash on the `Draft read:` line.

## 2. Explore and pick one feature

1. **Explore before asking**, so you don't ask what the repo already answers, and so the recommendation in item 2 rests on what is there:
   - `CONTEXT.md` (or `CONTEXT_MAP.md` and the context files it points to) for domain terms
   - `records/adr/`, and any `records/adr/` folder inside a context, for decisions this feature must respect or may challenge
   - The code, existing screens and tests in the area this feature touches
   - Other ideas in `records/ideas/`, and open GitHub issues that overlap (`gh issue list --search "<keywords>"`)
2. **One feature only.** If the draft holds several features, list them and ask which one to work on now, with a recommendation. If B needs A, and A solves the draft's problem without B, B is out of scope. If A doesn't solve the problem without B, they belong together. Record the choice as the first Interview log entry once the file exists, with the other features as *Rejected*.
3. If another idea or issue already covers this feature, show it to the user and ask how to proceed.

## 3. Create the files early

1. Create `IDEAS.md` from [IDEAS_FORMAT.md](IDEAS_FORMAT.md) with `Status: Draft`, `Source:` the draft's path, and `PRD: None`. Run `git hash-object -w records/ideas/<idea-name>/IDEAS_DRAFT.md` and write the hash on the `Draft read:` line.
2. Copy every statement the draft makes about this feature into the section it belongs to, each marked `(unconfirmed)`. Keep the draft's wording, even where it conflicts with the glossary; settle that in the interview.
   - A statement that names a screen, a step, or who can do what goes in "UI and flows", as a plain bullet under a `### <screen or flow>` heading. The interview turns these into the format's fields (what the user sees, states, steps, rules).
   - "Solution" holds what the feature does for its users, with a one-line summary of each capability, even when its details are under "UI and flows".
   - If a statement still fits several sections, put it in the earliest one.
3. Fill in "Open questions" with:
   - the draft's own questions
   - decisions the draft leaves out that would block the work
   - conflicts with the glossary, an ADR or the code
4. **Everything else in the draft goes to `IDEAS_OUT_OF_SCOPE.md`:** the other features, and anything the draft says this feature won't do. Mark each idea `Kind: Later` (worth doing as its own feature) or `Kind: Won't do` (never built). Create it from the format in [IDEAS_FORMAT.md](IDEAS_FORMAT.md), and link it under "Out of scope" in `IDEAS.md`. Tell the user the file was created and what is in it.

A section with nothing in it yet is only its heading. `None` means the user confirmed there is nothing to say.

## 4. Interview

Interview me relentlessly about every aspect of this feature until we reach a shared understanding. Walk down each branch of the design tree and settle decisions in the order they depend on each other.

- **Confirm every `(unconfirmed)` statement**, even the clear ones. Closely related statements may be confirmed in one question, as long as you list each one. A clear statement needs only a quick check; a vague or risky one needs a real question.
- **One checklist item can be one question** when its parts belong together.
- **If the code can answer a question, explore the code instead.**
- **Update `IDEAS.md` after every answer, before asking the next question**, so nothing is lost if the session stops. Update the section, remove the `(unconfirmed)` mark, and add each decision to the Interview log with the options the user rejected.
- **An idea outside this feature that comes up during the interview** goes to `IDEAS_OUT_OF_SCOPE.md` straight away, marked `Kind: Later` or `Kind: Won't do`. Create the file if it doesn't exist yet, and tell the user.
- **If the user wants to stop for now**, don't go to step 5:
  1. Leave `Status: Draft`. The file is already up to date.
  2. Say in two or three lines what is settled and what is still open.
  3. Tell the user to commit and push `records/ideas/<idea-name>/`, and `CONTEXT.md` if it changed, so nothing is lost.
  4. Tell them to run the same command again to carry on: `/ideas-interview records/ideas/<idea-name>/IDEAS_DRAFT.md`

Cover every section of the format in the order below, not the order of the file. Within each item, settle its `(unconfirmed)` statements, open questions and empty sections before moving on. Remove an open question once it is answered, and add new ones as they come up.

- [ ] **Problem and users:** who has the problem, and why it matters now
- [ ] **Solution:** what the feature does for them
- [ ] **UI and flows, before any backend detail:** what the user sees, every state, every step, and the rules (who can do what, and any limits)
- [ ] **Layers and stub seams:** see below
- [ ] **Implementation decisions:** modules, interfaces, schema, API contracts, permissions, failure handling
- [ ] **Testing decisions:** the seams the feature is tested at. Prefer existing seams, and the highest one possible. The fewer, the better; one is ideal.
- [ ] **Out of scope:** confirm that each idea in `IDEAS_OUT_OF_SCOPE.md` stays out of this feature, and that its Kind (`Later` or `Won't do`) is right. Ask whether anything else should be out of scope. If nothing is, write `None` under "Out of scope" in `IDEAS.md`.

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

Tell the user each time you add or change a term. If a settled term means an existing entry has to change, such as a word on its _Avoid_ list, ask before changing that entry.

### Offer ADRs sparingly

Offer one only when the decision is **hard to reverse**, **surprising without context**, and **the result of a real trade-off**. If any of these is missing, the Interview log is enough. Use [ADR_FORMAT.md](ADR_FORMAT.md), with `Source: records/ideas/<idea-name>/IDEAS.md`, and link it under "ADRs".

## 5. Finish

When you run out of questions, or the user says the interview is done:

1. Check the file against [IDEAS_FORMAT.md](IDEAS_FORMAT.md). Every section is filled in or says `None`, no `(unconfirmed)` marks are left, and "Open questions" is `None`.
2. If something is still open, list it and settle it now. Don't mark the file `Ready` with anything open. If the user wants to stop instead, follow "If the user wants to stop for now" in step 4.
3. Otherwise set `Status: Ready` and give a short summary: what the feature does, and its layers and stubs.
4. If `IDEAS_OUT_OF_SCOPE.md` exists, list the titles of its ideas in two groups, Later and Won't do. Tell the user that to work on a Later idea, they copy it into its own `records/ideas/<new-idea-name>/IDEAS_DRAFT.md` and run `/ideas-interview` on that file. Won't-do ideas are never built.
5. Tell the user to commit and push `records/ideas/<idea-name>/`, `CONTEXT.md` and any new ADRs, because the PRD will link to them. Then give the next command:

```
/ideas-to-prd records/ideas/<idea-name>/IDEAS.md
```

Everything is in the files, so the user can start a fresh session for it.
