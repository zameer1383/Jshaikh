# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository status

This repository is currently empty. It contains only a single-line `README.md` (`# Jshaikh`) and no source code, configuration, build system, dependencies, or tests.

There is therefore nothing meaningful to document yet about:

- Build, lint, or test commands (none exist)
- Code architecture or module layout (no code)
- Project conventions (none established)

## When code is added

Once real code lands, update this file with:

1. The actual commands needed to install dependencies, build, lint, run, and execute a single test for the chosen toolchain.
2. The high-level architecture — the pieces that only become clear by reading multiple files together (e.g. how modules communicate, where the entry points are, what the data flow looks like).
3. Any project-specific conventions a future Claude Code session would not infer from the code alone.

Until then, treat the repo as a blank slate and ask the user what they want to build before scaffolding anything.

## Branching

Per the active task instructions, development work should happen on the branch `claude/add-claude-documentation-Swg2j` and be pushed there with `git push -u origin claude/add-claude-documentation-Swg2j`. Do not push to `main` without explicit permission.
