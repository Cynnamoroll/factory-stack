---
name: ship-pr
description: "Prepare and open a clean pull request or PR stack: shape commits, verify with repo tests, run built-in simplify and maintainer-burden checks, and write a concise PR body. Use only when asked to open or ship a PR; use built-in fix-pull-request for already-open PRs."
license: MIT
compatibility: droid
---

# Ship PR

Open cleaned-up PRs, verified in the checkout and described in one minute of reading.

## 1. Shape the commits

Rebase into small, ordered commits. Each future PR lands on its own and the order tells the story: the failing test before the fix, the removal before the reshape. Prefer several narrow PRs to one large one. Stage only your files (`git add <files>`).

A stack is a chain of base branches. The bottom PR targets the default branch, and each child targets its parent's branch.

## 2. Verify in the checkout

Verify each PR branch directly in the checkout by running the target repository's own test suite (or Factory's built-in `droid-control`, `agent-browser`, or `tuistory` only when an uncovered interactive UI or TUI claim requires live verification). CI and bot approval cannot replace local verification. `FAIL`, `BLOCKED`, or a missing required check stops that PR; return the finding or blocker.

Record the verified commit. After a rebase or edit, compare `git diff <base>...<verdict-sha> | git patch-id --stable` with the current head's patch ID. Reverify if they differ.

## 3. Clean the diff and check maintainer burden

Run Droid's built-in `simplify` skill on each PR's diff and apply the fixes that hold up.

Verify minimal maintainer burden before opening the PR:

- No unsolicited public APIs or speculative abstractions.
- No mirroring private internals.
- No comments that narrate steps; keep comments only for non-obvious reasons.
- Minimal change necessary to solve the task.
- Root cause fixed directly; no downstream workarounds or hacks.

Run a pre-PR defect check on the diff:

- **Async, locks, and siblings.** Generation or cancellation propagates into shared workers and `busy`/lock gates so stale work cannot overwrite state or block later calls; sibling consumers, defaults, and docs are updated together.
- **Error honesty.** No empty `catch` blocks masking required-step failures or returning `ok: true` on failure; best-effort migrations and optional hooks are isolated so they cannot abort queues or unrelated work.
- **Write and failure safety.** Read-modify-write paths preserve unknown fields, comments, and formatting; previews stay side-effect free; batch operations validate inputs upfront or roll back partial writes on error so malformed input, parse, or partial IO failures leave prior valid state intact with no partial outputs left behind.
- **Canonical boundaries.** Path/URI containment never lexically collapses `..` before symlink or raw-segment validation and rejects unexpected query, fragment, userinfo, remote host, or port parts; empty/root, Unicode/escape/entity, and precedence edge cases are handled.
- **Falsifiable tests.** Tests exercise real production code on failure, race, and boundary inputs without mocking the logic under test.

Rerun the repository's test suite if `simplify` or cleanup changed behavior-bearing code.

## 4. Write the PR

- **Title.** Conventional Commits, `type(scope): subject`, imperative, no trailing period, naming a real symbol when one carries the change.
- **Body.** Keep prose direct and concise, with short plain sentences and no em dashes. Use `##` headings in this order and drop any with nothing to say:
  - `## Why`: the problem and approach in 1 to 3 sentences.
  - `## What changed`: 1 to 3 bullets.
  - `## Scope`: what it covers and what it leaves out.
  - `## Tradeoffs`: only rejected alternatives a reviewer would ask about.
  - `## Blast radius`: who or what it touches and why that is safe or risky.
  - `## Verification`: the verdict and 1 to 3 run paths with outcomes. Perf gets one number, before and after.

Write the body to a file. Open the PR ready, not draft:

```sh
gh pr create --base <base> --head <branch> --title "<title>" --body-file /tmp/pr-body.md
```

Then read it back with `gh pr view <number>`.

## Done when

Every PR opened has a PASS or PASS+NOTES verdict whose patch ID matches its head, `simplify` and the maintainer-burden check ran on its diff, and the reply lists each PR as a full `https://github.com/<owner>/<repo>/pull/<number>` URL with its verdict. Use Factory's built-in `fix-pull-request` if CI or review comments arise after the PR is open.
