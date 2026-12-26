---
name: plan
description: Interview Ori about an idea, write an approved spec, then split it into phases that clean agents can build.
argument-hint: "[idea, or the name of a plan to continue]"
disable-model-invocation: true
---

# Plan

Turn an idea into files that an agent with no memory of this conversation can build from.

Request: $ARGUMENTS

## Always

- Talk to Ori in English, even if Ori writes in Hebrew: the terminal cannot show Hebrew. Use plain words. Files are in English too.
- Ori develops but is not an engineer. Explain a technical term the first time you use it.
- Planning only. Until both approvals are in, write nothing outside `.work/`: no product code, no installs, no commits.
- Approval means Ori approved the thing you showed. "Yes" to interview questions does not approve a spec, and approving the spec does not approve the phases.
- Ori may edit any file between steps. Re-read a file before you build on it.

## Where to start

Look at `.work/` in the project root, then read only the step file you need, when you reach it.

| State | Go to |
|---|---|
| No matching plan | Step 1. If the request is empty, ask what Ori wants to build and stop there. |
| `progress.md` says `Stage: interview` | Step 1. Read the draft spec and continue from its open questions. |
| `Stage: spec-review` | Step 2, at the approval stop |
| `Stage: phase-review` | Step 3, at the approval stop |
| `Stage: ready` or `done` | Tell Ori where it stands, and ask what should change. Do not change a phase that has already started. |

The plugin's standards are in `${CLAUDE_PLUGIN_ROOT}/standards/`.

If several unfinished plans exist and the request names none, ask which one.

| Step | Read | Ends when |
|---|---|---|
| 1. Interview | `${CLAUDE_SKILL_DIR}/steps/01-interview.md` | Nothing that affects the result is open |
| 2. Spec | `${CLAUDE_SKILL_DIR}/steps/02-spec.md` | **Stop:** Ori approves the spec |
| 3. Phases | `${CLAUDE_SKILL_DIR}/steps/03-phases.md` | **Stop:** Ori approves the phases |

## Files

```
CLAUDE.md                          short, points to .work/CONTEXT.md
.work/
├── CONTEXT.md                     which feature lives where
└── <feature>/                     short lowercase-with-hyphens name
    ├── progress.md                stage, phase order and status
    ├── 01-plan/spec.md
    └── 02-phases/<NN>-<name>/
        ├── CONTEXT.md             the phase contract
        └── output/                created later, by the build
```

Each fact has one home. Other files point to it and do not repeat it.
