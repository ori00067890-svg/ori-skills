---
name: quick
description: Short track for a small change. A few questions, one builder, one review.
argument-hint: "<the change>"
disable-model-invocation: true
---

# Quick

Change: $ARGUMENTS

`<plugin>` means `${CLAUDE_PLUGIN_ROOT}`. Talk to Ori in English, even if Ori writes in Hebrew: the terminal cannot show Hebrew. Use plain words. Files and pull requests are in English too.

## 1. Understand

Look at the code the change touches. If it needs several pull requests, or decisions with wide effects, recommend `/ori:plan` and stop.

In one message, say what you understood in one or two lines, and ask up to 3 numbered questions, each with a recommendation, worded so that "yes" accepts it. Ask only what changes the result. End your turn. The answer is the approval to build. If nothing is open, say what you are going to do and continue.

## 2. Write the contract

Save `.work/quick/<name>/CONTEXT.md`:

```markdown
# Quick: <Name>

<What will be different, and why.>

## Inputs
| Read | Why |
|---|---|
| Standards: general, <security>, <language> | Rules for this code |

## Process
- [ ] 1. <Task>. Check: <what proves it>

## Not in this change
...
```

Usually 1 to 4 tasks. `security` is listed when the change handles input, secrets, network or permissions.

## 3. Build and review

Read `${CLAUDE_PLUGIN_ROOT}/skills/build/flow.md` and follow it for this single piece of work, in fix mode **ask**, with these differences:

- There is no `progress.md`. Keep a `Status:` and `PR:` line at the top of the contract instead.
- From section 1, do only the check of git, GitHub and `gh`. From section 2, skip the size check. If the builder answers `BLOCKED: too big`, recommend `/ori:plan` and stop.
- The working branch is `quick/<name>`.
- Start one `ori:reviewer`, not two, with `Job: both`. It reads the contract and the standards files.
- After the merge, add the log entry as `quick/<name>`.
