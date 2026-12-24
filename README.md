# ori-skills

Ori's personal workflow for Claude Code: plan an idea properly, build it in phases with clean-context agents, review it, and merge only what Ori approves.

It is a Claude Code plugin. Skills load only when they are used, so the plugin adds almost nothing to the context of a normal session.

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

If the first line fails on access, sign in to GitHub once in a terminal and try again:

- Ubuntu: `sudo apt install gh`, then `gh auth login` (choose HTTPS), then `gh auth setup-git`
- Windows: `git ls-remote https://github.com/ori00067890-svg/ori-skills.git`, and sign in in the window that opens

Install once on each machine you work on.

## Update

In a terminal, then start a new Claude Code session:

```
claude plugin marketplace update ori-skills
claude plugin update ori@ori-skills
```

## Use

In the project folder, run `/ori:plan <your idea>`. It:

1. Interviews you in rounds of numbered questions, each with a recommended answer
2. Writes a spec and **stops for your approval**
3. Splits the spec into phases and **stops for your approval**

It writes only Markdown files, no product code, and commits nothing. To continue an unfinished plan, run `/ori:plan` again.

The files it creates in your project:

```
CLAUDE.md                          short, points to .work/CONTEXT.md
.work/
├── CONTEXT.md                     list of planned features
└── <feature>/
    ├── progress.md                stage, phase order and status
    ├── 01-plan/spec.md            what is built and why
    └── 02-phases/<NN>-<name>/
        └── CONTEXT.md             what one agent reads, does and delivers
```

You can edit any of them between steps. The next step uses your version.

## Credits

Built on ideas from several open source projects. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
