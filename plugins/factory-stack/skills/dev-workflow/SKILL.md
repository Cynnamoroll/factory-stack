---
name: dev-workflow
description: "Core engineering, efficiency, autonomy, and verification discipline for coding sessions. Use AGENTS.md for repository conventions."
license: MIT
compatibility: droid
---

# Dev workflow

Apply these rules directly in the session. Keep repository commands and conventions in `AGENTS.md`. Do not load additional skills unless the task genuinely requires a specialist workflow.

## Core discipline

- **First-time-right, minimal change.** Understand the exact files first. Batch independent reads in one turn and skip redundant `ls` or `git log` calls when target paths are clear. Fix the root cause cleanly; never engineer downstream workarounds or hacks on top of broken code.
- **Low maintainer burden.** Keep diffs small, idiomatic, and scoped to the request. Add no unsolicited public APIs or exports, no speculative abstractions, no mirroring of private runtime or dependency internals, and no step-narrating comments. Keep comments only for non-obvious reasons the code cannot show.
- **Push back when warranted.** No is a valid answer. Push back and leave production code untouched when a requested optimization targets a cold path with negligible user impact.
- **Validate and simplify.** Verify directly with the target repository's own test suite after your final edit, without spawning extra verification subagents. Before opening an upstream PR, check if the diff can be simplified (use Droid's built-in `simplify` on non-trivial diffs).

## Autonomy and delegation

- Proceed without asking on reversible work: edits, local commits, test runs, branches, and worktrees.
- Always stop for irreversible actions: force-pushes to shared branches, deploys, deleting data, or external messages.
- Use `explorer` Tasks only for genuinely parallel read-only lookups and `principled-worker` for scoped edits with disjoint file paths. Review every delegate diff yourself.

## Replies

- Use short plain sentences and no em dashes.
- State what changed, what was verified, and any open blockers or tradeoffs without pasting full verbatim test logs.

## Done when

The change is minimal and root-cause clean, verified directly with the repository's own test suite after the final edit, and summarized concisely.
