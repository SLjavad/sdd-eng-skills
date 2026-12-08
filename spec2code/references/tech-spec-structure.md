# Phase 3, part 1 — Technical spec: structure

**Goal:** the roadmap. Exact about what an implementer could not guess or would get wrong — the rules,
money, security, user-facing text, the schema, the contracts between modules, concurrency and
consistency — so that two
implementers working from it would build the same behaviour. Vagueness there becomes improvisation
later. How it is built in code is the plan step's latitude, not the spec's.

This part fixes **what exists**: the stack, the detail of the architecture decided at setup, domain,
data, contracts. Part 2, `tech-spec-behaviour.md`, fixes how it behaves and how you will know it
works.

**Hard rule: no product decisions and no new requirements.** If writing this surfaces a question about
what the product should do, go back to phase 1. If it surfaces a requirement nobody wrote down, add it
in phase 2. Neither gets settled here, and neither gets buried in a design paragraph.

**Hard rule: the tech spec satisfies the requirements, so it cites them.** Every aggregate, contract,
flow and performance decision names the `FR-`/`NFR-` ids it serves, and you fill in the `Tech spec`
column of the traceability matrix as you go. A design element serving no requirement is
either scope creep or a missing requirement — resolve which; do not leave it.

Write to `docs/specs/03-tech/` — or, for a later change, as tech deltas (`changes.md`). Significant
decisions go to `docs/adr/`.

## Write only what is not written yet

Phase 3 is the core — stack, architecture, domain, data, contracts — then the flows that need one and
one short quality page (part 2). It is the same for every standard project; what scales it is this:

- **Before each step, ask what it will add that no file already holds.** A step whose output would
  restate earlier files is skipped; tell the user which step and why. If the answer is "a little",
  propose skipping it rather than writing it.
- **Coarse by default.** The tech spec describes modules, aggregates, data and contracts, and the
  module layout once, in `architecture.md`. How the code inside a module is organised beyond that is
  the implementer's, following software-engineer and the stack playbook.
- **No optimization up front.** Nothing is tuned for a load no requirement states; part 2, Step 9,
  writes the metric and the threshold that would trigger the work.

## Contents
- Write only what is not written yet
- The files
- Step 1 — Choose the stack, with the user
- Step 2 — Architecture
- Step 3 — Domain model
- Step 4 — Data model
- Step 5 — Contracts

## The files

| File | Holds |
|---|---|
| `stack.md` | One line per concern: choice, pinned version, when its support ends, the ADR that decided it |
| `architecture.md` | Style, modules and dependency direction, the module layout, composition root, shared pieces, forbidden leaks, diagram |
| `contexts.md` | Where there is more than one bounded context: the context list, a record per context, the context map |
| `domain/<aggregate>.md` | One aggregate: its rules, invariants, states and operations, and its fields by name only |
| `data/<store-or-context>.md` | Tables or collections for one store or bounded context — the one place types are written |
| `contracts/<surface>.md` | One API area, message group, module's offer to other modules, or outbound integration per file — the one place payloads are written; `contracts/errors.md` holds the error taxonomy |
| `flows/`, `quality.md` | Part 2 |

**Each fact has one home** — the file this table gives it. A domain file names a field, an event or a
call; its type, payload or shape lives in the data or contract file, and is linked, not repeated. A
limit a caller can hit — a length, a range — is validated in the contract, and the column follows it.

**Where the project's practices merge files**, a small system may keep each aggregate with its tables
in one file, the endpoints and the error taxonomy in one `contracts.md`, and all flows in `flows.md`
— as long as no file passes 300 lines and each still holds one coherent topic.
The ids stay in the headings; split a file again when it outgrows the cap.

The rationale of every significant decision lives in its ADR. These files state the choice in one line
and link the ADR — never a copy of the reasoning, which would drift.

## Step 1 — Choose the stack, with the user

The stack is **not** assumed and **not** inherited from whatever you saw last. It is the first decision
of this phase, and it is the user's to make. Discuss it, then record it.

**Start from the architecturally significant NFRs**, which phase 2 flagged for exactly this. Every stack
ADR cites them by id: if nothing in the requirements drove the choice, it was made on preference, and
saying so honestly is better than dressing it up.

Bring the user a recommendation with reasons and real alternatives — researched, not remembered
(`discovery.md`, "Research"). What to weigh:

- **The architecture decided at setup** — its shape and the size it was chosen for.
- **Fit to the problem.** Heavy concurrency, heavy data, heavy UI, scheduled batch, real-time — these
  point different ways.
- **The scale numbers from the product spec.** Do not choose for a scale nobody stated.
- **Obligatory integrations.** An SDK that exists for one ecosystem and not another decides more than
  taste does.
- **Deployment and runtime environment.** Where does this run, and what already exists there for logs,
  metrics, CI and secrets.
- **Persistence shape.** Relational, document, key-value, search, time-series, or several — driven by
  the access patterns, not by preference.
- **Lifespan.** A tool used for one season and a system maintained for five years justify different
  structure.
- **Support horizon and licences.** How long each pinned version is supported, and each licence.

**Apply the project's rules** from `AGENTS.md` — licences, version policy, tools — without asking
again; they are the user's decisions already.

Record each significant choice as an ADR (software-engineer `decision-records.md`) with status
`proposed`, and get the user's decision before writing the rest of this phase — the playbook and every
later step depend on it. Then summarize in `stack.md`:

```markdown
| Concern | Choice | Version | Support ends | ADR |
|---|---|---|---|---|
| Language / runtime | | | | |
| Framework | | | | |
| UI / client | | | | |
| Identity and access | | | | |
| Persistence, data access and migrations | | | | |
| Messaging: broker, outbox and inbox / jobs | | | | |
| Event envelope and contract format | | | | |
| Workflow engine | | | | |
| Resilience | | | | |
| Caching | | | | |
| In-process dispatch | | | | |
| Testing (unit, integration, mutation, architecture) | | | | |
| Build / CI | | | | |
| Hosting / runtime target | | | | |
| Observability | | | | |
```

Write `none` for a concern the system does not have, and add a row for one this table does not list.
**Pin versions.** "Latest" is not reproducible and will not be the same next month. The versions and
support dates live only here; the playbook does not repeat them.

**Then write the stack playbook** — `docs/engineering/stack-<name>.md` for each stack, following
software-engineer's `modern-practices.md`: the current idioms, performance practice, superseded
patterns and test toolchain for exactly these versions, researched and dated. The rest of the tech spec
is written concretely in that ecosystem — its real type names, project layout and idioms. Generic
pseudo-guidance is what this phase exists to avoid.

## Step 2 — Architecture

The shape and the internal style were decided at setup, in the architecture ADR (`setup.md`). First
check them against the architecturally significant NFRs, and add those ids to the ADR as a dated
addendum. If a requirement contradicts the decision, stop and propose a superseding ADR — the user
decides. Never make the architecture heavier here on your own: every layer is paid for by every later
change. Then detail it:

- **The bounded contexts**, where there is more than one: the list, a record per context and the
  context map, in `contexts.md` (software-engineer `ddd-strategic.md` "Recording the contexts" and
  "The context map"). Modules follow the contexts, and the architecture ADR points to the file.
- **The architecture ADR's module table** — each module's classification, style, persistence shape,
  CQRS degree and event sourcing (software-engineer `decision-records.md` "The architecture ADR",
  `application.md` "CQRS" and "Choosing the persistence shape") — proposed in the same dated
  addendum and decided by the user at this phase's gate.
- **Module boundaries and the dependency direction.** List every module and what it may depend on.
  Dependencies point inward, toward policy. State what the domain is forbidden to know.
- **The module layout** — the folders or packages every module follows — once, here; never per module.
- **The composition root** — the one place that wires everything.
- **Shared pieces no module owns** — the host, a shared kernel, shared plumbing, the test kit: one line
  each, saying what it holds. Everything a module owns lives in that module's domain, data and
  contract files, and is not listed again.
- **What must not leak inward.** Name the concrete types: the HTTP request, the provider's DTOs, the
  framework's attributes — and the ORM context, where the chosen style keeps the domain free of it.
- **A diagram**, as Mermaid `graph`: modules as boxes, arrows for the allowed dependency direction only.
- **Architecture tests** that enforce the above, where there is a boundary worth enforcing — recorded
  as the architecture ADR's *Confirmation* in the same dated addendum, and built by an early plan step.

Then the check for the chosen style: does anything depend in a forbidden direction, and does the
design show any of the style's signs of drift (software-engineer `references/architecture/`, the
style's own file)? If so, say where and fix the design before continuing.

### The walking skeleton

Once the user has approved the stack and the architecture, build the skeleton while the rest of this
phase is written. It is purely technical — no business rule, because none is specified yet: the
solution and host, the module layout, one database round trip through that layout, the test kit with
its containers, the verification command, CI where the project has it, and one end-to-end check of a
page or endpoint that carries no rule. It proves the stack and the toolchain before the specs depend
on them.

It is one step, written from the plan's step template (`plan.md`) as a small change
(`YYYY-MM-DD-walking-skeleton`) and verified like any other. It cites the stack ADR and the
architecturally significant NFRs it proves, and fills no traceability cell — the plan's steps do. In
multi-agent mode the coder builds it while the lead goes on specifying. What it teaches — a tool that
fails, a version that does not work — goes back into `stack.md` and the playbook before the plan is
written.

## Step 3 — Domain model

Domain entities are **rich** — software-engineer's `design.md` has the rules. One file per aggregate:

- **The aggregate root and its entities**: what each represents, its identity, and its fields by name
  — their types live in the data model.
- **Behaviour**: the intention-revealing operations the aggregate exposes, each with the invariants it
  enforces, the outcomes it can return, and any event it raises, by name — only where something else
  must react. An event another module receives has its payload in its contract; one handled inside the
  module is named only. Each interaction with another module crosses as a command or as an event, not
  both (software-engineer `modular-monolith.md` "Commands between modules").
- **Invariants**, stated as rules, each with where it is enforced. An invariant with no enforcement
  point is a comment. A lock, an upsert or a read order that correctness depends on is written in the
  invariant it protects — "missing items are inserted at 0, then locked in ascending id" — never as a
  list of repository methods.
- **Value objects that carry a rule** — money and its rounding, a code that must validate — and the
  rule. A type that only wraps a field is the implementer's choice.
- **The rules and algorithms it enforces**, written here with their worked examples (part 2, Step 7)
  — next to the invariant that uses them, not in a second file.
- **Lifecycle**: for anything with states, the state machine as Mermaid `stateDiagram-v2` — states,
  allowed transitions, who triggers each, and which transitions are forbidden.
- **Operations that are single calls on purpose**, because they represent one fact and must not be
  separable.
- **What is exposed read-only**, and what reads bypass the aggregate through projections.
- **Classification**: rich (the default), or plain CRUD with the reason it has no invariants to protect.
  The user approves every plain-CRUD classification at the gate. Plain CRUD needs no domain file: one
  line in its module's data file — what it stores — is enough.

## Step 4 — Data model

Concrete, per store. Not descriptions of fields — the fields.

- **Per table or collection**: name, purpose, and every column with **exact type, precision or length,
  nullability, default, and unit** where it has one.
- **Keys**: primary, foreign, and every unique constraint. For each unique constraint, what duplicate it
  prevents — including the ones that arbitrate idempotency.
- **Concurrency**: the version or concurrency token on every row two writers can contend for.
- **Indexes beyond the keys only for a query a requirement's target or the stated volume makes slow**,
  each with the query it serves. Any other index waits for its measurement (part 2, Step 9).
- **Referential behaviour**: cascade, restrict, or set-null, per relationship, with the reason.
- **Nullability semantics**: for each nullable column, what null *means* — not yet known, not
  applicable, or genuinely absent. These are different and get confused.
- **What is stored versus computed**, and for anything derived-but-stored, how it is kept from drifting
  from its inputs.
- **What is stored for irreversibility**: raw payloads, rates applied, original figures — anything that
  cannot be recomputed once a conversion, rounding or aggregation has happened.
- **Sensitive columns**: which hold personal, financial or secret data, and how each is protected.
- **Migration strategy**: how schema changes are applied, whether existing rows are backfilled, and what
  a null means in rows written before a column existed.
- **Retention and volume**: expected row counts and growth, and what is ever deleted.

## Step 5 — Contracts

Every surface one part of the system offers another, fully specified — to the outside world, and
between modules.

- **Per endpoint**: method, path, authentication and the authorization rule (who may call it, on which
  objects), request shape with types and validation rules, response shape with types, every status
  code it can return, the error body, and what a repeated call returns.
- **Per message or event**: name, transport, queue or topic, payload with types, publisher, consumers,
  delivery guarantee, idempotency key, ordering key, and the envelope with its schema version
  (software-engineer `event-driven.md` "Contracts and versioning").
- **Per outbound call**: the service, the operation, request and response shapes, and a link to its
  row in the resilience table (`quality.md`, Step 8) — timeout, retry, and what your system
  does when it fails or never answers.
- **Per module, what it offers other modules**: its operations grouped by topic, each with its inputs,
  results and failures. The code form — an interface, a protocol, a package's public functions — is
  the stack's, decided once in its playbook. Any view or table another module may read, under its ADR
  (software-engineer `modular-monolith.md` "Data ownership"), is listed here by name, pointing to its
  columns in the data file — so no consumer reaches for the base tables.
- **Plain CRUD surfaces** need one paragraph each: the resource, its field rules and its refusals.
- **Versioning**: how a breaking change is introduced.
- **The error taxonomy**, in `contracts/errors.md`: the categories of failure, the status or code each
  maps to, and what the caller is expected to do about it. One shape, defined once.

Continue with `tech-spec-behaviour.md`.
