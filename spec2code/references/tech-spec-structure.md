# Technical spec: structure

**Goal:** the technical answer to the approved problem — first a foundation the whole product can stand
on, then the design of one part at a time. Exact about what an implementer could not guess or would get
wrong: the rules, money, security, user-facing text, the schema, the contracts between modules,
concurrency and consistency. How it is built in code is the plan step's latitude, not the spec's.

**Hard rule: nothing here starts before the business outline is approved.** Every choice follows from a
requirement and cites it.

**Hard rule: no product decisions and no new requirements.** A question about what the product should do
goes to the user; the answer goes into the requirements before the design uses it. Neither gets buried
in a design paragraph.

**Every aggregate, contract, flow and performance decision names the `FR-`/`NFR-` ids it serves**, and
you fill in the `Tech spec` column of the traceability matrix as you go. A design element serving no
requirement is either scope creep or a missing requirement — resolve which.

Write to `docs/specs/03-tech/` — or, for a later change, as tech deltas (`changes.md`). Significant
decisions go to `docs/adr/`.

## Contents
- Foundation and parts
- The files
- Step 1 — Ask the technical questions, now
- Step 2 — Choose the architecture and the stack, with the user
- Step 3 — Detail the foundation
- The skeleton
- Step 4 — Domain model
- Step 5 — Data model
- Step 6 — Contracts

## Foundation and parts

| | The foundation fixes, once | Each part adds, for itself |
|---|---|---|
| Architecture | shape, style, modules known so far, dependency direction, layout | a module or a boundary it needs |
| Stack | every concern the skeleton needs, pinned; the playbook | a library only it needs |
| Domain and data | the main entities, how they relate, who owns each; ids, money, time and deletion conventions | its aggregates, rules, tables and columns |
| Contracts | the error shape, versioning, how modules call each other | its endpoints, events and outbound calls |
| Security | identity, the authorization model, how customers' data is kept apart, secrets | its threats and their mitigations |
| Quality | how each key requirement will be met | its flows, tests and performance work |

- **The foundation is short.** It answers the key requirements and what the skeleton needs, and stops.
  Before writing anything else, ask whether the first part could start without it; if so, leave it.
- **Coarse by default.** Describe modules, aggregates, data and contracts, and the module layout once,
  in `architecture.md`. How the code inside a module is organised beyond that is the implementer's,
  following software-engineer and the stack playbook.
- **Write only what no file already holds.** Skip a step whose output would restate earlier files.
- **No optimization up front.** Nothing is tuned for a load no requirement states.

## The files

| File | Holds |
|---|---|
| `stack.md` | One line per concern: choice, pinned version, when its support ends, the ADR that decided it |
| `architecture.md` | Style, modules and dependency direction, the module layout, composition root, shared pieces, forbidden leaks, diagram |
| `contexts.md` | Where there is more than one bounded context: the context list, a record per context, the context map |
| `domain/<aggregate>.md` | One aggregate: its rules, invariants, states and operations, and its fields by name only |
| `data/<store-or-context>.md` | Tables or collections for one store or bounded context — the one place types are written |
| `contracts/<surface>.md` | One API area, message group, module's offer to other modules, or outbound integration per file — the one place payloads are written; `contracts/errors.md` holds the error taxonomy |
| `flows/`, `quality.md` | `tech-spec-behaviour.md` |

**Each fact has one home** — the file this table gives it. A domain file names a field, an event or a
call; its type, payload or shape lives in the data or contract file, and is linked, not repeated. A
limit a caller can hit — a length, a range — is validated in the contract, and the column follows it.

**Start with few files.** A small system may keep each aggregate with its tables in one file, the
endpoints and the error taxonomy in one `contracts.md`, and all flows in `flows.md`. The ids stay in the
headings; split a file when it outgrows 300 lines or stops being one topic.

The rationale of every significant decision lives in its ADR. These files state the choice in one line
and link the ADR — never a copy of the reasoning, which would drift.

## Step 1 — Ask the technical questions, now

The problem is approved, so technology may finally be discussed. Collect what the user mentioned early
and the register deferred until here, then run the technical side of software-engineer's sweep
("Resolving ambiguity"), asking as `discovery.md` describes. Beyond it, ask about: where it will run and
what exists there for logs, metrics, CI and secrets; the systems it must live beside; how long it must
last; whether any part must scale or deploy separately; the project's own technical rules — licences,
versions, runtime and tools, git — and, if not yet said, how many agents will work on it and in which
roles (`roles.md`).

## Step 2 — Choose the architecture and the stack, with the user

Neither is assumed, and neither is inherited from whatever you saw last. Start from the key
requirements: every choice cites the ids that drove it. If nothing in the requirements drove a choice,
it was made on preference, and saying so honestly is better than dressing it up.

Bring the user a recommendation with reasons and real alternatives — researched, not remembered
(`discovery.md`, "Research").

**The architecture:**

- **The shape — the lightest one the stated scale needs**: one deployable, a modular monolith, or
  services. When each fits is in software-engineer's `references/architecture/` — `modular-monolith.md`
  and `microservices.md`; services only for a stated need.
- **The internal style, per module** — Clean or vertical slices, chosen from each style's "When it
  fits" (`clean.md`, `vertical-slice.md`) and the module's classification (`ddd-strategic.md`
  "Subdomains"). Name the modules the capabilities point to; a capability is not automatically one.
- **Never heavier than the requirements ask**: every layer is paid for by every later change.

**The stack** — what to weigh:

- **Fit to the problem and the architecture.** Heavy concurrency, heavy data, heavy UI, scheduled
  batch, real-time — these point different ways.
- **The volume the outline states.** Do not choose for a scale nobody stated.
- **Obligatory integrations.** An SDK that exists for one ecosystem and not another decides more than
  taste does.
- **Where it runs**, and what already exists there.
- **Persistence shape.** Relational, document, key-value, search, time-series, or several — driven by
  the access patterns, not by preference.
- **Lifespan, support horizon and licences.** How long the system lives, how long each pinned version
  is supported, and each licence.

Record each significant choice as an ADR (software-engineer `decision-records.md`) with status
`proposed`; the user decides them with the foundation. The architecture ADR is the first
(`decision-records.md`, "The architecture ADR"). Then summarize the stack in `stack.md`:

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

Keep the rows the system has now, and add one when a part brings a new concern.
**Pin versions.** "Latest" is not reproducible and will not be the same next month. The versions and
support dates live only here; the playbook does not repeat them.

**Once the user approves the stack, write the playbook** — `docs/engineering/stack-<name>.md` for each
stack, following software-engineer's `modern-practices.md`: the current idioms, performance practice,
superseded patterns and test toolchain for exactly these versions, researched and dated. Every part is
then designed concretely in that ecosystem — its real type names, project layout and idioms.

## Step 3 — Detail the foundation

In `architecture.md`, at the level the foundation column above gives:

- **The bounded contexts**, where there is more than one: the list, a record per context and the
  context map, in `contexts.md` (software-engineer `ddd-strategic.md` "Recording the contexts" and
  "The context map"). Modules follow the contexts, and the architecture ADR points to the file.
- **Module boundaries and the dependency direction.** List every module and what it may depend on.
  Dependencies point inward, toward policy. State what the domain is forbidden to know, naming the
  concrete types: the HTTP request, the provider's DTOs, the framework's attributes — and the ORM
  context, where the chosen style keeps the domain free of it.
- **The module layout** — the folders or packages every module follows — once, here; never per module —
  and **the composition root**, the one place that wires everything.
- **Shared pieces no module owns** — the host, a shared kernel, shared plumbing, the test kit: one line
  each.
- **A diagram**, as Mermaid `graph`: modules as boxes, arrows for the allowed dependency direction only.
- **The main data model**: the main entities, how they relate and which module owns each, plus the
  conventions every table follows — ids, money, time, deletion, history, and how customers' data is kept
  apart. No columns yet.
- **How each key requirement will be met** — one row each in `quality.md` (`tech-spec-behaviour.md`,
  "Performance, and how every NFR is met").
- **The security model**, with the ASVS level it must reach (`requirements.md`, "Non-functional
  requirements"; `tech-spec-behaviour.md`, "Security"), and **the error shape** (Step 6).
- **Architecture tests** that enforce the above, where there is a boundary worth enforcing — recorded
  as the architecture ADR's *Confirmation*, and built with the skeleton.

Then check it: does every key requirement have the thing that will meet it, does anything depend in a
forbidden direction, and does the design show any of the style's signs of drift (software-engineer
`references/architecture/`, the style's own file)? Run the pre-mortem (`discovery.md`), and write the
proposed order of the parts into the plan index (`plan.md`, "Cut the work into parts").

**Then stop.** Present the architecture, the stack and the main data model in the conversation, each
with the requirement behind it and the alternative you rejected, the order of the parts, and what you
assumed. Get the user's decision before any code, and record it: the ADRs become `accepted` and the
files `approved`, with the date. When a part later contradicts the foundation, stop and propose a
superseding ADR.

## The skeleton

The first code: the whole structure, running, with almost nothing in it. It carries no business rule —
the solution and host, the module layout, sign-in where the product has it, one database round trip
through that layout, the test kit with its containers, the architecture tests, the verification command,
CI where the project has it, and one end-to-end check of a page or endpoint. It proves the foundation
before anything depends on it.

It is one plan step, `S-01`, written from the step template (`plan.md`) and verified like any other. It
cites the ADRs and the key requirements it proves. What it teaches — a tool that fails, a version that
does not work — goes back into `stack.md` and the playbook at once. Show it running to the user, with
the brief of the first part.

## Step 4 — Domain model

Steps 4 to 6 are done per part, for what that part needs.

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
- **The rules and algorithms it enforces**, written here with their worked examples
  (`tech-spec-behaviour.md`, "Rules and algorithms") — next to the invariant that uses them, not in a
  second file.
- **Lifecycle**: for anything with states, the state machine as Mermaid `stateDiagram-v2` — states,
  allowed transitions, who triggers each, and which transitions are forbidden.
- **Operations that are single calls on purpose**, because they represent one fact and must not be
  separable.
- **What is exposed read-only**, and what reads bypass the aggregate through projections.
- **Classification**: rich (the default), or plain CRUD with the reason it has no invariants to protect.
  Name every plain-CRUD classification in the part's brief. Plain CRUD needs no domain file: one line in
  its module's data file — what it stores — is enough.

## Step 5 — Data model

Concrete, per store. Not descriptions of fields — the fields.

- **Per table or collection**: name, purpose, and every column with **exact type, precision or length,
  nullability, default, and unit** where it has one.
- **Keys**: primary, foreign, and every unique constraint. For each unique constraint, what duplicate it
  prevents — including the ones that arbitrate idempotency.
- **Concurrency**: the version or concurrency token on every row two writers can contend for.
- **Indexes beyond the keys only for a query a requirement's target or the stated volume makes slow**,
  each with the query it serves. Any other index waits for its measurement.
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

## Step 6 — Contracts

Every surface one part of the system offers another, fully specified — to the outside world, and
between modules.

- **Per endpoint**: method, path, authentication and the authorization rule (who may call it, on which
  objects), request shape with types and validation rules, response shape with types, every status
  code it can return, the error body, and what a repeated call returns.
- **Per message or event**: name, transport, queue or topic, payload with types, publisher, consumers,
  delivery guarantee, idempotency key, ordering key, and the envelope with its schema version
  (software-engineer `event-driven.md` "Contracts and versioning").
- **Per outbound call**: the service, the operation, request and response shapes, and a link to its
  row in the resilience table (`quality.md`) — timeout, retry, and what your system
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

Continue with `tech-spec-behaviour.md` for the flows, rules, tests and threats the part needs.
