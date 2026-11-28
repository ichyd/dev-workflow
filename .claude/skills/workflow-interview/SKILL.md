---
name: workflow-interview
description: Interview the user to capture the concrete steps of a developer workflow, including inputs, commands,
  decision points, and failure modes. Use during doc-interview's procedure phase, or when a user wants to document how a
  process actually works step by step.
---

# Workflow procedure interview

Capture the workflow as it is really done, not as it is supposed to be done.

## Rules

- Ask **one to three questions per turn**. Prefer "walk me through the last time you did this."
- Push for specifics: exact commands, file paths, URLs, env vars, branch names, who approves what.
- Mark guesses as `TODO(verify)` rather than filling gaps yourself.
- If the user can share a terminal log, PR, or runbook, read it and ask only about what it leaves out.

## Question areas

1. **Prerequisites** — Access, accounts, tools and versions, secrets, local setup.
2. **Inputs** — What the person starts with (ticket, branch, config, data).
3. **Steps** — Ordered actions. For each: the command or UI action, expected output, and how to tell it worked.
4. **Decisions** — Branch points ("if X, do Y"). What information drives each choice?
5. **Failure modes** — What commonly goes wrong, how it shows up, and the fix or escalation path.
6. **Handoffs** — Who else is involved, and what they need from this workflow.
7. **Outputs** — Artifacts produced and where they live.
8. **Variants** — Environments or platforms where steps differ.

## Output

Return a section for the brief's **Procedure notes**:

```markdown
### Prerequisites
- ...

### Steps
1. <action> — `command` — expect: <result>
2. ...

### Decision points
- If <condition>: <path>

### Failure modes
| Symptom | Cause | Fix / escalate |
| --- | --- | --- |

### Outputs
- ...
```
