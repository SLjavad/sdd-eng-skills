# Application patterns

Read when a design decides how use cases receive input, reach storage and report outcomes — or a review
finds one of these patterns. You know the patterns; this file holds the house rules for them, in any
architecture style. `references/principles/design.md` governs: the rich domain model, one error
convention, concurrency and idempotency, and "Balance" — each pattern names a present need.

## Contents
- Commands and queries
- CQRS
- Repository
- The read side
- Specification
- Unit of work
- Result type
- Choosing the persistence shape
- Patterns left out

## Commands and queries

- **A command is one business task, named in the domain's language** — `PlaceOrder`, `CancelOrder` —
  never `SetOrderStatus`, never `UpdateOrder` with every field optional.
- **A command changes state and returns little**: the new identifier, or the outcome of a business
  rule. **A query changes nothing** — no "get and mark as read", no lazily created record — so callers
  can repeat, cache and retry it without thinking.
- **Both are plain data**, immutable where the language allows, with no behaviour and no framework
  type; the driving adapter maps its request into one.
- **One handler per command or query.** A class that handles twelve commands is a service with the
  same problems under a new name.
- **Validate the command's shape before the handler runs**, reporting every problem at once; the
  domain still enforces its invariants (`design.md`).

## CQRS

It comes in degrees, each costing more than the last — choose the lowest that solves a problem the
project actually has, per module, and record it in the ADR:

| Degree | What is separate | Earns its place when | Costs |
|---|---|---|---|
| **Separate handlers** | commands and queries are different types with different handlers | almost always — this is the default shape of a use case | nothing beyond the handlers |
| **Separate models, one store** | writes go through aggregates; reads project from the same database into read models | the read shapes differ from the aggregates, or loading aggregates for a list is slow | a second set of types, kept in step with the schema |
| **Separate stores** | a read store, often denormalized, fed by events from the write side | read and write loads differ by orders of magnitude, or the read side needs a different technology | eventual consistency, synchronization, an outbox, idempotent projections, rebuilds |

- **Most systems need only the first two**, and only parts of a system need more — a bounded context,
  not the whole. CRUD-shaped domains do not need it; a reporting database can relieve a heavy query.
- **Separate stores are eventually consistent.** Say what a user sees right after their own write —
  read-your-own-writes, a version the client waits for, or a stated delay — and how a command acting
  on stale data is detected (an optimistic concurrency token, `design.md`).
- **The read store is fed through an outbox** with idempotent projections
  (`references/architecture/event-driven.md`), and it can be rebuilt from the source of truth; a read
  store nobody can rebuild is a second source of truth.
- **CQRS does not require event sourcing**, messaging or a dispatcher library. Each is its own decision.

## Repository

Use one where the architecture keeps persistence out of the core, or where an aggregate's loading rules
deserve one home (`design.md`).

- **One repository per aggregate root, never per table.** It loads and saves the whole aggregate.
- **Its methods are named for the domain's needs** — `findByReference(reference)`,
  `findAwaitingShipment(warehouse)` — and return aggregates, or plain results for a check such as
  `existsWithEmail(email)`.
- **No generic repository** — `Repository<T>` with `getAll`, `find(predicate)`, `update(entity)`. It is
  the ORM restated with less power, and it spreads query knowledge into every caller.
- **Never return a composable query object** — the ORM's deferred query type, or anything a caller can
  keep adding conditions to. The ORM leaks through the port and evaluation escapes its control.
- **The repository does not commit.** The use case commits once (Unit of work, below).
- **Fakes are an in-memory collection** behind the same small contract; the real repository is tested
  against the real database in a container (`references/quality/testing.md`) — a fake never proves a
  query.
- **Misuse**: a repository method per screen (`getOrdersForDashboardPage`) — that is the read side;
  business rules inside the repository; a service whose methods only forward to a repository.
- **Simpler**: where the ADR lets the use case use the ORM directly (see "Choosing the persistence
  shape"), the ORM's context already is a repository and a unit of work; another one over it needs its
  own reason.

## The read side

- **Reads bypass the aggregates.** A query projects straight from the store into its result type,
  selecting only the fields it returns.
- **A query handler, or a read port named for what it answers** — `OrderSummaries`, `ProductSearch` —
  owns the query. Hand-written SQL is fine here; the integration test proves it.
- **Read models are plain data, shaped for the consumer**, with no domain logic (`design.md` "What
  stays plain on purpose"). One per screen or endpoint is normal.
- **Paging, filtering and sorting are part of the query's contract**: bounded page sizes, sorting only
  on indexed or declared fields, and a stable order so a page is never repeated or skipped.
- **Authorization applies to reads too** — the query filters to what the caller may see, never by
  loading everything and filtering afterwards.
- **Misuse**: a read model reused as a command's input; a query that writes; an aggregate exposed as a
  query result because "it already has the fields".

## Specification

- **Earns its place** when one business rule — what makes an invoice overdue — is needed both to check
  an object in memory and to select records from the store, or when rules are combined in ways that
  vary by use case. It holds the domain knowledge itself, and translates itself to the store's
  criteria in the persistence adapter. Combinators only once rules are actually combined.
- **Misuse**:
  - a generic specification carrying whatever condition the caller passes in — no domain knowledge, a
    query object with extra steps;
  - a specification used as a validator for an invariant — invariants live in the entity, which is
    never invalid (`design.md`);
  - a specification for a rule used once.
- **Simpler**: a well-named method on the entity (`invoice.isOverdue(today)`) plus one well-named
  repository method applying the same rule in the query, with a test that proves they agree.

## Unit of work

- **One use case, one unit of work, one commit.** The handler, or the pipeline around it, commits once
  at the end; a repository, a domain service or an event handler never commits behind its back.
- **Most ORMs already are one.** Do not wrap the ORM's context in a second abstraction with the same
  methods.
- **Two aggregates in one commit** are fine in one module when the use case needs them consistent
  together; across modules, databases or services it is not a unit of work — each side commits its
  own change, joined by a synchronous command or an outbox event
  (`references/architecture/modular-monolith.md` "Commands between modules"), and by a saga when the
  steps must all complete or be compensated (`references/architecture/event-driven.md`).
- **The commit is where concurrency is decided**: an optimistic concurrency conflict surfaces here,
  and the use case states what the caller gets — a re-run of the whole use case
  (`references/patterns/resilience.md` "Retry"), a conflict response, or a merge (`design.md`
  "Concurrency and idempotency").
- **Domain events raised during the work** are dispatched at a point the project states — inside the
  transaction, or after the commit through an outbox (`references/patterns/code.md` "Observer and
  in-process events").
- **No transaction held open across user interaction or a remote call.** Load, decide, commit; call the
  slow outside system before or after, never while holding locks.

## Result type

An expected business outcome — out of stock, insufficient funds, already cancelled — is a typed result
the caller must handle; a broken invariant or a bug fails fast (`design.md`, one error convention).

- **The failure cases of one use case are a closed, named set** with stable codes, so the driving
  adapter maps each to a delivery format exactly once.
- **Only for outcomes the caller must decide about.** Not for I/O errors, a lost connection or missing
  configuration — handled once at the top — nor for bugs, which need their stack trace, nor where
  callers only care whether it worked.
- **Do not rebuild exception handling out of results.** A result that wraps every exception is
  try/catch with worse tools.
- **Never ignore a result.** A dropped failure is a silent wrong answer; use the language's or the
  analyzer's must-use support where it has one.
- **Where the language's idiom is exceptions for business outcomes**, follow the project's recorded
  convention — one convention per codebase beats a mixture of two.

## Choosing the persistence shape

The project picks one write-side shape per module, records it in the architecture ADR, and the
architecture tests enforce it:

- **A port in front of persistence** — a repository per aggregate and one way to commit; the default
  where the core must not know the persistence technology (`references/architecture/clean.md`).
- **The use case uses its data access directly** — fewer types; fits vertical slices and small
  modules, and a Clean module only where the ADR allows that one outward reference
  (`references/architecture/vertical-slice.md`).

Either shape is implemented with an ORM, a thin data mapper or plain SQL — a stack decision, not a
third shape. Plain SQL fits where the ORM cannot map the aggregate, a legacy schema fights it, or a
hot write needs an exact statement; the mapping is then tested against the real database. The read
side may differ from the write side.

## Patterns left out

- **Active record** — persistence enters the domain; acceptable only for a module recorded as plain
  CRUD (`design.md`).
- **Transaction script** — the starting point of a slice, which moves to the rich model once rules
  appear (`references/architecture/vertical-slice.md`).
- **Service layer** — the application ring's handlers already are one; a service per entity that only
  forwards is the anemic model.
- **Event sourcing** — a decision with its own costs (`references/architecture/event-driven.md`), never
  a side effect of choosing CQRS.
- **Saga** — coordination across aggregates or services (`references/architecture/event-driven.md`).
- **Identity map, lazy load, data mapper internals** — the ORM's business, not the application's.
