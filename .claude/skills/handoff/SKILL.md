---
name: handoff
description: Write a handoff note so another session, agent, or person can continue in-progress work without re-asking
  the user. Use when the user asks to hand off, pause, or wrap up work, or when a session must end before the work is done.
---

# Handoff note

Record the exact state of in-progress work so the next session can resume from the note alone. Produce a note, not a
summary of the conversation.

## Rules

- Write for a reader with **no access to this conversation**. Every reference must resolve without it.
- State facts, not impressions: file paths, branch names, commit SHAs, PR and issue links, exact commands, exact errors.
- Record **only verified state**. Mark anything unconfirmed as `TODO(verify)` and say what would confirm it.
- Record each decision with its reason and who made it (user or agent). A decision without a reason gets reopened.
- Separate **decided** from **open**. Never present an open question as settled.
- Write next steps as actions the reader can start immediately, in order, each with a done condition.
- Ask the user **one to three questions** only if the note would otherwise contain a blocker you cannot resolve from the
  conversation or the repo. Read before asking.
- Omit history that does not change what the reader does next.

## Gather

Collect these before writing. Run the commands; do not reconstruct their output from memory.

1. **Goal** — The user's goal and the done condition, in the user's terms.
2. **Repo state** — `git status`, `git branch --show-current`, `git log --oneline -5`, and unpushed commits
   (`git log @{u}..` when an upstream exists).
3. **Work items** — Open PRs, issues, and CI status tied to this work.
4. **Related files** — Any brief, spec, or plan for this work, and files written or changed for it.
5. **Decisions** — Choices made, the alternatives rejected, and the reason.
6. **Constraints** — Rules the user set in this session (naming, commit format, approvals, things not to touch).
7. **Open questions** — Unresolved items, with the owner if known.
8. **Last verified result** — The last test, lint, or build run, its command, and its outcome.

## Output

Write the note to `<handoff-dir>/<kebab-slug>.md`. Use the handoff directory named in the repo's `CLAUDE.md`; if none is
named, use `.claude/handoffs/`. Reuse the slug of the related brief when one exists.

Commit the note on the work branch so the next session can read it from any machine. Delete it before the work merges.

```markdown
# Handoff: <work name>

- **Goal:** <one sentence>
- **Done when:** <observable end state>
- **Status:** <not started | in progress | blocked | ready for review>
- **Written:** <YYYY-MM-DD>

## Current state
- **Branch:** `<branch>` at `<short SHA>`; <pushed | N unpushed commits>
- **Uncommitted changes:** <none | list of paths>
- **PRs / issues:** <links with state>
- **Last verified:** `<command>` — <pass | fail: error summary>

## Completed
- <change> — `<path>` or <link>

## Decisions
| Decision | Reason | Decided by |
| --- | --- | --- |

## Constraints
- <rule the next session must follow>

## Open questions
- <question> — owner: <name | unknown>

## Next steps
1. <action> — done when: <condition>
2. ...

## Relevant files
- `<path>` — <why it matters>
- <brief or plan, if any>: `<path>`
```

Then give the user the note's path and the first next step.
