# Skills

Agent skills for Claude Code and other agents that read `SKILL.md` files. Each one comes from real project work and is written to apply to any project.

| Skill | What it's for |
| --- | --- |
| [design-artifact](skills/design-artifact/SKILL.md) | Brainstorm and compare designs in an HTML artifact: before/after frames, a pick-any-options comparison, and `check-artifact.mjs`, which checks the page in headless Chrome at full and pane width without opening a browser tab. |
| [raise-pr](skills/raise-pr/SKILL.md) | Open, update and finish a pull request, plus a `pre-push` hook that blocks pushes to a branch whose PR is already merged or closed. |
| [release](skills/release/SKILL.md) | Release `dev` into `main` with a merge commit, and ship hotfixes from `main`. |
| [verify-macos-app](skills/verify-macos-app/SKILL.md) | Check a Mac app's real behaviour with real pointer input, and prove the harness catches the bug before trusting a pass. |
| [readme-demos](skills/readme-demos/SKILL.md) | Make small animated SVG demos for a README from the app's own renders, and keep videos out of the repo. |

## Install

Copy a skill's folder into `.claude/skills/` in a project, or into `~/.claude/skills/` to use it everywhere:

```bash
git clone https://github.com/nobodyme/skills.git
cp -R skills/skills/design-artifact ~/.claude/skills/
```

`check-artifact.mjs` needs Node 22 or later and Chrome or Chromium; set `CHROME` to its path if it isn't found.
