---
name: raise-pr
description: Checklist for opening, updating and finishing a pull request, and for cleaning up after it merges. Use before you commit for a PR, run `gh pr create` or `gh pr edit`, push to a PR branch, or clean up a branch or worktree after a PR merges.
---

# Raising a PR

## Before opening it

- Branch from the latest base branch, not your local copy of it: `git fetch` first, then branch from `origin/<base>`. Local copies go stale.
- Work in a worktree when other work may be going on in the main checkout, and never leave your uncommitted edits behind in the main checkout: they block the next `git pull`.
- The project's own checks pass (tests, build, lint). If a check can't be affected by the change, such as a site build for a change under `.agents/`, say so in the PR rather than skipping it silently.
- For anything visible, look at it rendered, not just at the diff.

## The PR

- Open it against the project's integration branch (`dev` if it has one, else `main`); check the project's CLAUDE.md or AGENTS.md. Never against a release branch unless I ask.
- When it changes what something looks like, include before and after screenshots.
- Say what you tested and how, including the negative test (the broken case caught), and anything you couldn't test.
- If the project's releases read PR titles for the version bump (e.g. `[minor]`, `[major]`), put the tag in the title.

## Release notes

When the project keeps user-facing notes ("What's new", a changelog) and the PR adds something people will notice and can try, add its line there.

- Say what changed for them and what to try, not how it works.
- Speed and battery gains go in, written as what people feel.
- Never docs, CI, refactors, polish or small fixes people may not notice.
- One line per feature: a follow-up PR edits the line rather than adding another.

## Never push to a merged or closed PR's branch

Commits pushed there never reach the base branch. Branch from the latest base, cherry-pick, and open a new PR. The `pre-push` hook beside this file blocks it; its header says how to install it once per clone.

## After it merges

- Check `gh pr view` before deleting a branch or worktree. `git branch --merged` is wrong for squash merges.
- If it deploys to a host that caches pages (GitHub Pages caches for about 10 minutes), check the live site with a cache-busting `?v=<sha>` before deciding the fix didn't work. A fix isn't done until it works live.
- Stop the dev and preview servers you started, quit any debug copy of the app you launched, and remove the worktree once `gh pr view` says merged.
