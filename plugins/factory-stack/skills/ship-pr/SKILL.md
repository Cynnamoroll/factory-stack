---
name: ship-pr
description: "Gate new PRs and PR upkeep pushes: shape commits, run checks, /review (or hostile audit), simplify, burden checks, and PR body. Defer CI/review thread triage and replies to fix-pull-request."
license: MIT
compatibility: droid
---

# Ship PR

Ship verified PRs and upkeep pushes readable in one minute. Defer CI/PR status, thread replies, and comment resolution to `fix-pull-request`.

## 1. Shape commits

Rebase into small, ordered commits (failing test before fix, removal before reshape); prefer narrow PRs. On PR upkeep (review/CI fixes, rebases), keep commits clean and scoped. Stage only your files (`git add <files>`). Stacks chain bases from default branch up.

## 2. Inspect full context

Batch initial reads in parallel: `git diff <base>...HEAD`, `AGENTS.md` (if present), and manifest/CI config, then full surrounding files, callers, utilities, and tests for every touched file. Match `AGENTS.md` conventions; never skim diffs in isolation.

## 3. Pre-push review, fixes, and verification

Before `gh pr create` or pushing upkeep commits/rebases (including `fix-pull-request` follow-ups), run `/review` on `git diff <base>...HEAD` in Droid, or (single-agent/ACP) a **hostile line-by-line diff audit** against `<base>` hunting every P0-P2 defect:

1. **Trace changed functions with concrete inputs.** Run modified/added functions on multi-item, boundary, empty, and non-default inputs for:
   - Wrong comparison/sort direction, newest-vs-oldest or first-vs-last bugs, off-by-one or half-open range/hit-test errors, and coordinate/layout overlap (including overlap-free RTL mirroring).
   - Text editing, cursor motion, or deletion using UTF-16 slices or code points instead of **grapheme clusters** (`Intl.Segmenter`/iterator), corrupting combining accents or emoji.
   - Non-atomic compound UI state or undo/redo transitions, or stale state on cancel, hover, or reset.
2. **Data loss, compatibility, and drift.** Check serialization, export, rename, migration, and read-modify-write paths against dropping fields, optional properties, comments, or formatting. Compare defaults, config keys, fallbacks, and public behavior to `<base>` so non-opt-in callers stay intact. Sync sibling consumers, secondary exports, README examples, comments, and changesets verbatim.
3. **Duplication, dead code, and scope.** Search repo utilities/helpers to replace duplicated logic. Remove unreachable `catch`/branches, unused imports/vars, unsolicited exports, and out-of-scope edits.
4. **Async, locks, errors, shell, and boundaries.** Propagate generation/cancellation through shared workers and `busy`/lock gates (no stale overwrites/blocks), await prerequisite init/recovery, and clean up timers/listeners/handles on teardown. Never swallow required errors in empty `catch` or return `ok: true` on failure; isolate best-effort migrations/hooks (`set -e` guards, quoted path vars); keep previews side-effect free; validate batch writes upfront or roll back atomically. Validate symlinks and raw segments before lexical `..` collapse; reject unexpected URI parts (query, fragment, userinfo, remote host, port).

**Fix, test, simplify, and verify:**

- Fix every confirmed finding and add concise regression tests on real production paths (never mock logic under test).
- Run `simplify` on non-trivial diffs; check minimal burden (no unsolicited APIs, speculative abstractions, or internal mirrors; non-obvious comments only; minimal root-cause fix).
- Run all local repo checks (tests, lint, format, typecheck, shell syntax, `AGENTS.md` rules); CI never replaces them. Use `droid-control`/`agent-browser`/`tuistory` only for uncovered UI/TUI claims. `FAIL`, `BLOCKED`, or missing checks stop the PR or push.
- Record verified SHA; after edits/rebase, verify `git diff <base>...<verdict-sha> | git patch-id --stable` matches `HEAD` or reverify.

## 4. Write or update the PR

Skip `gh pr create` on upkeep pushes (update body only if scope/verification changed). For new PRs:

- **Title:** Conventional Commits (`type(scope): subject`), imperative, no trailing period, naming a real symbol when central.
- **Body:** Short plain sentences, no em dashes. Keep non-empty `##` headings in order:
  - `## Why`: problem and approach (1-3 sentences).
  - `## What changed`: 1-3 bullets.
  - `## Scope`: covered vs excluded.
  - `## Tradeoffs`: rejected alternatives worth explaining.
  - `## Blast radius`: what it touches; why safe/risky.
  - `## Verification`: verdict, 1-3 run paths + outcomes (perf: before/after number).

Write `/tmp/pr-body.md`, open ready (not draft), read back:

```sh
gh pr create --base <base> --head <branch> --title "<title>" --body-file /tmp/pr-body.md
gh pr view <number>
```

## Done when

Every new PR or upkeep push has a `PASS`/`PASS+NOTES` verdict matching `HEAD`'s patch ID after repo checks, `/review` (or hostile audit), `simplify`, and burden checks pass. Reply with `https://github.com/<owner>/<repo>/pull/<number>` and verdict per PR. Defer CI/PR thread triage, replies, and resolution to `fix-pull-request`.
