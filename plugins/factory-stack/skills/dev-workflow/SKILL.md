---
name: dev-workflow
description: "Apply core coding discipline, minimal root-cause fixes, batched reads, and direct repo-test verification on code changes. Do not load specialist skills unless their trigger applies."
license: MIT
compatibility: droid
acp-default: true
---

# Dev workflow

Apply on code changes; repo commands live in `AGENTS.md`.

## Core discipline

- **Batching and lean diffs.** Batch independent reads (manifest/config, sources, sibling consumers, tests) and independent edits each in one parallel turn. Run the direct test command (script body in `package.json` or config, avoiding broken wrapper fallbacks) once after the final edit, then stop immediately on pass. Skip pre-edit test loops and extra `ls`, `git log`, `git status`, or `git diff` calls. Keep code/test diffs proportional: patch only broken lines in place (no verbose helpers or multi-line rewrites). Keep new tests brief: compact single-line assertions or a small table/loop in an existing test file, no boilerplate.
- **Reuse existing helpers.** Search `utils/`, `helpers/`, and sibling modules in your initial parallel read/search pass; reuse repo utilities before writing new logic.
- **Root cause, low burden.** Fix the first failure point; no workarounds, unsolicited exports, speculative wrappers, internal mirrors, or narrating comments (only non-obvious reasons).
- **Verify directly.** No verification subagents (`droid-control`/`agent-browser`/`tuistory` for UI/TUI only). Use `simplify` on non-trivial diffs and `/review` for PRs.

## Correctness invariants

- **Async lifecycle and locks.** When newer work cancels/supersedes in-flight work, propagate generation/cancellation into shared workers and `busy`/lock gates so stale work never overwrites newer state or blocks later calls. Update sibling consumers, defaults, and docs together.
- **Error honesty.** Never swallow required-step errors in empty `catch` blocks or report `ok: true` when a step failed; keep best-effort migrations and optional hooks from aborting unrelated work or queues.
- **Write safety.** Preserve unknown fields, comments, and formatting on read-modify-write paths; keep previews side-effect free. Validate batch inputs upfront or roll back partial writes on error so prior valid state stays intact on malformed input, parse, or IO failure.
- **Canonical boundaries.** For path/URI containment, never lexically collapse `..` (`resolve`/`normalize`) before resolving symlinks or validating raw segments; reject unexpected URI parts (fragment, query, userinfo, remote host, port) when only a path is valid. Check empty/root, Unicode/escape/entity, and precedence boundaries.
- **Falsifiable tests.** Test real production paths on failure, race, and boundary inputs without mocking logic under test.

## Playbooks

- **Bug/feature:** Confirm path, patch minimally, add compact tests, verify once.
- **Cold-path/perf:** Check user impact; push back if cost > benefit.

## Specialist skills

`engineering-principles` (design/concurrency), `check-blast-radius` (outside-diff), `explain-how` (walkthrough), `explain-why` (rationale), `vet-measurement` (benchmarks), `tighten-prose` (docs/PR), `add-guardrail` (recurring bugs), `ship-pr` (PRs).

## Autonomy, delegation, replies

- Proceed on reversible local work (edits, tests; commits in Droid, unstaged in edit-only ACP). Stop for irreversible/external actions (force-push, deploy, deletes, external posts).
- Delegate sparingly: `explorer` (read-only lookups), `principled-worker` (disjoint edits; review diffs).
- Reply in short plain sentences, no em dashes, no verbatim test logs.
