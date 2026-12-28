---
name: ship-pr
description: "Open a clean PR or stack: shape commits, run checks, /review, simplify, and burden checks, write a concise body. Opening PRs only; use fix-pull-request on open PRs."
license: MIT
compatibility: droid
---

# Ship PR

Open clean, verified PRs readable in one minute.

## 1. Shape commits

Rebase into small, ordered commits (failing test before fix, removal before reshape); prefer narrow PRs. Stage only your files (`git add <files>`). Stacks chain bases from default branch up.

## 2. Inspect full context

Batch initial reads in parallel: `git diff <base>...HEAD`, `AGENTS.md` (if present), and manifest/CI config, then the full surrounding files, callers, utilities, and tests for every touched file. Match `AGENTS.md` conventions; never skim diffs in isolation.

## 3. Pre-PR review, fixes, and verification

Before `gh pr create`, run a fresh-context review gate: `/review` on `git diff <base>...HEAD` in native Droid, or (in single-agent/ACP turns) a **hostile line-by-line diff audit** against `<base>` as an outside reviewer hunting every P0, P1, and P2 defect:

1. **Trace changed functions with concrete inputs.** Execute each modified/added function on multi-item, boundary, empty, and non-default inputs to catch:
   - Wrong comparison/sort direction, newest-vs-oldest or first-vs-last bugs, off-by-one or half-open range/hit-test errors, and coordinate/layout overlap (including overlap-free RTL mirroring).
   - Text editing, cursor motion, or deletion using UTF-16 slices or code points instead of **grapheme clusters** (`Intl.Segmenter`/grapheme iterator), corrupting combining accents or emoji.
   - Non-atomic compound UI state or undo/redo transitions, or stale state on cancel, hover, or reset.
2. **Data loss, compatibility, and drift.** Check every serialization, export, rename, migration, and read-modify-write path so no fields, optional properties, comments, or formatting are dropped. Compare changed defaults, config keys, fallbacks, and public behavior against `<base>` so non-opt-in callers stay intact. Verify sibling consumers, secondary exports, README examples, comments, and changesets match the diff verbatim.
3. **Duplication, dead code, and scope.** Search repo utilities/helpers to replace duplicated logic. Remove unreachable `catch`/branches, unused imports/vars, unsolicited exports, and out-of-scope edits.
4. **Async, locks, errors, shell, and boundaries.** Propagate generation/cancellation through shared workers and `busy`/lock gates (no stale overwrites/blocks), await prerequisite init/recovery, and clean up timers/listeners/handles on teardown. Never swallow required errors in empty `catch` or return `ok: true` on failure; isolate best-effort migrations/hooks (`set -e` guards, quoted path vars); keep previews side-effect free; validate batch writes upfront or roll back atomically. Validate symlinks and raw segments before lexical `..` collapse; reject unexpected URI parts (query, fragment, userinfo, remote host, port).

**Fix, test, simplify, and verify:**

- Fix every confirmed finding and add concise regression tests on real production paths for each edge case found (never mock logic under test).
- Run built-in `simplify` on non-trivial diffs and verify minimal burden: no unsolicited APIs, speculative abstractions, or internal mirrors; non-obvious comments only; minimal root-cause fix.
- Run all required repo checks (tests, lint, format, typecheck, shell syntax, `AGENTS.md` rules) locally; CI never replaces them. Use `droid-control`/`agent-browser`/`tuistory` only for uncovered UI/TUI claims. `FAIL`, `BLOCKED`, or missing checks stop the PR (return blocker).
- Record the verified SHA; after edits/rebase, verify `git diff <base>...<verdict-sha> | git patch-id --stable` matches `HEAD` or reverify.

## 4. Write the PR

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

Every PR has a `PASS`/`PASS+NOTES` verdict matching `HEAD`'s patch ID after repo checks, `/review` (or hostile audit), `simplify`, and burden checks pass. Reply with `https://github.com/<owner>/<repo>/pull/<number>` and verdict per PR. Use `fix-pull-request` for post-open CI/review comments.
