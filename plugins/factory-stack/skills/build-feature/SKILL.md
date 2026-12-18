---
name: build-feature
description: "Design, implement, and verify a feature or behavioral change cleanly using the repository's own conventions and test suite."
license: MIT
compatibility: droid
disable-model-invocation: true
---

# Build feature

Keep the design minimal, idiomatic, and directly verified.

## Steps

1. **Inspect affected code.** Batch reads of the target modules, call sites, and adjacent tests to match existing repository patterns.
2. **Keep the design minimal and repo-native.** Write the caller's view and core data shape first. Add no unsolicited public APIs, exports, or speculative wrapper layers, and never mirror private runtime or dependency internals. Use Spec mode only for non-trivial or cross-cutting designs (see [references/design-red-flags.md](references/design-red-flags.md) and [references/rationale-template.md](references/rationale-template.md) when needed).
3. **Implement cleanly.** Make the smallest well-scoped diff that satisfies the requirement. Keep comments only for non-obvious reasons the code cannot show. For truly independent multi-file workstreams, delegate disjoint file scopes to `principled-worker` and review every diff.
4. **Verify directly.** Add focused tests covering the new behavior and run the repository's own test suite after the final edit. If a check fails, fix the root cause and rerun.
5. **Simplify before PR.** Review the full diff and cut unnecessary complexity or duplication before opening a PR (use Droid's built-in `simplify` on non-trivial diffs).

## Variants

- **Prototype.** Build throwaway variants in a scratch directory outside the source tree and compare concrete evidence before committing.
- **Visual parity.** Capture a baseline before editing, migrate one component at a time, and require zero visual diff against the baseline.

## Done when

Summarize what was built, key design choices, and the test suite verification outcome concisely without pasting full verbatim logs.
