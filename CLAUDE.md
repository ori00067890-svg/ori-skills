# ori-skills

A Claude Code plugin named `ori`. This repository is also its marketplace.

| Folder | Holds |
|---|---|
| `skills/<name>/SKILL.md` | One skill: a short router. Its details sit in files beside it and are read only when needed. |
| `standards/` (planned) | Code rules, one file per topic or language |
| `agents/` (planned) | Builder and reviewers |

## Rules for changes

- Low context use comes first. A line that does not change what the model does is deleted.
- Commands that Ori starts have `disable-model-invocation: true`, so they cost nothing until used.
- `${CLAUDE_SKILL_DIR}` works only inside `SKILL.md`, not in the files it points to.
- Files in English. Skills speak to Ori in Hebrew.
- No `version` field in the manifests: every commit is then a new version.
- Text adapted from others is credited in `THIRD_PARTY_NOTICES.md`. Take only ideas, never text, from `trailofbits/skills` (CC BY-SA 4.0).
- Before pushing, run `claude plugin validate .`
