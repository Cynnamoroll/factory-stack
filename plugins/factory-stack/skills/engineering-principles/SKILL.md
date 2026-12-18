---
name: engineering-principles
description: "Design and code-review checklist covering minimal scope, root-cause fixes, maintainer burden, and direct verification."
license: MIT
compatibility: droid
disable-model-invocation: true
---

# Engineering principles

Apply this checklist to design, implementation, and review decisions.

## Scope and design

- **Minimal change necessary.** Solve the stated problem with the smallest clean diff. Bias toward deleting dead weight before adding layers.
- **No unsolicited public APIs or speculative abstractions.** Do not add new exports, flags, hooks, or wrapper layers that were not requested.
- **Never mirror private internals.** Do not copy or depend on private runtime, framework, or dependency internals that can break across upgrades.
- **Model the domain cleanly.** Put invariants in types and data structures rather than scattering defensive checks. Validate at boundaries and trust internal types.
- **Push back on cold-path micro-optimizations.** If a requested optimization targets a cold path with negligible user-visible impact and adds maintenance cost, say so and leave production code untouched.

## Debugging and quality

- **Fix root causes, not symptoms.** Repair the first place the system went wrong. Never engineer downstream workarounds or hacks on top of broken code.
- **Question repeated failures.** If two fixes sharing one premise fail the same check, test the premise before trying a third fix.
- **Minimize reader load.** Keep code direct and idiomatic. Comment only on non-obvious reasons the code cannot show; never add comments that narrate steps.
- **Simplify before shipping.** Re-read the full diff and cut unnecessary complexity or duplication before opening a PR.

## Verification

- **Verify directly with the repository's own test suite.** Run the real project tests covering the changed behavior after the final edit.
- **Test observable behavior.** Assert what callers and users observe rather than internal implementation details.
- **Check real numbers.** Do not report performance claims without measuring a reproducible workload and naming the limiter.

## Done when

Every non-trivial design or review choice is backed by a concrete principle above, and all changed behavior is verified directly.
