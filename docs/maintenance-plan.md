# Repository maintenance plan

Survey of the repository as of the initial commit, with proposed fixes. Nothing below has been applied yet except
where noted; each item is meant to be a small, separate PR.

## Findings

| Area | Current state | Issue |
| --- | --- | --- |
| `README.md` | `# TEMPLATE` / "Template repository" | Does not describe the project (developer workflow docs). |
| `CLAUDE.md` | Single TODO comment | No guidance for Claude Code on layout, conventions, or skills. |
| `CONTRIBUTING.md` | Commit convention keyed to `src/` scopes | Repo has no `src/` or `test/`; scope rules and examples (`auth`, `api`) don't apply. |
| Issue templates | "Affected area" field points to `src/` sub-folders | Same mismatch; bug template asks for runtime/browser info that a docs repo rarely needs. |
| `.claude/settings.json` | Disables Claude's default commit/PR attribution and session URLs | Intentional, but not documented, so agents can re-add attribution by other means. |
| Structure | No `docs/` tree, no skills | Nowhere defined for workflow docs or briefs to live. |
| Lint / CI | None | No markdown lint, link check, or spell check; no PR template. |
| Hygiene | No `.gitignore`, `.editorconfig`, or `LICENSE` | Minor, but expected in a shared repo. |

## Proposed actions

1. **README** — State purpose, layout (`docs/`, `.claude/skills/`), and how to request a new workflow doc.
2. **CLAUDE.md** — Document layout, commit convention, the attribution rule set in `.claude/settings.json` (no
   generated trailers or session links), and when to use the interview skills.
3. **Scopes** — Redefine scopes around top-level doc areas (e.g. `docs/<area>/` → `<area>`, `skills`), and update
   `CONTRIBUTING.md` and both issue templates to match. Drop the `test/` section.
4. **Docs structure** — Adopt `docs/<area>/<workflow>.md` for published docs and `docs/briefs/` for interview output.
5. **Lint / CI** — Add `markdownlint-cli2` config, a link checker (e.g. lychee), and a GitHub Actions workflow running
   both on PRs.
6. **Templates** — Add a PR template; replace the bug template's environment field with "Doc path".
7. **Hygiene** — Add `.editorconfig` (LF, 2-space YAML, wrap guidance) and `.gitignore`; choose a `LICENSE`.

## Done in this PR

- This plan.
- Interview skills under `.claude/skills/`.
