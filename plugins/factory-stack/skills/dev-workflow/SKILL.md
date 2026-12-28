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

- **Batching and lean diffs.** Batch independent reads (config, sources, callers, tests) and edits in parallel. Skip pre-edit test loops and extra `ls`/`git` calls. Patch in place (no rewrites); keep tests compact in existing test files.
- **Reuse helpers.** Search `utils/`, `helpers/`, and sibling modules in the first pass; reuse before writing new logic.
- **Root cause, low burden.** Fix the first failure point; no workarounds, unsolicited exports, speculative wrappers, internal mirrors, or narrating comments (why only).
- **Verify and pre-push gate.** Run direct tests (`package.json`/config command, no broken wrappers) and local repo checks (lint, format, typecheck, shell syntax) once after final edit; stop on pass. No verify subagents (`droid-control`/`agent-browser`/`tuistory` for UI/TUI only). Before PR open or pushing upkeep/merge/rebase (including `fix-pull-request`): read surrounding context (never skim diffs alone), run `/review` on `git diff <base>...HEAD` (or without `/review`, **hostile line-by-line diff audit** vs `<base>`: trace changed functions on multi-item/boundary/empty/non-default inputs; check field-dropping, compat defaults, sibling/doc/changeset drift, dead code, duplication, async/lock/error/shell/boundary invariants), fix findings with real-path tests, run `simplify` on non-trivial diffs, and re-verify on final `HEAD`.

## Invariants

- **Logic, ordering, Unicode.** Check comparison/sort direction, newest-vs-oldest, half-open/RTL layout bounds, atomic compound UI/undo state, and **grapheme clusters** (`Intl.Segmenter`/iterator, never UTF-16 slices or code points splitting combining accents/emoji).
- **Async and locks.** Propagate generation/cancellation through shared workers and `busy`/lock gates so stale work never overwrites state or blocks later calls.
- **Error honesty.** Never swallow required-step errors in empty `catch` or return `ok: true` on failure; isolate best-effort migrations/hooks from aborting queues.
- **Write safety and drift.** Preserve unknown fields, optional props, comments, formatting, and compat defaults on renames, exports, and read-modify-write; keep previews side-effect free; validate batch writes upfront or roll back atomically; sync sibling consumers, docs, changesets.
- **Canonical boundaries.** Never lexically collapse `..` (`resolve`/`normalize`) before symlink/raw-segment checks; reject unexpected URI parts (query, fragment, userinfo, host, port) on path-only inputs; check empty/root, escape/entity, precedence bounds.
- **Falsifiable tests and merges.** Test real paths on failure, race, and boundary inputs; never mock logic under test, mask failures with temp `PATH` binaries/shims, or resolve conflicts via blind `--ours`/`--theirs` drops.

## Playbooks

- **Bug/feature:** Confirm path, patch minimally, add compact tests, verify once.
- **Cold-path/perf:** Check user impact; push back if cost > benefit.

## Specialist skills

`engineering-principles` (design/concurrency), `check-blast-radius` (outside-diff), `explain-how` (walkthrough), `explain-why` (rationale), `vet-measurement` (benchmarks), `tighten-prose` (docs/PR), `add-guardrail` (recurring bugs), `ship-pr` (PRs/upkeep).

## Autonomy, delegation, replies

- Proceed on reversible work (edits, tests; commits in Droid, unstaged in ACP); stop for irreversible/external actions (force-push, deploy, delete, post).
- Delegate sparingly (`explorer` read-only; `principled-worker`/external harness for edits): allow read-only inspection and local test/lint in `cwd` (forbid git/external mutations, not local checks); always run local repo checks + `/review` on the returned diff (`git diff <base>...HEAD` / working tree) in parent before commit/push (especially on zero-shell returns).
- Reply in short plain sentences, no em dashes, no verbatim test logs.
