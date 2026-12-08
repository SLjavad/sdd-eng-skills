# Strategic Domain-Driven Design

Read when a design draws or changes the boundary of a module or service, when the system integrates
with another context or an outside system, or when one word in the domain turns out to mean two
things. Tactical design — entities, value objects, aggregates, domain events — is in
`references/principles/design.md`. You know strategic DDD; this file holds how the project applies it.
A boundary is a design decision, recorded in an ADR, and it moves as the understanding of the domain
grows.

## Contents
- Subdomains
- Bounded contexts
- Ubiquitous language
- Finding the boundaries
- Recording the contexts
- The context map
- Anti-corruption layer
- Contexts, teams and deployment
- Signs of drift
- Changing a boundary

## Subdomains

Each subdomain is classified core, supporting or generic.

- **The classification says where design effort pays.** What follows from it — the architecture
  style, the depth of the model, building or buying — is decided per context in the architecture
  ADR. Common choices, none of them required:
  - a core context with a rich model behind Clean Architecture (`references/architecture/clean.md`)
    and the most thorough tests;
  - a supporting context as vertical slices (`references/architecture/vertical-slice.md`);
  - a generic one bought or adopted as a service, behind an anti-corruption layer.
- **Watch for a hidden core**: labelled core, but really simple data entry — it gets the lighter
  style.
- **A classification is not permanent**; revisit it when the business strategy changes.

## Bounded contexts

- **Inside a context, every term has one meaning and every rule one home.** Outside it, the same word
  may mean something else; that is expected, not a defect to unify.
- **The same real thing gets a model per context**, holding only what that context needs. The models
  share an identifier, never a class.
- **Signals that a boundary belongs here**:
  - the language changes — experts in two areas use one word differently, or two words for one thing;
  - the same thing follows different rules in different places;
  - parts change at different rates, for different reasons, or for different owners;
  - a model keeps gaining fields and flags that only one group of users cares about.
- **Not one context per entity.** A context that only stores one entity for everyone else is a
  database table with a network in front of it.
- **Start wide; split on evidence.** Moving a boundary inside one deployable is cheap, so split when
  the signals appear, not before.
- **The test of a boundary**: few strong relationships between contexts, and typical operations rarely
  need to combine several contexts' models.

## Ubiquitous language

- **One language per context, used everywhere**: in conversation with the people who know the domain,
  in the specs, and in the code and tests — type names, method names, test names, events.
- **The glossary holds it.** The project keeps one glossary; a term that means different things in
  different contexts gets one entry per context — `Customer (Billing)`, `Customer (Support)`.
- **A word with two meanings inside one context** is either two contexts or a missing word. Resolve
  it: an ambiguity a conversation smooths over, the code cannot.
- **When the language changes, the code changes with it.** A rename the experts made and the code did
  not follow is drift.

## Finding the boundaries

- **Model with the people who know the domain**, not from the database schema or the organisation
  chart. The method is free; the output is what counts: the contexts, the map, and a record per
  context.
- **Start from behaviour, not data.** Boundaries tend to fall where the language changes, where work is
  handed from one group of people to another, and where a process waits.
- **Mark the outside systems early** — payment providers, legacy systems, partners.
- **Unknowns stay visible.** A question nobody can answer goes into the context's record as an open
  question, not into an assumption buried in the code.

## Recording the contexts

The contexts and the context map live in the technical specification; the architecture ADR records
the decision and points there. One short record per context:

| Field | Holds |
|---|---|
| Name | agreed in the domain's language |
| Purpose | why it exists, in business terms, with no technology |
| Classification | core, supporting or generic, and the reason |
| Owner | the one team that owns it |
| Messages in | the commands, queries and events it receives, and from whom |
| Messages out | the commands, queries and events it sends, and to whom |
| Language | its key terms, each an entry in the glossary |
| Business decisions | the rules and policies it owns |
| Assumptions and open questions | what the boundary rests on, and what nobody could answer yet |

## The context map

Map what exists, not what is wished for; keep it small, and draw the relationships that answer a real
question. The downstream side decides how to protect its model; the upstream side decides how much to
accommodate.

| Relationship | Use when | Avoid when |
|---|---|---|
| **Partnership** | a feature needs both and their owners plan together | across separately deployed services — a lasting partnership there says they belong together |
| **Customer–supplier** | downstream depends on upstream changes, and upstream will schedule them | upstream answers to nobody downstream — then conformist or an anti-corruption layer |
| **Open host service** with a **published language** | several consumers need the same capability | one consumer with special needs — give it its own translator and keep the shared protocol simple |
| **Anti-corruption layer** | the upstream model is poor, foreign, legacy, or changes for its own reasons | the upstream model already fits — translation then costs and protects nothing |
| **Conformist** | the model fits, cannot be influenced, and translating costs more than it protects | the upstream model would distort a core context |
| **Shared kernel** | a few value types that truly mean the same in both, inside one deployable, changed only by agreement | it grows — it couples every context that shares it (`modular-monolith.md` "Shared code") |
| **Separate ways** | integrating costs more than it is worth, and duplication is cheaper | the duplicated part holds a business rule that must agree in both |
| **Big ball of mud** | never chosen — it labels what exists | — |

- **Contain a big ball of mud**: everything that talks to it goes through an anti-corruption layer.
- **A team that owns several contexts still draws the map.**

## Anti-corruption layer

The adapter of `references/patterns/code.md` grown to the size of a context.

- **It belongs to the downstream context** and speaks that context's language on the inside.
- **It translates everything that crosses**: names, structures, identifiers, units, states and
  errors. An upstream error becomes the downstream context's own error and never leaks as is.
- **It is the only place that knows the upstream model**, so an upstream change or replacement
  changes one place.
- **It may do more than map**: combine several upstream calls into one concept, cache slow reference
  data (`references/patterns/caching.md`), and apply the resilience decisions
  (`references/patterns/resilience.md`).
- **It holds no business rule** of the downstream context.
- **Replacing a legacy system piece by piece**: put the layer in front, move one capability at a time
  behind it, and retire the old system when nothing calls it any more.

## Contexts, teams and deployment

- **A context is the unit of a module or a service** (`references/architecture/modular-monolith.md`,
  `references/architecture/microservices.md`); how it is deployed is a separate decision. A service
  spans at most one context; one context is split across services only for a stated need, and it
  keeps one model.
- **Each context has exactly one owning team; a team may own several.** A context that needs several
  teams to change it has the wrong boundary, or the wrong teams.
- **Draw the boundaries from the domain, then shape ownership to match** — left alone, a system
  mirrors the organisation chart.
- **Each context chooses its internal style**, recorded in the architecture ADR.

## Signs of drift

Treat each as a review finding:

- one model that every part of the system changes — a `Customer` or `Order` with fields for everyone;
- flags or type switches inside an entity for which part of the business is using it;
- one word with two meanings in one context's code, or code names the experts do not use;
- an outside system integrated without a translation layer, its names and errors spreading through
  the code;
- translation code scattered across handlers instead of one anti-corruption layer;
- a shared kernel that keeps growing;
- a context per table, or contexts that change together for most features;
- a glossary term used in more than one context with a single entry;
- a context map nobody updates, or one that shows the wished-for design instead of the real one.

## Changing a boundary

- **Merge** contexts that change together for most features, call each other for most operations, or
  share most of their language. **Split** a context whose model serves groups with different language
  and rules.
- **Each change is a superseding ADR**, with the context records and the map updated in the technical
  specification.
- **Inside one deployable, move the code first, then the data.** Across services, follow
  `microservices.md` "Merging services back" or `modular-monolith.md` "Splitting a module out".
