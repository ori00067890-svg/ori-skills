# Step 2: Spec

Goal: one file that explains what is being built and why. Every builder and reviewer reads all of it, so every line must earn its place. Aim for under 150 lines.

## Template: `01-plan/spec.md`

Drop a section that has nothing to say.

```markdown
# <Feature>

## Purpose
The problem, who has it, and how we know it is solved.

## Behaviour
Numbered requirements (R1, R2, ...). Each one can be checked by running something.
Include the failure cases. Use exact values, not "fast" or "large".

## Out of scope
What was considered and left out.

## Decisions
| Decision | Why | By |
|---|---|---|
| ... | ... | Ori / Claude |

## Constraints
Languages, versions, platforms, existing code to fit, security rules.

## Testing
The behaviours that must have tests.

## Open questions
Only while drafting. Must be gone before approval.
```

Describe results, not code. Name a file or show a snippet only when it is itself a decision, such as an output format.

## Template: `progress.md`

```markdown
# Progress: <Feature>

Stage: interview

| Phase | Depends on | Status | PR |
|---|---|---|---|
```

`Stage` is one of `interview`, `spec-review`, `phase-review`, `ready`, and `done` once everything is merged. The table stays empty until step 3.

## Check it yourself

Read the spec as a builder who never saw this conversation:

- Is everything Ori asked for there, and nothing Ori did not ask for?
- Can a requirement be read two ways? Do two of them conflict?
- Is every choice Ori did not make marked `Claude`?

Fix what you find. If only Ori can answer it, ask before continuing.

## Stop: approval

Set `Stage: spec-review`. Send Ori, in Hebrew:

1. What will be built, in up to 10 short lines
2. What is out of scope
3. The calls you made on your own, so Ori can object
4. The path to the file
5. A clear question: approve, or change something?

End your turn. On changes, update the file, say what changed, and ask again. On approval, set `Stage: phase-review` and go to step 3.
