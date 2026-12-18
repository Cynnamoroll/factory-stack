---
name: fix-bug
description: "Reproduce a defect, fix its root cause with a focused regression test, and verify with the repository test suite."
license: MIT
compatibility: droid
disable-model-invocation: true
---

# Fix bug

Confirm the defect with evidence, fix the root cause cleanly, and verify directly with the repository's own test suite.

## Steps

1. **Read affected files together.** Batch reads of the relevant source and test files in one turn before running exploratory commands.
2. **Reproduce and confirm the cause.** Run the failing test or minimal repro command to confirm the defect and trace it to the first place the system goes wrong. Do not guess.
3. **Fix the root cause.** Make the minimal change necessary at the root cause. Never engineer a downstream workaround or hack on top of broken code, and check for the same fault nearby.
4. **Add a focused regression test.** Cover the fixed behavior in the repository's existing test suite, asserting observable outcomes rather than internals.
5. **Verify after the final edit.** Run the repository's own test suite after your last change. If a check fails, fix the cause and rerun without weakening assertions.

## Done when

Summarize the root cause, the minimal fix, the regression test added, and the test command and pass/fail summary concisely. Do not paste huge verbatim test logs or make extra commits unless asked.
