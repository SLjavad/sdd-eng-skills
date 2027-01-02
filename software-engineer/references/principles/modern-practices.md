# Current, idiomatic, efficient code

Your knowledge of every stack is a snapshot, and code written from memory is written for the version
you remember. This file is how you close that gap for whatever stack the project uses; how to choose
the stack is in `solution-design.md`, "Choose the stack".

## Contents
- Know the versions before writing code
- The stay-current routine
- The stack playbook
- Efficiency principles
- Superseded patterns
- Readability still wins

## Know the versions before writing code

Read the project's toolchain files, not your assumptions: the SDK or runtime pin, the target
framework, the language version, the lock file, the central package file, the container base image.
Then read the stack summary where the project keeps one — each choice's version and support end — and
the stack playbook, `docs/engineering/stack-<name>.md`. Flag anything past or near its end of support.

## The stay-current routine

1. **Before using an API or pattern** you have not verified for this version, check the vendor's
   documentation for that version — the vendor's documentation MCP server first where one is
   configured, the official documentation site otherwise. Confirm the minimum version on the API page.
2. **Before recommending or adding a library or tool**, check its registry page: latest version and
   date, maintenance activity, deprecation, licence of that exact version, supported runtimes, and known
   vulnerabilities, against the project's rules. Adding a dependency is a proposal the user approves.
3. **Before an upgrade**, read the breaking-changes pages for every component that moves.
4. **Keep analyzers and linters at a pinned level** and raise it deliberately; treat their warnings
   about outdated or slow patterns as findings.
5. **When sources disagree**: the documentation outranks your memory on facts; the issue tracker
   outranks the documentation on gaps and bugs. When the documentation and the codebase disagree about
   what the code does, stop and ask — the code may be wrong, the docs may describe another version, or
   the deviation may be deliberate.
6. **Queries stay generic** — see `security.md`, "Keeping confidential data off external tools".
7. **Record what you learned** in the playbook, with the source and the date.

## The stack playbook

One file per stack in the project — for example `docs/engineering/stack-dotnet.md`,
`docs/engineering/stack-react.md` — written when the stack ADR is accepted and refreshed when versions
move. It is the project's current, sourced answer to "how do we write this stack here". Research it
across sources — vendor documentation, release notes and what's-new pages, the platform's performance
write-ups, registries, issue trackers — synthesize, and keep only the sections this project has
something to say in: a small project's playbook is often a page, and none passes 300 lines.

**A stack decision** — a language, a framework, or a library a reference file leaves to the stack,
such as the broker or the resilience library — is recorded where the project records the stack: an
ADR for one that is expensive to reverse, and the stack summary where the project keeps one
(spec2code's `stack.md`), with its pinned version and when its support ends. The playbook does not
choose and does not repeat the versions; it says how to use what was chosen, at the pinned version.

```markdown
# <Stack> playbook
Status: current · Last verified: YYYY-MM-DD · Pinned by: ADR-NNNN
Summary: How <project> writes <stack>: idioms, performance practice, what not to use.

## Use
| Rule | Since (version) | Use when | Not when | Source |
|---|---|---|---|---|

## Performance and allocation practice
| Rule | Since | Use when | Not when | Source |
|---|---|---|---|---|

## Concurrency and async
## Data access
## Module contracts
The code form of what a module offers other modules, decided once — for example one `I<Topic>` per
topic in `<Module>.Contracts`, or a package's public functions.
## Security-relevant defaults
## Test toolchain
Unit · integration (Testcontainers modules) · mutation · property-based ·
architecture tests · load and benchmarks — the maintained tool for each, with licence notes.

## Superseded — do not generate
| Old | Use instead | Since | Source |
|---|---|---|---|

## Analyzers and build gates

## Sources
| Source | What it contributed | Checked |
|---|---|---|

## Refresh when
A pinned version changes · a new major release ships · a review finds an outdated pattern ·
six months have passed since "Last verified".
```

Every rule names the version it needs and when **not** to apply it. A rule without its limits gets
applied everywhere, including where it hurts.

## Efficiency principles

Stack-neutral; the playbook holds the concrete APIs.

- **Measure first** — an optimization without a measurement is a guess with a maintenance cost
  (`references/quality/performance.md`).
- **In this order**: the algorithm and data structure; then allocations and memory layout; then
  avoiding work — caching, batching, laziness.
- **Specialised structures and allocation-aware APIs only on a measured hot path**; elsewhere the
  ordinary collection and API are right.
- **Expose read-only views** of collections, never the mutable original.
- **Asynchronous all the way**: never block on async work, propagate cancellation, bound concurrency
  and queues.
- **Data access**: no N+1, project only the columns needed, paginate by key, set-based updates for bulk
  changes, and read the query the ORM actually emits.
- **Compile-time over run-time** — source generation over reflection — where it is the stack's
  recommended default, where ahead-of-time compilation requires it, or on a measured hot path.
- **UI**: derive values during rendering, keep side effects for synchronizing with the outside world,
  hold bundles within budget.

## Superseded patterns

Code from memory drifts toward the idioms that were current when the memory formed. When you produce
a construct you have written many times, check it against the playbook's "Superseded" table and the
analyzer output — a new HTTP client per call, a deprecated library chosen by habit, an API that has a
better successor.

## Readability still wins

Modern idioms that are both clearer and faster are the default everywhere. Low-level performance
constructs — pooling, stack allocation, unsafe code, hand-tuned loops — belong only on a measured hot
path, encapsulated behind a readable interface, with the measurement recorded next to them.
