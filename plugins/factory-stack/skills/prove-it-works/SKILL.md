---
name: prove-it-works
description: "Verify a code change with real execution before declaring done. Use /review for diffs."
license: MIT
compatibility: droid
disable-model-invocation: true
---

# Prove it works

Verify the real artifact directly after the final edit. Static inspection and self-reports do not prove behavior.

## Verification order

1. **Repository test suite (primary).** Run the target repository's own unit, integration, CLI, or library tests covering the changed behavior. Rerun only affected tests and failures after edits.
2. **Direct execution (uncovered claims only).** When no existing test covers the claim, invoke the built binary, call the HTTP endpoint with `curl`, or import and exercise the built package directly. Check side effects as well as output.
3. **Interactive UI or terminal (only when explicitly needed).** Defer to upstream `droid-control`, or Droid's built-in `agent-browser` (web/Electron) or `tuistory` (terminal TUI).

## Rules

- Clean up temporary files, processes, and test state created during verification.
- When a check fails, fix the root cause and rerun without weakening assertions or skipping checks.
- Report `PASS`, `FAIL`, or `BLOCKED` (with the blocker named). Wrong surface or inconclusive is not a pass.

## Done when

State the verdict, the exact commands run, and the observed pass/fail outcome concisely. Do not dump full verbatim test logs.
