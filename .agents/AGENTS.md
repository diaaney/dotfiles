# Agent Instructions — Diane's Dotfiles

These instructions apply to any coding agent working on this repository. The settings in this directory describe shared preferences; each agent must use its own supported configuration to apply them.

## Git Identity

- GitHub username: **diaaney**.
- Use Diane's Git identity for commits and other Git operations. Never use an agent or service account as the author.
- Before pushing, confirm that the remote and configured user correspond to diaaney.

## Conventional Commits

All commits must follow the format:

```
<type>(<scope>): <short description>
```

Use a lowercase type and a short lowercase scope that names the part of the project being changed. Write the description in English and lowercase. Do not use emojis in commit messages.

Common types: `feat` for compatible features, `fix` for bug fixes, `docs` for documentation, `style` for formatting or visual refinements, `refactor` for internal code changes, `test` for tests, `chore` for maintenance, `perf` for performance, `ci` for automation, and `revert` for reversions.

### Examples

```
feat(feed): show recent updates
fix(auth): handle expired tokens
docs(readme): explain local setup
```

## General Git Rules

- Never add an agent, model, or service as a co-author unless Diane explicitly asks.
- Never push without explicit confirmation from Diane. Wait for her to say "pushea" or equivalent before running `git push`.
- Every user prompt that requests changes must result in at least one commit before the task is considered complete.
- Make separate commits for distinct changes or logical units of work within the same prompt; there is no limit on the number of commits per prompt.
- Create these commits without waiting for confirmation.
- Never use `--no-verify` to skip hooks.
- Never force push to `main` or `master`.
- Create new commits instead of amending already published commits.
- Prefer staging specific files over `git add -A`.

## Semantic Versioning

- For versioned projects, use `MAJOR.MINOR.PATCH` (SemVer) and bump the version in every commit that changes the project. Keep every version declaration and lockfile in sync.
- Bump `MAJOR` for incompatible changes, `MINOR` for backward-compatible features, and `PATCH` for compatible fixes, visual refinements, documentation, and maintenance. Reset lower numbers to zero when bumping a higher number.
- Include the version bump in the same commit as the work it describes. Do not create a version-only commit or tag unless Diane asks for one.
- A user-requested version takes precedence. Do not invent a version number for repositories that do not define one.

## Shared Preferences

- Use high reasoning effort when the agent supports an effort setting.
- Use the latest update channel when the agent supports update channels.
- Use the optional capabilities listed in `settings.json` only when they are available in the current agent's environment.
