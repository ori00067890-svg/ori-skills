# ori-skills

A Claude Code plugin named `ori`. This repository is also its marketplace.

| Folder | Holds |
|---|---|
| `skills/<name>/SKILL.md` | One skill: a short router. Its details sit in files beside it and are read only when needed. |
| `skills/build/flow.md` | The build and review flow, shared by `build`, `build-auto` and `quick` |
| `skills/build/split.md` | How an agent splits a phase that is too big, just before it is built |
| `standards/<name>.md` | Code rules, one file per topic or language. Phase contracts list them by name. |
| `agents/` | `builder` and `reviewer`. The reviewer does the spec job, the code job, or both. |

## Rules for changes

- Low context use comes first. A line that does not change what the model does is deleted.
- Commands that Ori starts have `disable-model-invocation: true`, so they cost nothing until used.
- `${CLAUDE_SKILL_DIR}` and `${CLAUDE_PLUGIN_ROOT}` work only inside `SKILL.md`, not in the files it points to.
- To add a language, add `standards/<language>.md`. Nothing else changes.
- Everything is in English: files, and what skills say to Ori. The terminal cannot show Hebrew.
- No `version` field in the manifests: every commit is then a new version.
- Text adapted from others is credited in `THIRD_PARTY_NOTICES.md`. Take only ideas, never text, from `trailofbits/skills` (CC BY-SA 4.0).
- Before pushing, run `claude plugin validate .`
