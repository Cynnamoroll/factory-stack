---
name: dev-workflow
description: "Apply core coding discipline, minimal root-cause fixes, batched reads, and direct repo-test verification on code changes. Do not load specialist skills unless their trigger applies."
license: MIT
compatibility: droid
acp-default: true
---

# Dev workflow

Apply these rules directly on code changes. Keep repository commands and conventions in `AGENTS.md`. Do **not** read other skills on routine coding tasks unless a specialist trigger below explicitly matches.

## Core discipline

- **Tool-call and token efficiency.** Batch all independent file reads into a single turn. Skip exploratory `ls` or `git log` calls when target paths are already known. Plan the minimal root-cause edit and apply it cleanly the first time. Run the repository's test suite once after the final edit; avoid redundant test-before-edit loops unless reproducing an unclear failure.
- **Root cause, never workarounds.** Fix the first place the system went wrong. Never engineer downstream workarounds, fallback scans, or hacks on top of broken code.
- **Low maintainer burden.** Keep diffs minimal, idiomatic, and strictly scoped. Add no unsolicited public APIs or exports, no speculative wrapper classes or abstractions, no mirroring of private runtime or dependency internals, and no step-narrating comments (comment only non-obvious reasons). Push back and leave production code untouched when a requested optimization targets a cold path with negligible user impact.
- **Verify directly.** Verify with the target repository's own test suite after your final edit without spawning extra verification subagents. Defer to Factory's built-in `droid-control`, `agent-browser`, or `tuistory` only when interactive UI or terminal driving is explicitly required. Before opening an upstream PR, check if the diff can be simplified (use Factory's built-in `simplify` on non-trivial diffs and `/review` for diff review).

## Playbooks

- **Bug fix:** Reproduce or confirm the exact failure path, fix the root cause with the minimal change, add a focused regression test asserting observable behavior, and run the repo test suite after your final edit.
- **Feature or refactor:** Inspect target modules and callers in one batched read, keep the design minimal and repo-native (no unsolicited exports or wrapper layers), add focused tests, and simplify the diff before shipping.
- **Cold-path or perf request:** Check whether the path actually matters to users before editing; push back with concrete evidence if maintenance cost outweighs user impact.

## Specialist skills (invoke only when triggered)

`engineering-principles` (non-trivial architecture/data-model/concurrency/migration decisions), `check-blast-radius` (breakage outside the diff), `explain-how` (read-only code walkthrough), `explain-why` (git/PR rationale history), `vet-measurement` (auditing benchmark claims), `tighten-prose` (human-facing docs/READMEs/RFCs/PR prose), `add-guardrail` (structural prevention of recurring mistakes), `ship-pr` (explicit PR prep/opening).

## Autonomy, delegation, and replies

- Proceed on reversible local work (edits, local test runs, and local commits or branches when running natively in Droid; when running inside an edit-only external ACP harness, leave edits in the working tree for Droid to review and commit). Stop for irreversible or external actions (force-pushes, deploys, deleting data, external messages).
- Delegate only when clearly warranted: built-in `explorer` for parallel read-only lookups, `principled-worker` for disjoint scoped edits (review every diff yourself).
- Reply in short plain sentences with no em dashes and no verbatim test log dumps.
