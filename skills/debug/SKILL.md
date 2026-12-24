---
name: debug
description: Find the root cause before fixing. Use when there is a bug, a failing test, a crash, or behaviour nobody can explain.
---

# Debug

Do not change code to fix the problem until you can explain the cause.

1. **Read.** Read the whole error and stack trace. Check what changed recently.
2. **Reproduce.** Find one command that fails because of this exact problem, and run it. Make it fast and repeatable. For a problem that comes and goes, loop it until it fails often. If you cannot reproduce it, say what you tried and what you need. Do not guess.
3. **Shrink.** Remove input, settings and steps while it still fails. What is left points at the cause.
4. **Explain.** Write down the likely causes, and for each one what you would see if it were true. Test the most likely first, one change at a time. Follow a bad value back to where it was created.
5. **Fix the cause.** Turn the reproduction into a failing test, then make the smallest fix where the problem starts, not where it shows up.
6. **Confirm.** The test passes, the command from step 2 passes, and the other tests still pass. Remove every debug print.

After three fixes that did not work, stop. Your picture of the system is wrong, so go back to step 2, or report what you know and ask.

Hide secrets in any output you show. State the cause in the commit message.
