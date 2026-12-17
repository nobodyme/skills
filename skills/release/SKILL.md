---
name: release
description: How releases and hotfixes work in a repo with a `dev` integration branch and a `main` release branch. Use when a release, a version bump, merging `dev` into `main`, or a fix that must ship before the rest of `dev` (a hotfix) comes up.
---

# Releasing

- Day-to-day PRs go into `dev`. Releasing is merging `dev` into `main`, and I decide when.
- Before the release PR into `main`, finish anything the release reads from `dev`: stamp the release notes (move "Next" under the new version), bump versions the build doesn't bump itself.
- Merge `dev` into `main` with a merge commit, not a squash, so the two don't drift apart and the release still sees each PR's commit message.
- If the version bump comes from the commits since the last tag, a `[minor]` or `[major]` in a PR's title bumps it further. Check the project's docs for what publishes a release (for example: every merge to `main` that touches more than Markdown and `docs/`).

## Hotfixes

A fix that must ship before the rest of `dev` branches from `main` and goes to `main`. Then merge `main` back into `dev`, so the next release doesn't undo it.
