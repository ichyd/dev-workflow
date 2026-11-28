# CLAUDE.md

This repository holds general developer-workflow guides for people on junior teams. The guides are written for human
readers; they are not agent context and must not contain team- or repository-specific procedures.

## Layout

| Path | Contents |
| --- | --- |
| `docs/<section>/` | One folder per guide section. `README.md` lists the pages in reading order. |
| `docs/<section>/NN-kebab-name.md` | One page. `NN` is a two-digit reading order. |
| `.claude/skills/<name>/SKILL.md` | Claude Code skills. |
| `.claude/briefs/` | Briefs written by `doc-interview`. Created on first use. |
| `.claude/handoffs/` | The handoff directory for `handoff` notes. Created on first use. |
| `.claude/settings.json` | Project settings. Turns off Claude Code's built-in attribution. |
| `CONTRIBUTING.md` | Commit message convention. |

Keep Claude separate from the core of the repository. Every Claude-specific file (skills, settings, briefs, handoff
notes, and any future Claude artifact) must live under `.claude/`. Files outside `.claude/` must not depend on Claude or
describe how to use it. This file stays at the root because Claude Code only reads it there.

## Writing pages

- Every page must have, in this order: a `**Goal:**` line, prerequisites (if any), steps with exact commands, how to
  verify each step, and common mistakes.
- Supported platforms are Linux and Windows with WSL 2. Where steps differ, show Linux and Windows (WSL) side by side.
  Windows commands run inside WSL unless the page says otherwise.
- Assume work happens inside a dev container opened in VS Code. Host steps cover only what the dev container needs.
- The Git host is GitHub. Authentication and commit signing use SSH keys.
- Python uses the standard library, `venv`, and `pip`. Mention conda only in a footnote.
- When adding a page, number it after the last page in its section and add it to the section `README.md`. When adding a
  section, add a folder under `docs/` and a row to the Sections table in the root `README.md`.
- Do not start these deferred topics without asking first: authoring guide, AI agents, CI, release, maintenance, GitLab,
  Azure DevOps.

## Skills

| Skill | Use when |
| --- | --- |
| `doc-interview` | Planning a new page or section whose goal, audience, or scope is not settled. Run before writing. |
| `workflow-interview` | Capturing the concrete steps of a workflow, from `doc-interview` or on its own. |
| `ai-context-interview` | A workflow involves an AI agent, or a doc must be made agent-ready. |
| `handoff` | Pausing or ending work that is not finished. |

## Commits and pull requests

- Follow [CONTRIBUTING.md](CONTRIBUTING.md) for type, subject, body, footer, and line-length rules.
- Scope: `CONTRIBUTING.md` is the standard template and describes `src/` scopes. This repository has no `src/`. Here the
  scope is the folder directly under `docs/` (`docs/git/**` is `git`), or `skills` for `.claude/skills/**`. Omit the
  scope for repository-wide files.
- Work on a branch and open a pull request. Never push to `main`.
- Before committing, check that every relative link in changed files resolves and that changed Markdown lines are at
  most 120 characters.

## Attribution

`.claude/settings.json` turns off Claude Code's built-in attribution on purpose: `commit` and `pr` are `""` and
`sessionUrl` is `false`. Settings strings cannot hold placeholders, so the rule lives here. Do not change these values.

End every commit message with one line, `Co-authored by Claude <Model> <Version> <noreply@anthropic.com>`, naming the
model that made the change (for example, `Co-authored by Claude Opus 5.5 <noreply@anthropic.com>`). End every pull
request description with the same line without the email. Put a blank line before it.

Do not add `Co-Authored-By` trailers, `Claude-Session` lines, session links, attribution header comments, or "Generated
with Claude Code" footers to commits, pull requests, or comments. GitHub tooling may append a footer: after creating or
editing a pull request or comment, read it back and remove any footer.
