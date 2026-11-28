---
name: doc-interview
description: Interview the user before writing a new developer workflow doc. Use when the user asks to create, draft, or
  plan documentation for a workflow, process, or tool, and the goal, audience, or scope is not yet clear.
---

# Documentation interview

Gather enough context to write a workflow doc that both humans and AI agents can follow. Produce a brief, not the doc.

## Rules

- Ask **one to three questions per turn**, grouped by topic. Never dump the whole list.
- Skip anything already answered in the conversation, the repo, or linked material. Read before asking.
- Offer a likely default when you can ("Sounds like the audience is backend engineers. Correct?").
- Ask for concrete artifacts (commands, file paths, links, screenshots) over descriptions.
- Stop when the brief has no open blockers. Don't interview for completeness' sake.

## Phases

1. **Purpose** — What workflow is this? What triggers it? What does "done" look like?
2. **Audience** — Who runs it (role, experience level)? Will an AI agent run it, assist, or only read it?
3. **Scope** — What's in and out? Related docs that already exist? Should this replace any of them?
4. **Procedure** — Hand off to `workflow-interview` for steps, inputs, and failure modes.
5. **AI context** — If an agent is involved, hand off to `ai-context-interview`.
6. **Confirm** — Summarize the brief back in a few lines and ask for corrections.

## Output

Write the brief to `.claude/briefs/<kebab-slug>.md`:

```markdown
# Brief: <workflow name>

- **Goal:** <one sentence>
- **Trigger:** <when someone starts this workflow>
- **Done when:** <observable end state>
- **Audience:** <roles>; agent role: <none | assist | execute>
- **In scope / out of scope:** ...
- **Related docs:** <links>

## Procedure notes
<from workflow-interview>

## AI context
<from ai-context-interview, or "n/a">

## Open questions
- <anything unresolved, with owner if known>
```

Then ask whether to draft the doc from the brief now.
