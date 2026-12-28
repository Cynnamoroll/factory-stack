---
name: engineering-principles
description: "Apply engineering design principles to non-trivial architecture, data-modeling, API-boundary, concurrency, or migration decisions. Do not load for small localized edits or simple bug fixes."
license: MIT
compatibility: droid
---

# Engineering principles

Apply these principles to non-trivial architecture, data-modeling, API-boundary, concurrency, migration, and code-review decisions.

## Design and domain modeling

- **Minimal change and subtract first.** Solve the stated problem with the smallest clean diff; remove dead weight before adding layers.
- **Model the domain; make illegal states unrepresentable.** Encode state transitions and invariants in discriminated types and data structures instead of boolean flag soup or scattered defensive checks.
- **Boundary discipline.** Parse and validate external or untrusted data at system boundaries into typed internal shapes; trust internal types inside. For path and URI containment, canonicalize symlinks and validate raw segments before any lexical `..` resolution, and reject unexpected URI parts (query, fragment, userinfo, remote host, port). On config read-modify-write paths, preserve unrecognized fields and comments. Validate batch inputs upfront or roll back partial writes on error so malformed input, parse, or IO failures leave prior valid state intact with no partial outputs left behind.
- **Avoid design red flags.** Reject shallow modules (big interface hiding little), information leakage across modules, pass-through wrappers, split state ownership (give each piece of state one owner), and importable internals.
- **Caller-first shape and redesign from first principles.** Settle caller usage and core data shape before writing logic; when a new requirement breaks an existing shape, redesign cleanly instead of bolting on special cases.
- **No unsolicited public APIs or private-internal mirroring.** Never add unrequested exports, flags, or hooks, and never depend on private runtime or dependency internals.

## Migrations, concurrency, and state

- **Migrate callers, then delete legacy APIs.** Keep one supported way per task; migrate all callers and remove the old API in the same wave so agents do not copy dead patterns.
- **Separate before serializing shared state.** When concurrent writers share a file, branch, or key, remove the sharing first before adding locks or queues.
- **Make operations idempotent.** Design commands, retries, and recovery paths to converge cleanly on one end state amid partial failures.
- **Supersede stale work cleanly and propagate errors honestly.** When newer work cancels or supersedes in-flight work, propagate generation or cancellation into shared workers and `busy`/lock gates so stale work cannot overwrite state or block later calls. Propagate required-step errors honestly (never mask them in empty `catch` blocks or return `ok: true` on failure), while isolating best-effort migrations and optional hooks so they cannot abort queues.

## Debugging, quality, and verification

- **Fix root causes, never workarounds.** Repair the first place the system went wrong; never add downstream hacks or fallback scans.
- **Attack the premise after two failures.** If two fixes sharing one premise fail the same check, question and test the premise before attempting a third fix.
- **Push back on cold-path micro-optimizations.** Leave production code untouched when maintenance cost outweighs user-visible impact.
- **Minimize reader load and simplify before shipping.** Keep code direct and idiomatic; comment only non-obvious reasons (never narrate steps); before opening a PR or pushing PR upkeep commits, run built-in `/review` (or a hostile line-by-line diff audit), `simplify` on non-trivial diffs, and full local repo checks.
- **Verify observable behavior directly.** Run the repository's own test suite asserting what callers observe, and name the real limiter behind any performance claim.

## Done when

Every non-trivial architectural or review choice reflects these principles, design red flags are resolved, and behavior is verified directly.
