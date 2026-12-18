---
name: prove-it-works
description: "Verify a code change with real execution before declaring done. Use /review for diffs."
license: MIT
compatibility: droid
---

# Prove it works

Verify the real artifact directly. Compilation, static inspection, and self-reports do not prove behavior.

## 1. Name the claim

Pin the claim, build or target, inputs, observable postconditions, and required artifacts. For bugs, keep the original repro.

## 2. Pick the verification surface

Match the verification method to what changed:

- **Repository test suite (primary):** Run the target repository's own unit, integration, CLI, or library tests covering the changed behavior. A test counts as proof when its target, inputs, assertions, and output cover the claim.
- **CLI, HTTP service, or library without test coverage:** Invoke the built binary, send the real request with `curl`, or import the built package and call the changed API directly.
- **Interactive browser, terminal TUI, or desktop app (only when explicitly required):** Defer to upstream `droid-control`, or Droid's built-in `agent-browser` (web/Electron) or `tuistory` (terminal TUI).

Wrong surface or "inconclusive" is not a pass. Say which it was.

## 3. Run it

1. Run the relevant project tests first. Rerun only failures and affected coverage after edits.
2. Exercise any claim not covered by the test suite directly and check side effects as well as visible output: files written, rows stored, exit codes, messages sent.
3. When a check fails, suspect the observation method first, then the system.
4. Clean up temporary files, processes, and test state created by the run. Report cleanup blockers separately from observations.

Prefer a repeatable script under `/tmp/` over a one-time manual look unless it belongs in the repo as a regression test.

## 4. When it fails

Fix the cause and rerun step 3 without weakening assertions or skipping steps. If credentials, production-only state, or hardware block the run, name the blocker and the closest check's result.

## Done when

Return `PASS` when proof and teardown are verified, `FAIL` when a required check or teardown fails, or `BLOCKED` when proof or teardown cannot be completed safely. `PASS+NOTES` means all requirements passed with unrelated caveats. Give claim, build, method, commands, observations, and artifact paths. For bugs, show the repro failing before and passing after.
