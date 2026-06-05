# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a practice repository (`claudecode-practice`) for learning GitHub CLI workflows and Pull Request operations with Claude Code. There is no build system, test suite, or application code — the repository exists purely for Git/GitHub workflow practice.

## Workflow

The intended development loop:
1. Clone the repository
2. Create a branch
3. Make changes and commit
4. Open a Pull Request via `gh pr create`

## Allowed Commands

The project's `.claude/settings.local.json` pre-approves the following without prompting:
- `gh auth *` — GitHub CLI authentication commands
- `gh pr *` — Pull Request operations (create, list, view, merge, etc.)

## Key Tools

- **GitHub CLI (`gh`)** — primary tool for interacting with GitHub. Use `gh pr create`, `gh pr list`, `gh pr view`, etc.
- No package manager, build step, lint, or test commands exist in this repo.
