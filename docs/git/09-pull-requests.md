# Open a pull request

**Goal:** get your branch reviewed and merged into `main`.

## Before opening

- The branch is pushed and up to date with `main`.
- Tests and linters pass locally.
- Each commit is focused and has a clear message.

## Open the pull request

1. On GitHub, open the repository. A banner offers **Compare & pull request** for recently pushed branches. Or go to
   **Pull requests > New pull request** and choose your branch.
2. Set the base branch to `main`.
3. Write the title and description:
   - **Title:** what the change does, in the same style as a commit subject.
   - **Description:** why the change is needed, what changed, and how to test it. Link the issue with `Closes #123`.
4. Choose **Create draft pull request** if the work is not ready for review, or **Create pull request** if it is.
5. Request reviewers.

## Respond to review

- Reply to every comment: make the change, or explain why not.
- Push fixes as new commits on the same branch. The pull request updates automatically.
- Select **Resolve conversation** when a thread is addressed, unless your team lets the reviewer resolve it.
- Select **Re-request review** after addressing all comments.

## Checks

GitHub runs automated checks (CI) on each push. A red X means a check failed. Select **Details** to read the log, fix the
problem, and push again.

## Merge

Merge when the pull request is approved and all checks pass. Use the merge method your team chose (merge commit, squash,
or rebase). Then delete the branch on GitHub and locally.

## Next

[Recover from mistakes](10-recovering-from-mistakes.md)
