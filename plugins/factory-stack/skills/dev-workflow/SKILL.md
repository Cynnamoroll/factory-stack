---
name: dev-workflow
description: "Apply core coding discipline, minimal root-cause fixes, batched reads, and direct/pre-push verification on code changes. Do not load specialist skills unless triggered."
license: MIT
compatibility: droid
acp-default: true
---

# Dev workflow

Apply on code changes; read `AGENTS.md` if present.

## Core discipline

- **Batching and lean diffs.** Batch independent reads (config, sources, callers, tests) and edits in parallel turns. Skip pre-edit test loops and extra `ls`/`git` calls. Patch broken lines in place (no verbose rewrites); keep tests brief (compact assertions/table in existing test file).
- **Reuse existing helpers.** Search `utils/`, `helpers/`, and sibling modules in your initial parallel pass; reuse them before writing new logic.
- **Root cause, low burden.** Fix the first failure point; no workarounds, unsolicited exports, speculative wrappers, internal mirrors, or narrating comments (only non-obvious reasons).
- **Verify and pre-push gate.** Run direct test command (script body in `package.json`/config, no broken wrappers) and local repo checks (lint, format, typecheck, shell syntax) once after final edit, then stop on pass. No verify subagents (`droid-control`/`agent-browser`/`tuistory` for UI/TUI only). Before opening a PR or pushing upkeep commits/rebases to an open PR (including `fix-pull-request` follow-ups): inspect full surrounding context (never skim diffs in isolation), run `/review` on `git diff <base>...HEAD` (or in single-agent/ACP without `/review`, a **hostile line-by-line diff audit** against `<base>`: trace changed functions on concrete multi-item/boundary/empty/non-default inputs; check field-dropping, backwards-compatible defaults, sibling/doc/changeset drift, dead code, duplication, async/lock/error/shell/boundary invariants), fix findings with real-path tests, run `simplify` on non-trivial diffs, and re-verify repo checks on final `HEAD`.

## Invariants

- **Logic, ordering, and Unicode.** Check comparison/sort direction, newest-vs-oldest selection, half-open/RTL layout bounds, atomic compound UI/undo state, and **grapheme clusters** (`Intl.Segmenter`/iterator, never UTF-16 slices or raw code points splitting combining accents/emoji).
- **Async lifecycle and locks.** Propagate generation/cancellation through shared workers and `busy`/lock gates so superseded work never overwrites state or blocks later calls.
- **Error honesty.** Never swallow required-step errors in empty `catch` or return `ok: true` on failure; isolate best-effort migrations/hooks from aborting queues.
- **Write safety and drift.** Preserve unknown fields, optional properties, comments, formatting, and backwards-compatible defaults on renames, exports, and read-modify-write paths; keep previews side-effect free; validate batch writes upfront or roll back atomically; sync sibling consumers, docs, and changesets.
- **Canonical boundaries.** Never lexically collapse `..` (`resolve`/`normalize`) before resolving symlinks and raw segments; reject unexpected URI parts (query, fragment, userinfo, host, port) for path-only inputs; check empty/root, escape/entity, and precedence boundaries.
- **Falsifiable tests.** Test real production paths on failure, race, and boundary inputs without mocking logic under test.

## Playbooks

- **Bug/feature:** Confirm path, patch minimally, add compact tests, verify once.
- **Cold-path/perf:** Check user impact; push back if cost > benefit.

## Specialist skills

`engineering-principles` (design/concurrency), `check-blast-radius` (outside-diff), `explain-how` (walkthrough), `explain-why` (rationale), `vet-measurement` (benchmarks), `tighten-prose` (docs/PR), `add-guardrail` (recurring bugs), `ship-pr` (PRs/upkeep).

## Autonomy, delegation, replies

- Proceed on reversible local work (edits, tests; commits in Droid, unstaged in ACP); stop for irreversible/external actions (force-push, deploy, deletes, posts).
- Delegate sparingly: `explorer` (read-only), `principled-worker` (disjoint edits; review diffs).
- Reply in short plain sentences, no em dashes, no verbatim test logs.
