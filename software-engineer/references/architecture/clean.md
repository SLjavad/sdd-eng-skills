# Clean Architecture

Read when the project's architecture ADR chose Clean Architecture — for the whole system, or for one
module of a modular monolith. You know the style; this file holds the house rules for it, on top of
`references/principles/design.md`, which still applies in full. A project that says "hexagonal" or
"onion" follows the same rules under other names.

## Contents
- When it fits
- The rings
- The dependency rule in practice
- Use cases
- Validation and authorization
- Persistence
- Mapping between rings
- Errors
- Lighter boundaries
- Testing
- Signs of drift
- Moving a module in or out

## When it fits

Where the business rules are complex and long-lived and must be testable without the database, the web
framework or any outside system — several adapters for one core, external systems that will change. It
costs a ring of ports and adapters around every use case, and that cost is wasted on plain data entry.

- **CRUD, reporting, admin lookups, a short-lived tool** — vertical slices or one well-organised
  project, not Clean. A Clean core with four projects and a request pipeline for six endpoints is
  over-engineering, a defect by `design.md` "Balance".
- **Per module, not per system.** In a modular monolith the core domain can be Clean while a
  supporting module is slices; the architecture ADR records each module's style.

## The rings

The project's ADR fixes which rings exist; add none it did not choose. The common form:

| Ring | Holds | Depends on | Never contains |
|---|---|---|---|
| **Domain** | entities, value objects, domain events, domain services, domain errors | nothing but the language and pure libraries | a framework, ORM or serializer type; any I/O |
| **Application** | one handler per use case, its command or query, the ports it needs, application errors | Domain | an HTTP or vendor SDK type; an ORM type, unless the ADR allows it ("Persistence") |
| **Adapters** | endpoints and controllers, presenters, port implementations — persistence, gateways, message publishers and consumers — and their mapping | Application, Domain | business rules |
| **Composition root** | the host's startup: configuration and the wiring of every port to its adapter | everything | anything else |

- **Driving and driven adapters never know each other**; only the composition root does.
- **Split the adapters by concern** — persistence, messaging, each external system — once one adapter
  package would pull in unrelated dependencies.
- **No shared "common" package that everything references.** It becomes the place where a framework
  type slips into the domain. What the domain needs, the domain owns.

## The dependency rule in practice

- **A port lives with the code that needs it and is named for the need** — `OrderStore`,
  `PaymentGateway`, `Clock` — not for a technology. The technology names the adapter.
- **Nothing outer crosses inward in its own format.** No request object, ORM entity or provider DTO
  enters a use case; the adapter converts it to the command, or to a type the domain owns.
- **Only the composition root knows everything** — an endpoint never constructs an adapter.
- **The check**: take the web and persistence adapters, with their framework and driver packages, out
  of the build. The domain and the application must still compile and their tests still run. The
  architecture tests run this check on every build.

## Use cases

- **One use case is one operation in the domain's language** — `CancelOrder`, `IssueRefund` — not
  create/read/update/delete on a table. The application ring's top level lists the use cases, grouped
  by feature; a top level of `Services/`, `Helpers/` and `Models/` says only how it is built.
- **Each feature keeps its command, handler and input validation together**, in one folder.
- **A handler orchestrates and does not decide**: authorize, load, call domain behaviour, save,
  respond. A business rule in a handler is in the wrong ring (`design.md` "Rich domain model").
- **Input is a command or query** (`references/patterns/application.md` "Commands and queries");
  **output is a plain result**, mapped by the driving adapter. An output port and presenter earn their
  place only where one use case serves several delivery formats that shape the result differently.
- **One use case, one commit** (`application.md` "Unit of work").
- **A handler never calls another handler.** Shared logic belongs in the domain, and an operation that
  needs both runs as one use case.
- **Cross-cutting steps** wrap the handlers as a pipeline once several handlers repeat them
  (`references/patterns/code.md`); for one or two, the handler does it inline.

## Validation and authorization

Each kind of check has one home:

- **Input shape** — required fields, lengths, formats: the use case's input validation, reporting
  every problem at once, before any domain object is touched.
- **Invariants**: the domain, always, even when input validation already checked the same thing — an
  entity cannot be invalid (`design.md`).
- **Rules that need data** — uniqueness, existence, limits across records: the use case, through a
  port, and backed by a database constraint, since a read-then-write check is a race (`design.md`
  "Concurrency and idempotency").
- **Authentication** at the driving adapter; **authorization** of the operation — may this caller
  cancel this order — in the use case, where a second entry point cannot bypass it.

## Persistence

The patterns are in `references/patterns/application.md`. Clean adds where each part lives:

- **The domain does not reference the ORM.** Mapping lives in the persistence adapter, as the ORM's
  external configuration; no persistence or serialization attributes on domain types.
- **The default shape is a port in front of persistence**: the repositories and the one way to commit
  are ports the application owns, implemented in the persistence adapter.
- **The use case using the ORM directly** is allowed in a Clean module only when the ADR says so and
  the ORM is not expected to change. The ORM package is then the one outward reference the
  application may have, and the architecture tests allow exactly that one.
- **Read ports live in the application ring** beside the queries that use them; their implementations
  live in the persistence adapter.

## Mapping between rings

Map where two rings truly need different shapes, and nowhere else — a model and a mapper at every
boundary for every operation is the most common Clean over-engineering.

- **The command and query are the input DTOs**; no separate request model for the use case.
- **The persistence mapping is the ORM's configuration** of the domain types; a separate persistence
  model only where the ORM cannot map the domain's private state.
- **Queries project directly into their response model.**
- **An API contract is never a domain type, and a domain type is never an API contract** — that one
  mapping always stays, because the contract must not change when the domain does.

## Errors

The domain fails fast on a broken invariant and returns a typed result for an expected business
outcome (`design.md`, one error convention; `application.md` "Result type"). The driving adapter
translates both into its delivery format. The domain and the use cases never know a status code.

## Lighter boundaries

Separate compiled packages per ring let the compiler enforce the direction, at a cost in build
structure. Two lighter forms hold up:

- **One package, rings as folders**, with the direction enforced by architecture tests — usual for a
  small Clean module.
- **Separate packages only where a ring is shared or deployed differently**, or where the tests have
  already been ignored.

Record which one the module uses in the ADR; either is Clean.

## Testing

- **Domain**: unit tests on entities and value objects — no doubles, because nothing there does I/O.
- **Use cases**: tests through the handler with the ports faked, for the decisions and the
  orchestration.
- **Adapters**: integration tests against the real dependency in a container
  (`references/quality/testing.md`) — the mapping, the queries, the constraints are exactly what a
  fake hides.
- **End to end**: a few through the driving adapter, for the wiring.
- **Architecture tests** for this style, failing the build
  (`design.md` "Enforce the structure with architecture tests"):
  - the domain references nothing outside the language and approved pure libraries;
  - the application references the domain only;
  - no web, ORM or vendor SDK type in the domain or the application — except the ORM in the
    application, where the ADR allows it ("Persistence");
  - driving adapters do not reference driven adapters — only the composition root does;
  - no cycles between features in the application ring.

## Signs of drift

Treat each as a review finding:

- an entity with public setters and its rules in handlers — the anemic model;
- persistence or serialization attributes on a domain type;
- the application ring referencing an adapter, or a shared package that pulls a framework inward;
- an abstraction for something that is neither a boundary nor faked in a test — a string helper, a
  mapper, an id generator with one implementation;
- a generic repository, or a repository returning a composable query;
- a service whose methods only forward to a repository;
- a handler calling another handler;
- a model and a mapper at every boundary for a simple operation;
- aggregates loaded to answer a read;
- a top-level structure of technical folders instead of features.

## Moving a module in or out

- **Into Clean**, when a module's rules outgrow slices: push the rules into entities first, then put
  ports in front of the dependencies the use cases call, then move the adapter code outward — one
  feature at a time, with architecture tests baselined on what has not moved yet.
- **Out of Clean**, when a module turns out to be plain data: a superseding ADR, then collapse the
  ports that no longer serve a boundary.
