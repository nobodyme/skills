---
name: readme-demos
description: Rules for demos (animated SVGs, GIFs, videos) in a repo's README, docs or PRs, and for the scripts and files that make them. Use whenever you make, change or check an animation or demo, or add a script, data file or other source for one.
---

# Demos for the README, docs and PRs

## Where demo files go

- **Everything that makes a demo goes in `demo/`**: its scripts, the data it's shot from, and any other source. It's committed, so the next person can make the demo again rather than rebuild the tooling. Keep it out of the build and release scripts. Run demo scripts from the repo root, and document each one in the project's development docs.
- **Small animations the README or docs embed go in `docs/`**, under the size limit below.
- **Videos are never committed**: launch videos, feature videos, screen recordings, raw captures. Keep them in a folder outside the repo.

## Making them

- Build an animation from the app's own renders, with a script, and re-run the script whenever the UI changes, rather than hand-editing the output.
- Animate an SVG with SMIL (`<animate>`) over plain SVG shapes and `<image>`s rather than making a GIF: it stays sharp and small.
- Never wrap HTML in a `<foreignObject>`: WebKit draws it half blank or in the wrong place.
- Keep each one small, under about 1 MB, and say its size: everything committed stays in the repo's history.
- Check it where people will see it: on GitHub, in light and dark, and on a phone (the iOS Simulator's Safari is WebKit, like the GitHub app). Watch the whole loop.
