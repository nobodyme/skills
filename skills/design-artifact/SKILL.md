---
name: design-artifact
description: How to brainstorm, suggest or compare designs in an artifact (a hosted HTML page), with before/after frames and a pick-any-options comparison. Use whenever we brainstorm a design, I ask for design suggestions or variations, or you are about to build a before/after or comparison artifact for how an app or site looks.
---

# Design artifacts

## Brainstorming and suggestions

- When we brainstorm a design, make an artifact that shows the before and after with options and your recommendation, then build it based on my suggestions.
- Use a plain HTML artifact, never artboards (an artifacts server's Design canvas), even if its guide suggests them: the comparison below doesn't fit a canvas.
- When I ask for design suggestions, check how popular products in the same space do it and include that.
- Mockups look like the real thing: use real renders or screenshots of the app or site (its own snapshot tool, a headless capture of the live page) rather than redrawing them.
- Don't leave change markers (dashed outlines, highlights, strike-throughs) on all the time; put them behind a "Highlight changes" toggle that is off by default.

## Checking it before sending

- Check that every before/after frame renders and the page can be used, not just that it loads. Pages have looked right in a small preview and broken at full screen.
- Run `node <this skill's folder>/check-artifact.mjs file://<page>/index.html <out-dir>`. It loads the page in a hidden, throwaway headless Chrome at full width (1440×900) and pane width (720×900), prints one line per size (sideways overflow and the elements causing it, script errors), saves a screenshot per size, and quits. Add `375x812` as an extra argument when the page must work on a phone. A multi-file page works by `file://` path, so no server is needed.
- Keep it cheap: read the text report, look at the full-screen screenshot, and look at the others only when their line isn't `ok` or the page has frames and controls that must fit on one screen together.
- It never opens the built-in browser pane. Open the pane only for what the script can't do (hover, scroll, copy, animation), prefer a background tab, and close every tab you opened before sending. Never leave a localhost or `file://` tab behind: the artifact link is the only thing I should need to open.

## Variations: compare anything with anything

- Every option is pickable, the original included. The original (what's live today) is one entry in the list, not a fixed column.
- A multi-select picker on the right lists every option with a checkbox, its short id (Original, N1, M3…) and its name. On a phone it becomes a sticky row of chips along the top.
- Each ticked option is a column, side by side, in the order I ticked them. Unticking removes the column. With nothing ticked, show a one-line "tick options to compare" message. Start with the original and your recommended variation ticked.
- Cases stack vertically: when the design has several cases (short / medium / long content, light / dark, states), give each case a labelled row, so every row compares that case across all the ticked columns.
- Each column header has the option's id, its name, and a folded "What changes" list that says everything it changes against the original.
- Keep the ticked options in the URL hash, joined with `-` (e.g. `#orig-n1-m3`; artifact hashes often keep only letters, digits and hyphens, so not commas), so a reload or a shared link reopens the same comparison.
- Frames look and behave like the real thing: the real fonts, real renders for the original, and live where the real one is (scroll, hover, copy). Each frame grows up to its real size, never past it, and is labelled with its % of real size. With many columns, columns keep a readable minimum width and the grid scrolls sideways.
- A section's controls (Play, Open, Hold…) sit above its frames, and the frames shrink together to the window's height, so what I press and what I watch are on screen at once.
- New variations go into the same artifact as new options in the list. Never remove existing ones unless I ask.
