# Code patterns

Read when a design reaches for one of these patterns, or a review finds one. You know what each
pattern is; this file holds only when it earns its place, how it goes wrong, and the simpler option.
`references/principles/design.md` "Balance" governs every entry: a pattern names a present need — a
second real case, a boundary, a fake a test cannot do without — never "flexibility".

## Contents
- Composition, interfaces and inheritance
- Adapter
- Decorator
- Pipeline
- Strategy
- State
- Factory
- Builder
- Composite
- Mediator
- Observer and in-process events
- Patterns left out

## Composition, interfaces and inheritance

Favour composition over class inheritance: a child should inherit a contract, never code it then
depends on.

- **Never select the variant with a switch inside the consumer.** The variant is a type, chosen once at
  the composition root or in a lookup keyed by the deciding value. A second axis of variation is a
  wrapper written once, not one class per combination.
- **Class inheritance is right** for a true, stable is-a, and where a framework hands you an extension
  point to override. An abstract base class with shared code or fields is class inheritance whatever
  it is named — keep it small, stateless and stable, or compose instead.
- **Languages without interfaces** follow the same rule with their own mechanism — protocols, implicit
  interfaces, function values. The test is that the child inherits no code.

## Adapter

- **Earns its place** at every boundary to an outside system, where its model, errors or units differ
  from yours, or where tests must replace it — the adapter of ports and adapters
  (`references/architecture/clean.md`); against a whole other bounded context it grows into an
  anti-corruption layer (`references/architecture/ddd-strategic.md`). The target is yours, named for
  the need, and a provider error becomes your error type, never leaks as is.
- **Misuse**: mirroring the provider one-to-one — the provider renamed, not adapted; wrapping a stable
  in-house library that nothing fakes and nothing will replace.
- **Simpler**: call the library directly where it is stable, yours, and never faked in a test.

## Decorator

- **Earns its place** when the added behaviour — caching, retry, metrics, auditing, authorization — is
  a separate concern with its own reason to change, or must apply to several implementations. The
  stack is composed in one place, and its order is deliberate: say why caching sits outside retry, or
  inside.
- **Misuse**: a decorator that changes what the result means; stacks so deep a reader cannot tell what
  runs; a decorator that patches a bug in the inner object instead of fixing it.
- **Simpler**: one line inside the method, where there is one implementation and the concern is
  trivial.

## Pipeline

Chain of responsibility, as most code meets it: middleware, request pipelines, handler behaviours.

- **Earns its place** once several handlers repeat the same steps — validation, authorization,
  logging, the transaction. Use the framework's own middleware before building one, and declare the
  order in one place.
- **Misuse**: a business rule in a step, hidden from anyone reading the handler; steps that depend on
  each other through a shared mutable context; a step whose effect a handler silently relies on.
- **Simpler**: the steps inline in the handler, for one or two handlers.

## Strategy

- **Earns its place** once the variants are several and the branch keeps growing, or as soon as two
  variants change for different reasons or belong to different owners (`design.md` open/closed).
  Where the language has function values, a strategy can be a function.
- **Misuse**: a strategy with one implementation; strategies that know about each other; the same
  selection switch repeated across the code.
- **Simpler**: a branch, for two variants that change together.

## State

- **Earns its place** in two steps. First, always: make the lifecycle explicit — the states, the
  allowed transitions, one guard in the entity that refuses an invalid transition loudly. Then, only
  when each state's behaviour grows substantial or the same state switch repeats across many methods:
  one object per state.
- **Misuse**: a class per state for three states and two transitions; a status changed through a
  public setter, bypassing every transition rule (`design.md` "Rich domain model").
- **Simpler**: an enumeration, a transition table and one guard method.

## Factory

- **Earns its place** when creation chooses between implementations, needs dependencies the caller
  should not know, or can fail as a business outcome: a static factory on the entity —
  `Order.create(…)` returning the order or the reason it cannot exist.
- **Misuse**: a factory that only calls the constructor; an abstract factory with one family of
  products; a factory that pulls objects out of the dependency-injection container — a service
  locator under another name.
- **Simpler**: the constructor.

## Builder

- **Earns its place** above all in tests: a test-data builder with valid defaults, so each test names
  only the values it is about. Also for complex immutable configuration.
- **Misuse**: a builder that creates a domain entity without going through its constructor or factory,
  so invariants are skipped; a builder for an object with three required arguments.
- **Simpler**: named or optional arguments; copy-with-changes on an immutable record.

## Composite

- **Earns its place** only when the structure is genuinely recursive and callers genuinely want one
  interface for a leaf and a group.
- **Misuse**: operations that make sense for only one of the two, implemented on the other by
  throwing "not supported".
- **Simpler**: a list.

## Mediator

Two different things carry the name.

- **Coordinating peers**: earns its place where the coupling among collaborators is many-to-many; its
  failure mode is a god object that knows everything.
- **An in-process request dispatcher**: decouples entry points from handlers and hosts a pipeline, at
  the cost of indirection — a reader cannot step from the call site to the handler.
  - Misuse: a handler sending another command through the dispatcher — a handler calling a handler,
    with the coupling hidden; in-process notifications used where a reaction needs isolation and
    retry (see Observer).
  - Simpler: inject the handler where it is called, and wrap it with decorators for the pipeline.
- The dispatcher library, if any, is a stack decision, not this file's.

## Observer and in-process events

- **Earns its place** when the reactions belong to other features or modules and vary independently
  of the change itself. Decide, and state, when the event is dispatched:
  - inside the transaction — all or nothing, but a failing reaction fails the change;
  - after the commit — the change stands, and a reaction can be lost unless the event goes through an
    outbox (`references/architecture/event-driven.md`).
- **Misuse**: in-process handlers with outside side effects — email, HTTP — run in the same call: when
  one fails and the call is retried, the ones that succeeded run again. Those reactions go out of
  process. Also: chains of events nobody can follow; an event where a direct call is the honest
  dependency — one known reaction, in the same module.
- **Simpler**: a direct method call.

## Patterns left out

- **Singleton** — a dependency-injection lifetime; a hand-written one is global mutable state.
- **Service locator** — an anti-pattern: dependencies are declared and injected, never fetched.
- **Template method** — composition instead: pass the varying step in as a strategy.
- **Proxy** — mostly a decorator; lazy loading belongs to the ORM.
- **Facade** — a module's public contract (`references/architecture/modular-monolith.md`).
- **Command objects** — the commands of a use case (`references/patterns/application.md`).
- **Abstract factory, bridge, prototype, flyweight, visitor, memento, interpreter** — rarely the
  answer in application code. When one seems to be, research it for the case at hand and record the
  choice in an ADR.
