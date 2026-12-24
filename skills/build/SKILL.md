---
name: build
description: Build an approved plan. A clean agent per phase, one pull request each, one review, and Ori decides what to fix.
argument-hint: "[feature]"
disable-model-invocation: true
---

# Build

Feature: $ARGUMENTS

`<plugin>` means `${CLAUDE_PLUGIN_ROOT}`.

Read `${CLAUDE_PLUGIN_ROOT}/skills/build/flow.md` and follow it.

Fix mode: **ask**. Ori decides which findings are fixed.
