---
name: verify-macos-app
description: How to check a macOS app's behaviour in the real running app (hover, popping, timers, keys, clicks outside, menus) and trust the result. Use when a change to a Mac app affects behaviour rather than only looks, or when debugging how the running app acts.
---

# Verifying a Mac app's behaviour

Screenshots and snapshot renders aren't enough for hover, popping, timers, menus or keys.

1. **Build a debug copy and run one copy at a time.** Quit any other copy first (`pkill -x <binary>`). Menu bar and accessory apps have no Dock icon and don't show in Force Quit, and two copies can both draw on screen.
2. **Make the app log its state.** Run it with a debug flag that logs every state change to a file, and read that file rather than guessing from screenshots. If the app has none, add one.
3. **Drive it with real input when routing matters.**
   - Events posted inside the app (`NSApp.postEvent`) skip WindowServer. `CGEvent.post` from *inside* a sandboxed, ad-hoc-signed app is silently dropped. Don't use either to judge hover, global event monitors, clicks outside or menu tracking.
   - Check from an external shell process whether it may post events: `CGPreflightPostEventAccess()` and `AXIsProcessTrusted()`.
   - When it may, drive the real pointer from a standalone Swift CLI with `CGEvent.post(tap: .cghidEventTap)`, finding the app's windows and pop-up menus with `CGWindowListCopyWindowInfo`.
   - For continuous sweeps (menu tracking, 120 Hz trackpad cadence), run at `QOS_CLASS_USER_INTERACTIVE` and pace with `mach_wait_until`. `usleep` timer coalescing leaves gaps that hide starvation bugs.
   - If the shell lacks permission, ask me to grant it, or fall back to computer use.
4. **Validate the harness before trusting a pass.**
   - Reproduce the bug with the fix off first; a same-binary A/B toggle is best. If the unfixed build looks fine too, the harness is broken: debug it before trusting the fix.
   - When an action silently does nothing, check the app's log, whether the screen is locked (`CGSessionCopyCurrentDictionary()`, `CGSSessionScreenIsLocked`), the frontmost app (`NSWorkspace.shared.frontmostApplication`), and whether the window is on the active Space (`isOnActiveSpace`).
5. **Don't lean on me to test.** Do the check yourself; ask me only for a permission or a step your tools can't do.
6. **When you're done,** quit your debug copy and relaunch the installed app if there is one, unless I ask you to leave yours running.
