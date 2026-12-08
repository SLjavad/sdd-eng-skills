# Performance investigation

When something is too slow, its cause is found by measurement, with the same discipline as a bug's
(`debugging.md`). What to change once the cause is known — the algorithm, allocations, data access —
is in `modern-practices.md` "Efficiency principles"; this file is how to find it.

## Contents
- State the problem
- Reproduce it at the right size
- Find where the time goes
- Estimate the gain before the change
- Change one thing, measure again
- Benchmarks that tell the truth
- Keep it from coming back
- What to avoid

## State the problem

- **Slow compared to what.** A number against a target — the NFR, an earlier version, a timing from
  the report. "It feels slow" starts a question; it is not yet a problem. With no target anywhere, ask
  the user for one.
- **Which operation, for whom, at what data size and load, and since when.** A regression has a
  starting point: bisect it (`debugging.md` "Narrow it down").
- **Decide the number that means "fixed" before starting** — latency or throughput, typical or tail,
  at a stated percentile.

## Reproduce it at the right size

- **Production-sized data of the same shape**, the real engine at its production version, realistic
  concurrency, a release build with no debugger attached. Production data stays where it is
  (`security.md`): generate data of the same size and distribution.
- **Repeat the measurement and report the spread**, after a warm-up. When the noise is larger than the
  difference, there is no result yet.

## Find where the time goes

- **Check for errors first.** Timeouts, retries and rejected requests look like slowness.
- **Break the operation's time into its parts** — each call, query and wait — and follow the largest
  part down.
- **Profile the computation, the allocations and the waits** a CPU profile does not show — locks, I/O,
  an exhausted pool, starved threads; for the database, the real query plan and the queries per
  operation. The stack playbook names the tools (`modern-practices.md`).
- **The resource with a queue is the limiter.**
- **A flat profile** usually means the cost is structural — work repeated higher up, a layer doing more
  than the operation needs. Look there before tuning functions.

## Estimate the gain before the change

- **A fix saves at most the share of time its part takes.** If the best case cannot reach the target,
  look elsewhere.
- **Check the measurement against a rough calculation**; a large gap means one of them is wrong.
- **The algorithm first**, then allocations, then avoiding work (`modern-practices.md`).

## Change one thing, measure again

- **One change per measurement**, against the baseline. A change that does not move the number is
  reverted, however clever it is.
- **Behaviour stays the same**: the existing tests pass, and a reworked algorithm is compared with the
  old one over generated inputs (`testing.md`, lens 2).
- **Stop at the target** (`modern-practices.md` "Readability still wins").
- **An optimization outside the approved scope is a proposal**, with its measurement as the evidence
  (`review.md` "Improvements are proposals").

## Benchmarks that tell the truth

- **Use the stack's benchmarking tool**, not a stopwatch loop: release build, warmed up, nothing heavy
  beside it, the spread reported, the result used so the compiler cannot remove the work.
- **Confirm the limiter is the code under test** — not the benchmark, a single thread, or the
  machine's disk or network.
- **A micro-benchmark shows a function got faster, not the operation.** Confirm the gain end to end.
- **Record with the result** the environment, the versions and the data size.

## Keep it from coming back

- **Where the target matters, the measurement becomes a check that runs regularly** — a load test or
  benchmark with a threshold that fails (`testing.md`, lens 3).
- **A non-obvious optimization keeps its measurement beside it** (`modern-practices.md` "Readability
  still wins"), and goes in the area record when it looks like something to tidy away
  (`decision-records.md` "Code that looks wrong and is not").

## What to avoid

- **Guessing** — changing what looks slow without measuring.
- **Random tuning** — keeping whatever measured better without knowing why.
- **Looking only where your tools shine**: the cause may be in the waits, the database or the network.
- **Blaming another component** without a measurement that shows it.
- **Caching over a slow path** before knowing why it is slow (`caching.md` "Decide before caching").
