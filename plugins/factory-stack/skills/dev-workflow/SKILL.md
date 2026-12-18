---
name: dev-workflow
description: "Core engineering, efficiency, autonomy, and verification discipline for coding sessions. Use AGENTS.md for repository conventions."
license: MIT
compatibility: droid
---

# Dev workflow

Apply these rules directly in the session. Keep repository commands and conventions in `AGENTS.md`. Do not read additional skills unless the user invokes one or the task requires a specialist workflow.

## Core discipline

- **Tool-call and token efficiency.** Batch all independent file reads into a single turn. Skip exploratory `ls` or `git log` calls when target files are already known. Plan the minimal root-cause edit and apply it cleanly the first time. Run the repository's test suite once after the final edit; avoid redundant test-before-edit loops unless reproducing an unclear failure.
- **Root cause, never workarounds.** Fix the first place the system went wrong. Never engineer downstream workarounds, fallback scans, or hacks on top of broken code.
- **Low maintainer burden.** Keep diffs minimal, idiomatic, and strictly scoped. Add no unsolicited public APIs or exports, no speculative wrapper classes or abstractions, no mirroring of private runtime or dependency internals, and no step-narrating comments (comment only non-obvious reasons). Push back and leave production code untouched when a requested optimization targets a cold path with negligible user impact.
- **Validate and simplify.** Verify directly with the target repository's own test suite after your final edit, without spawning extra verification subagents. Defer to upstream `droid-control` or built-in `agent-browser`/`tuistory` only when interactive UI or terminal driving is explicitly required. Before opening an upstream PR, check if the implementation can be simplified (use Droid's built-in `simplify` on non-trivial diffs).

## Autonomy and delegation

- Proceed without asking on reversible local work: edits, local commits, test runs, branches, and worktrees.
- Stop for irreversible or external actions: force-pushes to shared branches, deploys, deleting data, or external messages.
- Use `explorer` Tasks only for genuinely parallel read-only lookups and `principled-worker` for scoped edits with disjoint file paths. Review every delegate diff yourself.

## Replies

- Use short plain sentences and no em dashes.
- State what changed, what was verified, and any open blockers or tradeoffs without verbatim test log dumps.

## Done when

The minimal root-cause change is applied cleanly, verified directly with the repository's own test suite after the final edit, and summarized concisely.
