# CLAUDE.md

Guidance for Claude Code (claude.ai/code) when working in this repository.

## Repository Status

**This repository is currently empty.** As of the latest commit, the only tracked files are:

- `README.md` — contains just the repository name and the string `TPUtest`
- `CLAUDE.md` — this file

There is no source code, build configuration, package manifest, test suite, or
directory structure yet. The single commit on `main` is an `Initial commit`.

If you have been asked to perform code-related work (read, modify, debug, or
explain code), **stop and confirm with the user** — there is nothing here to
operate on. The user may have intended to:

1. Push their working code to this branch/repo before asking, or
2. Have you scaffold a new project from scratch.

Either way, ask before assuming.

## Apparent Project Intent

Based on the repository name `10TPU_V5.30-add-IOread-SPI-260301` and the
"TPUtest" tagline in the README, this repo appears to be intended for:

- **Domain:** TPU (likely a hardware Test Processing Unit or similar test
  fixture, not Google's Tensor Processing Unit — the version-style name
  `V5.30` and `SPI` suggest embedded/hardware testing)
- **Feature in flight:** Adding an "IO read" capability over SPI (Serial
  Peripheral Interface)
- **Versioning convention in name:** `V<major>.<minor>` plus a date-style
  suffix `260301` (likely YYMMDD = 2026-03-01)

Treat the above as inference only — confirm with the user before encoding any
of it as fact in code or documentation.

## Branching & Workflow Conventions

The repository has the following branches:

- `main` — base branch
- `claude/add-claude-documentation-zT1Jw` — the working branch for
  Claude-authored documentation changes (this branch follows the
  `claude/<short-description>-<suffix>` pattern)

When developing here:

1. Develop on a designated feature branch, never directly on `main`.
2. Use `git push -u origin <branch-name>` for the first push.
3. Do **not** open pull requests unless the user explicitly asks.
4. Keep commit messages concise and descriptive of the *why*, not just the
   *what*.

## When Code Is Added

Once the repo has actual source code, this file should be updated to document:

- Build / install / run commands
- Test invocation
- Lint / format commands
- High-level architecture (modules, hardware abstractions, SPI driver layout,
  IO-read flow, etc.)
- Any hardware setup or external tooling required for testing
- Coding conventions in use (language, style guide, naming)

Until then, this section is intentionally a placeholder. Update it in the same
PR that introduces the first real code so the documentation lands with the
behavior it describes.
