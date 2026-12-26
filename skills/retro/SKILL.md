---
name: retro
description: Short periodic check of the work logs. Suggests up to 5 improvements to the skills, including what to remove.
disable-model-invocation: true
---

# Retro

Find what slows the work down or adds nothing, at a very low cost. Talk to Ori in English, even if Ori writes in Hebrew: the terminal cannot show Hebrew.

## 1. Read only the logs

Logs are `.work/log.md` in this project and in the folders beside it:

```
find "$(dirname "$PWD")" -maxdepth 3 -path '*/.work/log.md'
```

From each, read only what comes after its last `--- retro` line, and at most the last 100 lines. Do not open conversations, code, pull requests or specs. If one entry is serious and unclear, you may open that phase's `output/review.md`. Two such files at most.

With no new entries, say so in one line and stop.

## 2. Look for patterns

- The same trouble more than once
- Phases that needed several builders, or got blocked: was the plan unclear or the phase too big?
- Findings Ori keeps skipping: a rule that should go
- Things Ori keeps correcting: a rule that is missing
- What went faster or better than usual, and why

One bad day is not a pattern. Say when the evidence is thin.

## 3. Suggest

Up to 5 suggestions, most useful first, 2 lines each: what happened and how often, then the exact change and the file it belongs to. Prefer removing or shortening a rule to adding one. If all is well, say so and suggest nothing.

End with one question about which to apply, and end your turn.

## 4. Apply only what Ori approved

- **Skills and standards** live in the `ori-skills` repository, not in the installed copy, which is replaced on every update. Get the address from `claude plugin marketplace list`, clone it to a temporary folder, make the change on a branch, run `claude plugin validate .`, and open one pull request. Ori merges it.
- **One project only:** change that project's own files.

Then add `--- retro <date>` as the last line of each log you read. Add it also when nothing was approved, so the same entries are not read again.
