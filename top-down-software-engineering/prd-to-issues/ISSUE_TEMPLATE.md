# Work issue template

Used by `/prd-to-issues` and `/update-prd`. Keep the copies in both skill folders identical.

Each work issue builds one layer of the PRD. Fill in every section:

<issue-template>
## Parent

#<PRD number>

## Layer

**UI**, **API**, **DB** or **Prefactoring**. For a UI issue, name the **stub** it stands on (what is faked with dummy data) and which later issue replaces it. For an API or DB issue, name the stub/seam it replaces. If an API issue keeps its data in memory, name the in-memory store and the DB issue that replaces it. For any issue that replaces nothing, write "Replaces no stub".

## What to build

A concise description of this layer. Describe the observable behavior for this layer — for a UI issue, what the user sees and can click through against dummy data; for an API/DB issue, what real behavior now backs the layer above it.

## User stories

The numbers of the PRD's user stories this issue covers, e.g. "1, 4, 5", or "None" for a Prefactoring issue that covers none.

## Acceptance criteria

- [ ] Criterion 1
- [ ] Criterion 2
- [ ] Criterion 3

## Blocked by

- #<issue number>, one line for each blocking issue

Or "None - can start immediately" if no blockers.

</issue-template>

Avoid specific file paths or code snippets — they go stale fast. Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it here and note briefly that it came from a prototype. Trim to the decision-rich parts — not a working demo, just the important bits.
