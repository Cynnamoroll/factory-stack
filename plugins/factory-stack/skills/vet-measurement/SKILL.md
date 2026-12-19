---
name: vet-measurement
description: "Audit whether a benchmark, speedup, or latency claim supports a decision using the 7-question measurement checklist. Use only when evaluating or reporting perf numbers; use built-in autoresearch to hill-climb a metric."
license: MIT
compatibility: droid
---

# Vet measurement

Answer every question in the checklist below with run evidence, not source-based guesses.

## Steps

1. **Write the claim first,** in the words you would ship: "export is 30% faster at p50 on the 60k-row dataset." The checklist tests that sentence.
2. **Read the measurement script.** Note what it times, counts, and ignores.
3. **Check the machine.** `uptime` and `nproc`. If the machine is busy and you cannot stop the load, interleave the sides so both see the same noise, and say so.
4. **Answer the seven questions** below. Add an error count or a work count to the script if it lacks one.
5. **Give the verdict:** faster, slower, no measurable difference, or inconclusive.

A requested ballpark needs one run and questions 4 and 7. Report the single run. Choosing between options is never a ballpark.

## Benchmark checklist

1. **Why not double?** Name the limiter. Profile in a separate run you do not report (profilers slow the work) using CPU per process (`top`, `pidstat`), a runtime profiler (`node --cpu-prof`, `py-spy`, `perf`), I/O wait, and syscall counts (`strace -c`), then map the hot spot to source. Check the load generator too; if it saturates first, you measured the load generator.
2. **Was it tuned?** Run every side as production runs it: release builds, production flags, batching and transaction settings, pools, realistic cache state, same versions and data. Tune untuned defaults before comparing.
3. **Did it break limits?** Do the arithmetic against disk/network bandwidth and CPU cores. Removing a 10% component can speed up the whole by at most about 11%. A result past physical limits measured a cache, a no-op, or a bug.
4. **Did it error?** Count failures and non-success responses, and verify outputs are correct, not just present. Rejections are fast; timeouts and retries are slow.
5. **Does it reproduce?** Run each side at least 5 times, alternating A, B, A, B so warmup and drift favor neither. Report median and range. A gap smaller than run-to-run spread is no measurable difference; use a rank-sum test for close calls.
6. **Does it matter?** Next to a micro result, measure the end-to-end user path with realistic data and concurrency, and report the micro result as a share of the whole.
7. **Did it happen?** Confirm the work ran inside the timed region: the request reached the server, rows were written, and results were used (not dropped by lazy evaluation, unawaited promises, JIT dead-code elimination, or timeouts).

Keep a PR body to one primary number. Put runs, range, and limiter evidence in a linked notes file.

## Done when

The reply leads with the verdict, then the number with its unit, the run count, the range, and the limiter, for example "p50 41 ms to 33 ms, median of 7 runs per side, range 32 to 35 ms after, bound by JSON parsing on one core." Each of the seven questions is answered or explicitly waived with a reason. The verdict is inconclusive when the limiter is unknown, a side ran untuned, or questions 4 and 7 could not be checked, and the gap is named.
