---
name: ai-context-interview
description: Interview the user about what an AI agent needs to safely assist with or execute a documented workflow,
  such as permissions, guardrails, verification, and repo context. Use during doc-interview when an agent is involved, or
  when the user wants to make an existing workflow doc AI-ready.
---

# AI context interview

Find out what an agent must know, may do, and must not do, so the resulting doc can serve as reliable agent context.

## Rules

- Ask **one to three questions per turn**. Skip anything the procedure notes already answer.
- Distinguish what the agent **may do alone**, **must ask first**, and **must never do**.
- Prefer checkable rules ("run `make lint`; it must exit 0") over vague ones ("make sure it's clean").

## Question areas

1. **Agent role** — Assist a human, execute end to end, or review? Which tool (Claude Code, CI bot, other)?
2. **Context sources** — Which files, docs, or systems should the agent read first? Anything it should ignore?
3. **Permissions** — Commands, repos, environments, and services it may touch. Credentials it uses, and how.
4. **Guardrails** — Irreversible or outward-facing actions (deploys, deletes, messages, merges) that need approval.
5. **Verification** — How the agent proves a step worked: tests, checks, expected output, a diff to show.
6. **Conventions** — Commit, branch, and PR rules; naming; style the agent must follow.
7. **Escalation** — When to stop and ask, and who to ask.
8. **Placement** — Should parts of this become `CLAUDE.md` guidance, a skill, or settings permissions?

## Output

Return a section for the brief's **AI context**:

```markdown
- **Agent role:** ...
- **Read first:** ...
- **May do:** ...
- **Ask first:** ...
- **Never:** ...
- **Verify by:** ...
- **Escalate to:** ...
- **Suggested placement:** <CLAUDE.md | skill | settings.json | doc only>
```
