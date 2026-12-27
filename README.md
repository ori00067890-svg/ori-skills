# ori-skills

Ori's personal workflow for Claude Code: plan an idea properly, build it in phases with clean-context agents, review it, and merge only what Ori approves.

It is a Claude Code plugin. Skills load only when they are used, so the plugin adds almost nothing to the context of a normal session.

| Command | Does |
|---|---|
| `/ori:plan <idea>` | Interview, spec, split into phases |
| `/ori:build` | A clean agent builds each phase, one pull request each, then a review. You decide what to fix |
| `/ori:build-auto` | The same, with recommended fixes made automatically, once |
| `/ori:quick <change>` | Short track for a small change |
| `/ori:retro` | Reads the short work log and suggests up to 5 improvements |

Claude also uses three skills by itself when they fit: `tdd` (test first), `debug` (cause before fix) and `verify` (proof before "done").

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

1. **Plan.** In the project folder, run `/ori:plan <your idea>`. It interviews you, writes a spec and **stops for your approval**, then splits it into phases and **stops again**.
2. **Build.** Run `/ori:build`. Each phase gets a clean agent and its own pull request. Phases that do not depend on each other run together. A phase that is too big for one agent is first split into parts, such as `06a` and `06b`.
3. **Review.** Clean agents review each pull request once and post numbered findings. **You decide**, for example "fix 1 and 3".
4. **Merge.** You merge on GitHub, or tell Claude which pull request to merge. Then say "merged", and the next phases start.

You can close Claude Code at any point. Running the same command again continues from where it stopped.

Building needs a GitHub repository and the `gh` command, signed in.

The files it creates in your project:

```
CLAUDE.md                          short, points to .work/CONTEXT.md
.work/
├── CONTEXT.md                     list of planned features
├── log.md                         a few lines per phase, for retro
└── <feature>/
    ├── progress.md                stage, phase order and status
    ├── 01-plan/spec.md            what is built and why
    └── 02-phases/<NN>-<name>/
        ├── CONTEXT.md             what one agent reads, does and delivers
        └── output/                build summary and review
```

You can edit any of them between steps. The next step uses your version. `.work/` stays on your computer and is not committed.

## Add a language

Add `standards/<language>.md`. Plans list it by name, and builders and reviewers read it only when a phase uses that language.

## Credits

Built on ideas from several open source projects. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
