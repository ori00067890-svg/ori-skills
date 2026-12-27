# Step 3: Phases

Goal: split the spec so that each phase is built by one agent with a clean context, in one pull request.

If the table in `progress.md` already lists the phases, their files are complete: go straight to the approval stop.

## Cut the phases

- **Whole slices.** Each phase delivers something that works and can be checked alone, not one layer such as "all the database code".
- **One sitting.** An agent can read, build and test it without filling its context. If you doubt it, split.
- **Always safe to merge.** After each merge, main works and the tests pass.
- **Few phases.** Every phase costs a builder and a review. Do not split what belongs together.
- **Honest dependencies.** B depends on A only if B needs A's result, or both change the same files. Phases with no dependency run in parallel, so they must not touch the same files.
- **Agree on seams.** When phases meet, write the exact shared name, format or signature into the spec's Decisions, as your call, and show it at the approval stop. A builder cannot ask the other builder.
- **Groundwork first.** Project setup, or cleanup that makes the rest easy, belongs in the first phase that needs it.

## Cut the tasks

Tasks are very small: one behaviour or change, with its own check. Usually 3 to 8 per phase; more means the phase is too big. Say what must be true, not how to write the code. "Handle errors" is not a task. "An empty file exits with code 2 and a message" is.

If the project already has a plan, such as `docs/PHASE5.md`, do not wrap a whole document in one phase. "Work through steps 0 to 7" is eight tasks or more, not one. Cut phases from its steps, and in each contract name only the steps that phase does.

## Template: `02-phases/<NN>-<name>/CONTEXT.md`

Paths are relative to the project root. List only what the builder needs, because it reads only what is listed.

```markdown
# Phase <NN>: <Name>

<One sentence: what works after this phase that did not work before.>

## Inputs
| Read | Why |
|---|---|
| `.work/<feature>/01-plan/spec.md` | The whole picture. This phase covers R1, R3. |
| `.work/<feature>/02-phases/01-<name>/output/summary.md` | What phase 01 built (only if this phase depends on it) |
| `src/example.py` | Existing code this changes |
| Standards: general, security, python | Rules for this code |

## Process
- [ ] 1. <Task>. Check: <command or behaviour that proves it>
- [ ] 2. ...

## Not in this phase
What a builder might be tempted to add, and which phase owns it.

## Outputs
| Deliver | Where |
|---|---|
| Code and tests | One pull request |
| Report: what was built, what differs from the plan, what the next phase must know | Last message to the manager, who saves it as `output/summary.md` |
```

Standards are named, not linked: `general` always, `security` when the phase handles input, secrets, network or permissions, and one per language used. They ship with this plugin, and the build step finds them. Name only files that exist in the plugin's `standards/` folder. If a language has none, tell Ori.

Put order and status only in `progress.md`, one row per phase. Write these rows last, after all phase files exist:

```markdown
| 01-parse-log | none | pending | |
| 02-report | 01 | pending | |
```

## Check it yourself

- Every requirement in the spec belongs to a phase, and no task goes beyond the spec.
- Every dependency exists, and there are no circles.
- No two phases that can run together change the same file.
- Names and formats match across phases.

## Stop: approval

Send Ori:

1. A numbered list of phases. For each: what works when it is done, what it waits for, and how many tasks it has
2. Which phases run in parallel
3. Any decision you added to the spec in this step
4. The path to the phases folder
5. A clear question: approve, or merge, split or reorder something?

End your turn. On changes, update the files and ask again.

## After approval

1. Set `Stage: ready`.
2. Create or update `.work/CONTEXT.md`:

   ```markdown
   # Work

   | Feature | What it is | Folder |
   |---|---|---|
   | <name> | <one line> | `.work/<feature>/` |

   Start with the feature's `progress.md`. To build a phase, read that phase's `CONTEXT.md` and only what it lists.
   ```

3. Make sure the project's `CLAUDE.md` has the line `Planned work: see .work/CONTEXT.md`. If there is no `CLAUDE.md`, create one with one sentence on what the project is, and that line. Change nothing else in it.
4. Tell Ori in one or two lines that the plan is ready, that nothing was committed, and that the next command is `/ori:build`, or `/ori:build-auto` to have review fixes made automatically. Do not start building.
