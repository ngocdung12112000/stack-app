# Branching rules

These rules apply to the three code repos: `stackshop-backend`, `stackshop-frontend` and `stackshop-infra`. Every session and every subagent follows them.

Branches in each repo: `develop` (work), `uat` (staging promotion), `main` (released, protected by convention). Releases and the `publish-client` workflow run from `main`.

## Rules

1. **Always implement on `develop`. Before implementing, always check out `develop`.**
   - Before the first edit of any task, in every repo you will change, run `git switch develop`, then confirm with `git branch --show-current` (it must print `develop`).
   - Do this at the start of every task, and also when a session resumes or a subagent starts. Do not assume the branch from an earlier turn.
   - If `git switch develop` fails because of uncommitted changes, stop and report it. Do not stash, discard or commit them without the user's say.
   - Do not do feature work on `main` or `uat`.
   - Every subagent prompt must tell the agent to do this first.
2. **Never push directly to `main`.**
   - `main` changes only through a pull request from `develop`.
   - Never run `git push origin main`, `git push origin HEAD:main`, or a force push to `main`.
   - Do not merge the PR for the user. Open it, report the link, and let the user merge.
3. **Before a PR to `main`, `develop` must contain the latest `main`.**
   - Run `git fetch origin`.
   - Check: `git merge-base --is-ancestor origin/main develop`. If it fails, `main` has commits that `develop` lacks.
   - Fix: on `develop`, run `git merge --ff-only origin/main`. If a fast-forward is not possible, run `git merge origin/main`, resolve the conflicts, run the repo's lint, typecheck and tests, then continue.
   - Push `develop` and wait for its CI to be green.
   - Only then run `gh pr create --base main --head develop`.
   - After the PR is merged, fast-forward `develop` to `main` and push `develop`, so GitHub does not show "behind main".

## Related rules

- Commit and push only when the user asks (see the "No auto-commit" feedback). Pushing to `develop` still needs that request.
- Conventional Commits, with the scope set to the service or app.
- Leave local IDE files out of commits (for example the Visual Studio `launchSettings.json` and `*.slnLaunch` edits) unless the user says to include them.
- A PR body ends with the line `🤖 Generated with [Claude Code](https://claude.com/claude-code)`.

## Quick check before opening a PR

```bash
git fetch origin
git branch --show-current                              # must print: develop
git merge-base --is-ancestor origin/main develop && echo "develop has latest main" || echo "SYNC FIRST"
git status -s                                          # must be clean, except local IDE files
```

## Not covered yet

The design and docs repo (the workspace root) has only `main` today. These rules do not apply to it until a `develop` branch exists there.
