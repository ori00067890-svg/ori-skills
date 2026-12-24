---
name: build-auto
description: Like build, but recommended review fixes are made automatically, once. Ori still merges.
argument-hint: "[feature]"
disable-model-invocation: true
---

# Build, automatic fixes

Feature: $ARGUMENTS

`<plugin>` means `${CLAUDE_PLUGIN_ROOT}`.

Read `${CLAUDE_PLUGIN_ROOT}/skills/build/flow.md` and follow it.

Fix mode: **auto**. Findings that the review recommends fixing are fixed without asking: one review, one round of fixes, tests, stop.
