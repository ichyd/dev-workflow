# Contributing

Thanks for contributing! This document describes the commit message convention
used in this repository. It follows the
[Angular commit message guidelines](https://github.com/angular/angular/blob/main/contributing-docs/commit-message-guidelines.md)
and is compatible with [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/).

A consistent history makes the log easy to read, lets tooling generate
changelogs and version bumps, and makes it obvious which part of the codebase a
change touches.

## Commit message format

Each commit message consists of a **header**, an optional **body**, and an
optional **footer**:

```text
<type>(<scope>): <subject>
<BLANK LINE>
<body>
<BLANK LINE>
<footer>
```

- The **header** is mandatory. The **scope** is optional.
- Keep the header at **80 characters or fewer** where possible; it must not exceed **100 characters**.
- Wrap the body and footer at 120 characters.

## Type

Must be one of:

| Type       | Use for                                                                 |
| ---------- | ----------------------------------------------------------------------- |
| `feat`     | A new feature                                                           |
| `fix`      | A bug fix                                                               |
| `perf`     | A change that improves performance                                      |
| `refactor` | A code change that neither fixes a bug nor adds a feature               |
| `test`     | Adding missing tests or correcting existing tests (no production code)  |
| `docs`     | Documentation only                                                      |
| `style`    | Formatting, whitespace, etc. — no change in meaning                     |
| `build`    | Build system or external dependencies                                   |
| `ci`       | CI configuration files and scripts                                      |
| `chore`    | Other changes that don't modify `src` or `test` files                   |
| `revert`   | Reverts a previous commit                                               |

## Scope

The scope names the **area of the codebase** a commit affects. In this
repository, scopes map one-to-one to the **direct sub-folders of `src/`**.

| Path changed                     | Scope   |
| -------------------------------- | ------- |
| `src/auth/**`                    | `auth`  |
| `src/api/**`                     | `api`   |
| `src/core/**`                    | `core`  |
| `src/ui/**`                      | `ui`    |

> The folders above are illustrative. The authoritative list of scopes is
> whatever exists directly under `src/` — run `ls src/` to see it.

Rules:

- Use the folder name **exactly** as it appears (kebab-case).
- Only the **top-level** folder counts. A change in `src/auth/tokens/` is scope
  `auth`, not `tokens` or `auth/tokens`.
- **Omit the scope** for changes outside `src/` that are not tied to one area,
  e.g. root config, CI, or repository-wide docs (`ci: ...`, `docs: ...`).
- If a change spans **multiple scopes**, prefer splitting it into one commit per
  scope. If it is genuinely cross-cutting and can't be split, omit the scope.
- Adding a new folder under `src/` introduces a new scope; no other registration
  is needed.

## Tests and scopes

Tests live in a separate top-level `test/` directory that **mirrors** the
layout of `src/`:

```text
src/auth/  ->  test/auth/
src/api/   ->  test/api/
```

Because `test/<folder>` targets `src/<folder>`, tests **reuse the `src` scopes**.
There is no separate list of test scopes.

### Convention: flag with the type, locate with the scope

When a commit only touches tests, use the `test` **type** together with the
`src` **scope** the tests target:

```text
test(auth): cover expired refresh token
```

Read it as: *what kind of change* (`test`) *in which area* (`auth`).

## Subject

- Use the imperative, present tense: "add", not "added" or "adds".
- Don't capitalize the first letter.
- No period (`.`) at the end.

## Body

Use the imperative, present tense. Explain **why** the change is needed and how
it differs from the previous behaviour. The diff already shows *what* changed.

## Footer

Use the footer for:

- **Breaking changes** — start with `BREAKING CHANGE:` followed by a
  description, a blank line, and migration notes. You can also mark the header
  with `!` after the type/scope: `feat(api)!: ...`.
- **Issue references** — e.g. `Closes #123`, `Fixes #45`.

## Revert

A revert commit starts with `revert:` followed by the header of the reverted
commit. The body must say `This reverts commit <SHA>.` and explain why.

## Examples

```text
feat(api): add pagination to list endpoints
```

```text
fix(auth)!: reject tokens without an expiry claim

Tokens without `exp` were treated as non-expiring, which let leaked
tokens stay valid indefinitely.

BREAKING CHANGE: tokens issued without an `exp` claim are now rejected.
Re-issue any long-lived tokens with an explicit expiry.

Closes #42
```

```text
test(auth): cover expired refresh token
```

```text
test: add shared fixture loader
```

```text
refactor(core): extract retry logic into helper
```

```text
docs: describe local setup in README
```

```text
ci: cache dependencies between workflow runs
```

```text
revert: feat(api): add pagination to list endpoints

This reverts commit 1a2b3c4. Pagination broke existing clients that
expect the full list.
```
