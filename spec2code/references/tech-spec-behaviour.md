# Technical spec: behaviour and assurance

`tech-spec-structure.md` fixes what exists. This file fixes how it behaves — flows, rules, cross-cutting
concerns — and how you will know it works: performance, tests, security. The same hard rules apply: no
product decisions, no new requirements, every element cites the ids it serves, and nothing restates
another file.

**Take only the sections the part needs.** A part with one simple capability may need no flow and two
test lines. The foundation decides only the project-wide side of the cross-cutting concerns, how each
key requirement will be met, the test tools and the security model.

## Contents
- The files
- Flows
- Rules and algorithms
- Cross-cutting concerns
- Performance, and how every NFR is met
- Test strategy
- Security
- Decisions and open questions
- Quality bars

## The files

| File | Holds |
|---|---|
| `flows/FL-NN-<slug>.md` | One sequence across modules, services or outside systems per file |
| `rules/RL-NN-<slug>.md` | Only a rule no single aggregate owns; the others live in their domain file |
| `quality.md` | One page, a section each: cross-cutting, performance, testing, security |

`quality.md` holds only what is decided here; a concern decided in another file gets one line linking
there. Its tables — resilience, caching, the NFR mechanisms, test levels, the threat model — grow row by
row with the parts, and each row is written in full. Once the page passes 300 lines, each section moves
to its own file — `cross-cutting.md`, `performance.md`, `testing.md`, `security.md`.

## Flows

A numbered walkthrough **only for a sequence that crosses modules or services, runs in the background,
or calls an outside system** — checkout → payment → confirmation, sign-in that merges a guest basket.
That is where correctness is decided and nothing else holds it. A use case inside one aggregate is
that aggregate's operation in its domain file, and a sequence `architecture.md` already describes is
linked, not repeated: neither gets a flow.

**Each flow names the FR ids it implements, and those requirements' acceptance criteria are the flow's
success test** — do not restate them in different words, or the two will drift and nobody will know
which is authoritative. A Mermaid `sequenceDiagram` helps where more than two parts interact.

Per step: what is called, what it returns, what is written, what is published, and **what happens if
this step fails**. Then, for the flow as a whole:

- **Transaction boundaries** — what commits together, and what is deliberately outside the transaction.
- **Coordination**, where the flow is a process across modules or services — choreography or
  orchestration, and who owns it (software-engineer `event-driven.md` "Coordinating a saga").
- **Ordering that matters**, and why. Note anything that must be persisted before a remote call, or
  published only after a commit.
- **Idempotency** — what makes a repeat of this flow safe, and what the repeated caller receives; or
  why a repeat is harmless.
- **Concurrency** — the contended resources in this flow and how each is arbitrated: unique constraint,
  concurrency token, lock, atomic update, single-writer queue.
- **The failure matrix**: for each step, the failure, the resulting state, whether it is retryable, and
  whether it needs compensating.
- **What a reader of the stored record can tell afterwards** about how far the flow got. If the answer
  is "nothing", add it.

A flow with only a happy path is not specified. The failure behaviour will otherwise be invented during
implementation, under time pressure, by whoever hits it first.

## Rules and algorithms

Any non-obvious computation, ordering, matching or selection logic, written out precisely — in the
domain file of the aggregate that enforces it, beside its invariant. Only a rule no single aggregate
owns gets its own `rules/RL-NN-<slug>.md`.

- **The formula or procedure**, unambiguously.
- **A worked example with real numbers**, and the expected output. This is the single most useful thing
  in the spec, and it is what an implementer will check their work against.
- **The edge cases**: empty, zero, negative, one element, ties, absent input, maximum, overflow,
  rounding direction.
- **Rounding, precision and units** wherever money, time or measurement is involved. State the rounding
  direction and where it is applied — this is a decision, not a detail.
- **Ordering rules**, where output order is part of the contract, and what the tie-break is.
- **Time and time zone**: what is stored, in what zone, and where conversion happens.
- **Complexity at the stated scale**, where the input can grow — so the review can check the
  implementation against it.

If a rule is easy to get wrong in a way that still looks plausible, say so explicitly and give the
wrong-but-plausible version alongside the right one.

## Cross-cutting concerns

The first section of `quality.md`. Each of these is decided once — at the foundation when the skeleton
needs it, otherwise with the first part that does — and written down: authentication and authorization
model; configuration and secrets; logging, and what must never be logged; metrics, tracing and health;
the error-handling convention; localization and text; resilience; caching and invalidation; background
work and scheduling; file and blob handling; deployment and operations — and any other concern this
system shares across modules. One line each: the decision, or a link to where it is made. By the
release, one that does not apply says so — silence reads as oversight.

- **Resilience** is one table, a row per outside dependency (software-engineer `resilience.md`
  "Decide per dependency"); each outbound contract links its row. Under it, one line per single point
  of failure, removed or accepted with its reason, and the data a failover may not lose (the same
  file, "Surviving the loss of your own parts").
- **Caching** is one table, a row per cached data set (software-engineer `caching.md` "Decide before
  caching").
- **Deployment and operations**: where it runs and in which environments, how a release rolls out and
  rolls back, migrations at deploy, backup and restore against the two recovery numbers, health checks
  and alerts.

## Performance, and how every NFR is met

Sized from the requirements' own numbers, not from imagination. **Do not restate an NFR's target** —
cite the id and say what makes it hold. One row per NFR written so far, including those met by doing
nothing special:

```markdown
| NFR | Target (from requirements) | Mechanism here | Verification | Residual risk |
|---|---|---|---|---|
| NFR-003 | p95 ≤ 300 ms @ 50 rps | covering index IX_…, no N+1, bounded page | load test in CI (docs/specs/03-tech/quality.md) | cold cache untested |
```

- **A mechanism of "n/a" or "the framework handles it" is a gap**, not an entry. Say which framework
  behaviour, and what happens when it does not apply.
- **`Verification` must match what the requirement chose.** If a target turns out to need a dedicated
  plan, that amends the requirement; it is not quietly downgraded here.
- **Where a probe or load test is the verification, specify it**: what it measures, what it runs
  against, and the number that counts as a pass. The probe is throwaway; this specification is what
  makes its result reproducible.

Then the performance work itself — **nothing is optimized up front without a target**: a requirement's
number, or the volume the outline states.

- **Expected load** and the resulting hot paths.
- **The optimizations a target needs**, each with the target it serves, the reason and the cost it
  accepts — using the stack playbook's current practice for the pinned versions.
- **Everything else waits for data**: the metric to watch and the threshold that triggers the work —
  "dashboard p95 above 500 ms, or orders above 1,000 a day: add the index on …". Optimizing for a load
  nobody stated is the over-engineering this rule prevents.
- **The known pathological cases** — the query that would table-scan, the N+1, the unbounded result set
  — and what prevents them. These are design faults, not tuning, and are fixed now.

## Test strategy

A decision, recorded, not a default — built on software-engineer's `testing.md`.

**One class is not optional: pure logic carrying a rule that was hard to get right.** Money and rounding
arithmetic, tax and commission splits, ordering and tie-breaks, parsing and code mapping,
state-transition guards, anything whose worked example took effort to get correct, and
anything an area record describes as having been wrong before. These have no I/O, so a test is cheap,
and they are exactly the code where a regression is both most likely and least visible. If this project
has such logic and no test covering it, that is a gap to name, not a preference.

**Challenge each significant flow through the four lenses** — business rules, the technical solution,
performance, security — and then through the flow's other risks, drawn from its failure matrix,
NFRs and threat model: concurrency, idempotency, resilience, data integrity, compatibility, time, or
whatever else it carries. Write down, per flow, which lenses and subjects apply and what each test
tries to break; one skipped is skipped with a reason.

```markdown
| Level | What is covered here | What is deliberately not | Command |
|---|---|---|---|
| Unit | domain rules and their worked examples, value objects | framework wiring | |
| Integration (Testcontainers) | every flow that crosses an external dependency; the flow-risk tests (concurrency, idempotency, resilience, …) | | |
| Contract | outbound providers whose shape can drift | | |
| Architecture | the architecture ADR's rules | | |
| Mutation | the domain core, with the break threshold | adapters, UI glue | |
| End-to-end | the critical journeys, across the assembled system | rules a lower level already checks | |
| Load / benchmark | the architecturally significant NFRs | | |
| Smoke | the deployed thing answers and its dependencies resolve | | |
```

**The rows are a menu, not a form.** Keep the levels this project needs. A contract test with no
outside provider, architecture tests with one module, or a load test with no performance requirement
behind it protects nothing. Mutation and architecture tests stay the default wherever there is a core
or a boundary for them to guard.

The table says what each level covers; the methods behind them are in software-engineer's
`testing.md`. The worked examples become the unit tests' data directly, and integration tests
go where money moves, data is written or a dependency is crossed, rather than aiming at coverage.

- **Integration infrastructure**: every external dependency and the container that stands in for it —
  the real engine, the vendor's emulator or a mock server — pinned to the production versions; the reset
  strategy between tests; and what CI needs to run the containers.
- **Test framework and tools**: the framework, and the libraries chosen for the other kinds of test.
- **Mutation testing**: which modules, which tool, the break threshold, and when it runs.
- **Which requirement ids are covered by a test**, and which rely on a probe, a structural check or
  nothing — this is each requirement's `Verification` field, and the strategy has to agree with it.
- **The exact verification command** per level, so an implementer and a reviewer run the same thing;
  the everyday commands live in `AGENTS.md` and are not repeated here.
- **If the project will have no automated tests, say so and say what replaces them.** "No tests" with
  nothing named in its place means nothing is verified, and every rule in this spec is protected by
  prose alone.
- **What is deliberately not tested, and why.** Configuration wiring, framework behaviour, third-party
  libraries and trivial accessors are usually right to leave alone; saying so stops the question
  recurring at review.

## Security

Security is designed here, not bolted on at review. Build on software-engineer's `security.md`.

**Data classification**: every data class the system handles — public, internal, confidential, secret,
personal — where each is stored, who may read it, and what must never be returned to a client or
written to a log.

**Threat model**, one section per trust boundary:

```markdown
### Boundary: <e.g. public API → application>
Assets: <data classes> · Actors: <roles, anonymous callers, other services> · Entry points: <endpoints, queues>

| ID | Element | STRIDE | Threat | Likelihood × impact | Mitigation | Requirement / ASVS | Test |
|---|---|---|---|---|---|---|---|
| TH-01 | order endpoint | E | customer reads another customer's order by id | high × high | object-level ownership check | NFR-007 | authz matrix test |

Accepted risks: <each with an owner and a revisit date>
```

- **The controls**: authentication, authorization per operation and per object, input validation,
  secrets handling and credential lifetime, encryption at rest and in transit, rate and size limits,
  outbound-call restrictions, security logging.
- **Model and agent features**: the tool-capability table (software-engineer `security.md` "Design and
  implementation rules"), and a threat row for every boundary the model crosses.
- **Each mitigation maps to a requirement id and a test** — a mitigation with neither is a hope.
- **Keep it current**: a change that adds a trust boundary or a data class updates the model.

## Decisions and open questions

- **Decisions** are ADRs. List the ones this spec relies on — id, title, status — and link them. A
  decision still `proposed` blocks the parts of the spec that depend on it; mark those parts.
- **Open questions** are `Q-` entries, cited where they apply.

## Quality bars

Before a part's brief, for what the part covers:

| Check | Requirement |
|---|---|
| Types | Every field has a concrete type, precision and nullability; every nullable one says what null means |
| Indexes | Each beyond the keys names the query and the target or volume that needs it |
| Flows | Each has a failure path per step, and its idempotency and concurrency decided |
| Journeys | Each "goes wrong" branch lands on a decided behaviour — a state, an error, a message the user sees |
| Rules | Each has a worked example with real numbers, and a test |
| Domain | Aggregates are rich; every plain-CRUD classification is justified |
| Versions | Every new dependency is pinned and approved |
| Vocabulary | Terms match the glossary exactly |
| Coverage | Every `Must` of the part is served by an aggregate, contract or flow; the matrix shows it |
| NFRs | Each one the part touches has a mechanism row and a verification approach |
| Security | Every trust boundary the part adds or crosses has its threats, each with a mitigation and a test |
| Decisions | Every significant decision is an ADR; none is decided in prose alone |
| Repetition and vagueness | No file restates another; no `TBD`, no `etc.`, no "as appropriate" |

Then run the test that closes the skill's "The handoff contract". What it turns up is your remaining
work: fix it, or put it in the brief.
