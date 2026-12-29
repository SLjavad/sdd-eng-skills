# Testing

A test exists to fail when the behaviour it guards breaks. Tests written to pass — mirroring the
implementation, asserting nothing that matters, covering only the happy path — are worse than none:
they fail for the wrong reasons, get muted, and then everything around them is assumed covered. You
know how to test; this file holds the house rules.

## Contents
- Choosing the verification method
- Four lenses on every significant flow
- Beyond the lenses: the flow's own risks
- Integration tests run every external dependency for real
- End-to-end tests
- Writing a test worth having
- Challenging the code
- Proving the tests can fail
- Sizing the coverage
- Tools

## Choosing the verification method

The one list of verification methods, for code and for requirements alike — strongest first. Use the
strongest that can run, and state which you used. Reading the code and agreeing with it is never
verification.

| Method | For | Record |
|---|---|---|
| Unit test | pure logic — rules, arithmetic, parsing, mapping, state transitions; fast, no I/O, no clock | the test |
| Integration test with Testcontainers | anything that crosses an external dependency: the real engine, the vendor's emulator, or a containerized mock server | the test |
| End-to-end test | a critical journey across the whole system, assembled as deployed and driven from outside | the test, and its trace on failure |
| Characterization | a behaviour-preserving change: capture the current output, change, re-run, **diff** | the diff |
| Evaluation | an output judged over many cases — ranking, classification, extraction, generated text: a versioned dataset, a scoring method and a threshold, run like a test | the score, the dataset and model versions; below the threshold fails |
| Benchmark, load test or probe | a number — latency, throughput, allocations, a query plan — or behaviour where there is no suite to add to | the result, and what it ran against |
| Exercise | calling the running system by hand | the request and the response |
| Structural check | where nothing above reaches the outcome: confirm the mechanism exists — the index, the timeout, the bound | that the mechanism was checked and the outcome was not — never as a measurement |
| Dedicated plan | a requirement important enough that nothing above is honest enough: real load profile, soak, failover drill, penetration test | its report |
| Not verified | nothing above was possible | why, and what would be needed — said out loud, never a blank |

A **probe** — a throwaway script that drives the real path and reports what happened — verifies
behaviour as readily as it measures performance. Say what it ran against (fabricated data proves less
than real data), record its output, and keep it out of the deliverable tree. A probe verifies once;
only a test verifies next month, so prefer the permanent form wherever the project has a place for it
— and in a project with no suite yet, say what that leaves unprotected.

## Four lenses on every significant flow

For each flow that matters — money, stored data, permissions, anything a user relies on — look at it
through each lens, ask what would break it, and write the tests that try. Skipping a lens for a flow is
a decision you state, not an omission. The examples under each lens illustrate; they do not bound it.

**1. Business logic and product requirements**
- Each acceptance criterion, including its stated failure behaviour, as a scenario test.
- Invariants and state transitions: the allowed ones, the forbidden ones, and the boundaries between.
- Role rules, money, time and rounding — with the spec's worked examples as literal test data.
- *Example:* cumulative partial refunds never exceed the captured amount — a property test over
  random refund sequences, plus one API test against the real database.

**2. Technical solution and implementation**
- Correctness against an oracle: the optimised algorithm agrees with a slow reference implementation
  over generated inputs; serialization round-trips; metamorphic relations.
- The paths that are not the main one: errors, retries, timeouts, faults injected at the boundary.

**3. Performance**
- The NFR targets as test thresholds, measured, not assumed.
- Behaviour at the stated scale: complexity holds at 10× volume; result sets stay bounded; memory,
  connections and threads stay within their limits.
- Query counts asserted (no N+1), allocation budgets on hot paths, micro-benchmarks for measured hot
  code. *UI:* render and bundle-size budgets, interaction latency.

**4. Security**
- The authorization matrix — role × ownership × operation, per endpoint — including another user's or
  tenant's object id (returns no data) and mass assignment (`"isAdmin": true` in a payload is ignored).
- Response over-exposure: fields the caller must not see are absent, not merely hidden by the UI.
- Injection against the real engine; size, depth and rate limits; secrets absent from logs and
  responses.
- Security tests use the real token validation or a test authentication handler — never a weakened
  production setting.

## Beyond the lenses: the flow's own risks

The four lenses are the minimum, not the map. Derive the flow's other risks from its requirements,
NFRs, architecture, threat model and failure matrix, and test the ones that carry real risk. Subjects
that often matter — examples, not a checklist: concurrency, idempotency and duplicates, resilience,
data integrity and consistency, compatibility (migrations, contract versions, old clients), time,
configuration, operability, localization and accessibility.

*Example, concurrency:* place 50 orders for the last item in stock at once through a barrier against
the real database, repeatedly: exactly one success, 49 conflicts, inventory never below zero.

Name, in the plan step, which subjects a flow needs and why; a subject the system has and no test
covers is a gap to state.

## Integration tests run every external dependency for real

Every integration test that crosses an external dependency runs it with **Testcontainers** — a
database, broker, cache, search engine, object store, identity provider, mail or SMS gateway, a
third-party API: every tool or service outside the process. For a stack Testcontainers does not cover,
use the closest tool that runs the dependency in a throwaway container.

- **Drive it through the front door.** Start the application with its real dependencies, call it the
  way a client does, and check the effects in the dependencies themselves. Arrange data through the
  application where it can create it; seed directly only what it cannot.
- **Choose the most real option that can run**: the production engine itself; otherwise the vendor's
  official emulator; otherwise a containerized mock server for an API you cannot run — plus a contract
  test wherever the provider's shape can drift independently of your release.
- **Never substitute a different engine** — an in-memory database, SQLite standing in for another
  database, an embedded fake broker — and never mock a dependency you can run. A substitute behaves
  differently exactly where bugs hide: transactions, locking, collation, serialization, error codes.
- **The one exception is another of your own services.** In one service's tests, the services it calls
  are stubbed at the network boundary by a containerized mock server and backed by contract tests
  (`references/architecture/microservices.md` "Testing"): running one for real also brings its
  database, its broker and every service it calls. The end-to-end tests run them all for real.
- **An existing module whose tests already use a substitute** keeps it for new tests there
  (`SKILL.md` "Implement"); moving the module to the real engine is a proposal that names the risk.
- **Pin each image to the production version**, from one place in the repository.
- **Follow Testcontainers' own practice**: containers started once per run or worker, mapped ports,
  readiness waits instead of sleeps, the resource reaper on.
- **One documented reset strategy per suite.** Rolling back a transaction per test isolates only code
  that shares the test's connection and never manages its own transactions; otherwise truncate or
  snapshot-restore between tests. Parallel tests get unique tenants or ids, or a dependency instance
  per worker. Reset every stateful dependency — data, caches, queues, mailboxes.
- **If CI or your own environment cannot run containers**, say so and report those tests as written but
  not run — never substitute another engine, and never let the suite be skipped quietly.

## End-to-end tests

The whole system assembled as it is deployed — every service, the real database, broker and identity
provider in containers — driven only from outside, the way a user does. It is the only test that
proves the parts are wired together.

- **Few, and only for the journeys the product exists for** — sign up, order, pay, and the flow whose
  failure costs most. A rule a unit or integration test can check is checked there; when an
  end-to-end test finds a bug no lower test did, add the lower test.
- **Assert what the user gets and the effects behind it**: the page or response, plus the stored
  record, the email in the mail container's inbox, the message on the bus.
- **Outside services you cannot run** stand in as containerized mock servers; never a real third party
  and never production.
- **Each test creates its own data**, through the system, so tests run in parallel and in any order.
- **Wait on conditions, never on time, and find UI elements by role and label**, as a user does —
  never by CSS path, which is what makes browser tests flaky.
- **Make a failure readable**: keep the trace or screenshot and every container's logs.
- **Run them in CI against the images that will ship**, before each release at least. A smoke test is
  the smallest of them, run against a real deployment right after it rolls out.

## Writing a test worth having

- **Decide the expected result before running the code** — from the spec, a worked example, or a
  hand calculation. Never run the code and paste its output in as the expectation: that freezes
  whatever it does today, bugs included. A captured snapshot is acceptable only as a characterization
  diff, or after a person has read it and confirmed it right.
- **Test the rule, not the implementation.** If tidying the code breaks the test, the test was reading
  the code rather than the behaviour.
- **Assert every effect the caller relies on** — the result, the stored state, the messages published,
  the calls made to outside services — and what must not have happened: no extra row, no message after
  a rollback, no second charge. Check state, not which methods were called.
- **Name it after the behaviour**, and cite the requirement or flow id it guards, so the matrix can
  find it.
- **No logic in the test.** Write the expected value literally; an `if` or a loop computing it
  re-implements the thing under test.
- **Deterministic or it is noise**: no wall clock, no unseeded random, no order dependence, no shared
  state. Inject the clock.
- **Mock only what you cannot run.** Over-mocking asserts that the code calls the methods you wrote it
  to call. A fake behind a port the code owns serves a use-case test for the decision, and never proves
  the query or the mapping — the integration test does.
- **Worked examples are the best test data you will get** — real numbers someone already reasoned
  through.
- **Cover the boundary and the negative case**, not three variations of the happy path: empty, zero,
  one, absent, maximum, tie, wrong type.

## Challenging the code

Tests of the expected results show the code does what was intended, on the inputs someone thought of.
Then try to break it:

- **Hostile input**: malformed, oversized, empty, duplicated fields, unusual Unicode, values at and just
  past each limit — generated, with property-based tests or a fuzzer on parsers and decoders.
- **Odd sequences**: the same action twice, out of order, cancelled halfway, retried after a timeout,
  by two users at once.
- **A dependency that misbehaves**: slow, down, closing the connection mid-response, answering with an
  error or garbage — a fault-injecting proxy, or the container stopped mid-flow. Write down what should
  happen first, from the failure matrix, then check it did.
- **Explore the running system** as a user and as a hostile client would, watching the logs and the
  stored data. Every surprise is a bug or an unwritten rule; it becomes a test, or a question to the
  user when the spec does not say which.

## Proving the tests can fail

- **See it fail first.** A test that has never been red is not known to work.
- **Mutation testing on the core** — rules, calculations, state transitions. Each surviving mutant is a
  missing assertion or dead code; review them. Run it on demand, nightly, or incrementally on changed
  files — not on every build — with a break threshold that only ratchets up.
- **Property-based tests for invariants**, with the seed logged so a failure reproduces.
- **A flaky test is a defect.** Quarantine it with a tracked issue and fix the cause; never retry until
  green.
- **Never delete or weaken a test to make a change pass.** If an expectation must change, the change
  and the requirement that moved are named in the report.

## Sizing the coverage

- **Size the coverage to the consequence, not to how easy the test is to write.** A flow that moves
  money or data deserves step-by-step coverage through every lens and every risk it carries; changing a
  default, a key, a literal or a field's presence deserves none. Ask what breaks in production if this
  is wrong — if the answer is "someone notices immediately and fixes it", that is not a test, that is a
  changed line.
- **A "so it never drifts again" guard is still a test, and most are not worth it.** It earns its place
  only when the drift would be **silent** *and* the consequence severe — a guarantee that breaks with no
  error, a message dropped with no log line, money moved with no record.
- **Delete a test that asserts nothing**, and do not add one for a trivial accessor, framework
  behaviour, a third-party library, or configuration wiring. A suite too slow or too brittle to be run
  is worse than a smaller one people trust.
- **Shape**: services lean on integration tests for the data paths, unit tests for dense logic, and a
  few end-to-end tests for the critical journeys.

## Tools

The project's test framework is chosen in its stack ADR; the stack playbook names the maintained tool
for each other kind — Testcontainers modules, assertion, mocking, property-based, mutation,
architecture, load, benchmark, browser end-to-end, fault injection, fuzzing. Check maintenance and
licence before adopting any of them.
