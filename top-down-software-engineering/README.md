# Top-Down Software Engineering Skills

The most current instructions for these skills are in my Google Doc titled "AI-Assisted Software Engineering". 

---

These skills are borrowed from other people and tweaked to fit my workflows. I have renamed many of them to distinguish them from the original versions to make it easier for me to compare my skills to any updates from the originals, which will make it easier for me to make periodic updates when necessary.

## Preliminary Setup: `plain-english`, `triage` & `setup-project` skills

### The `plain-english` Skill

_This skill is a copy of @poteto's `unslop` skill: https://github.com/cursor/plugins/blob/main/pstack/skills/unslop/SKILL.md_

Setup your AI agent so that every response is written in plain English. To make every Claude Code response follow a writing style persistently, add the rules to your global `~/.claude/CLAUDE.md` file. That file is loaded in every session across all projects, so adding the writing guidelines from that skill directly into `~/.claude/CLAUDE.md` will cause Claude Code to follow them automatically.

Create the following files:

* `~/.claude/CLAUDE.md`
* `~/.claude/skills/plain-english/SKILL.md`

Add this inside the `~/.claude/CLAUDE.md`:

```md
@skills/plain-english/SKILL.md
```

Check if you configured this skill correctly by opening a new Claude Code session and running this prompt: "Describe your writing instructions." The response should mention the `plain-english` skill rules. To test it, you can run this prompt in the same Claude Code session: "Show me a before and after example."

You can also invoke the `/plain-english` and ask Claude to rewrite difficult-to-understand or jargon-filled files or documentation so they are easier to understand.

### `triage`

Most skill-based setups are great for solo developers, but they are not so great when working with a team. When working with others (e.g. at work or on open source projects), you will often need to triage other people's ideas to figure out if they are good or not, to determine if they are worth building, to determine if it is a bug report that needs to be reproduced, etc.

You can run this skill, for example, on open source repos, when working through GitHub issues, or run it against a backlog to flesh-out that backlog and categorize the issues (e.g. turn them into actionable tasks that can be picked up by an AI agent, reject the tasks).

Watch Matt Pocock do a demo with this skill: [Burn through the backlog from hell with /triage](https://www.youtube.com/watch?v=MzWIIlx0Gpc)

### `setup-project`

Create a `/docs/agents/` folder in your repo's root directory and copy [`setup-ai-skills/KANBAN_BOARD.md`](setup-ai-skills/KANBAN_BOARD.md) into it. Make any adjustments to the labels that you want. That template is the single source of truth for the category labels, status labels and board columns, so this README does not repeat them.
