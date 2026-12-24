# ori-skills

Ori's personal workflow for Claude Code.

| Command | Does | Status |
|---|---|---|
| `/ori:plan` | Interview, spec, split into phases | Ready to try |
| `/ori:build` | A clean agent per phase, then review | Planned |
| `/ori:build-auto` | Same, with one automatic round of fixes | Planned |
| `/ori:quick` | Short track for small changes | Planned |
| `/ori:retro` | Short periodic review of the work log | Planned |

## Install

Needs Git, and access to this private repository. In Claude Code:

```
/plugin marketplace add https://github.com/ori00067890-svg/ori-skills.git
/plugin install ori@ori-skills
/reload-plugins
```

If the first line fails on access, run `git ls-remote https://github.com/ori00067890-svg/ori-skills.git` in a terminal, sign in once in the window that opens, and try again.

## Update

In a terminal, then start a new Claude Code session:

```
claude plugin marketplace update ori-skills
claude plugin update ori@ori-skills
```

## Use

In the project folder: `/ori:plan <your idea>`. To continue a plan later, run `/ori:plan` again.
