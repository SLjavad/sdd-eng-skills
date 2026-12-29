# Changes — living specs, change folders and closing

**Goal:** the living specs always tell the truth about the system, while work in flight stays visible,
reviewable, and separate from that truth until the user accepts it.

## Contents
- Living specs versus changes
- When to open a change
- The change folder
- Writing deltas
- IDs across changes
- The release check
- Closing a change: merge and archive
- Concurrent changes

## Living specs versus changes

- **`docs/specs/` is what the system does now.** A reader can trust it without first checking which
  features are still being built — that trust is the whole point, and a new agent learns the system by
  reading one bundle, however long the project's history.
- **`docs/changes/CH-NNN-<slug>/` is what will change, why, and how it is being built.**
- **Only the initial build writes the living specs directly** (`setup.md`). Every other change, the
  first one in a project that already had code included, writes deltas against them.

## When to open a change

Open one for a major feature, a breaking change to a contract, schema or behaviour others rely on, or
anything that needs more than one plan step.
Anything smaller — a bug fix, a hotfix, an added field — amends the living spec directly, in the same
edit as the code: no folder, no ceremony.

**A change follows the same flow as the first build, smaller.** Its `proposal.md` is its outline: the
problem, what changes, and the expensive questions (`product-spec.md`) run over it, in business terms
and approved first. Then a check of the foundation — usually "nothing changes", otherwise an ADR for the
user to decide. There is no skeleton; the running system is one. Then its parts, one at a time
(`plan.md`).

## The change folder

```
docs/changes/CH-007-peak-pricing/
  proposal.md        why, what changes, affected capabilities, scope in and out, links, status
  product.md         product deltas, if the change affects the product spec
  requirements.md    requirement deltas — split into requirements/<capability>.md past 300 lines
  tech.md            design deltas — split into tech/<topic>.md past 300 lines
  plan/              README.md (the plan index) and steps/ — see plan.md
  tasks/             reports and reviews, where agents hand work to each other — see roles.md
  reviews/           review files — see review.md
```

`proposal.md`:

```markdown
# CH-007 — Peak pricing
Status: proposed | approved | in progress | in review | merged | archived | rejected
Opened: YYYY-MM-DD
Summary: <one or two sentences>

## Why
The problem, and the proposal or request it comes from (P-, Q-, a user request).
## What changes
Capabilities and journeys affected (C-, J-); requirements added, modified or removed (by id).
## Out of scope
## The expensive questions
Each one that applies, with the user's answer.
## Impact
Data and migrations, contracts and clients, security posture, operations.
## Decisions
ADRs proposed or superseded by this change.
```

## Writing deltas

Deltas are written against the living spec, item by item, by id:

```markdown
## ADDED
### FR-031 — Peak-season cancellation window
<the complete requirement block>

## MODIFIED
### FR-014 — Free cancellation window
Was: free until 24 h before dispatch.
<the complete requirement block, restated in full>

## REMOVED
### FR-009 — Manual price override
Reason: replaced by FR-031.

## RENAMED
FR-011: "Basket hold" → "Reserved basket"
```

- **MODIFIED restates the whole item**, so merging means replacing, not patching.
- **The same four sections work for every kind of item** — capabilities and journeys, glossary terms,
  flows, rules, aggregates, tables, contracts.
- **Each delta file keeps its own small traceability table** for the items it adds or modifies; the
  tech-spec deltas and the plan fill it in, and it is merged into the living matrix at close.
- **Nothing a change adds or modifies is written to `docs/specs/` while it is open** — only the merge at
  close writes there. A small fix made meanwhile amends the living specs directly, and the change
  reconciles against it at close ("Concurrent changes").

## IDs across changes

New items continue the global sequence. Before allocating an id, search `docs/specs/` and every change
folder, open or archived, for the highest one in use. Only the agent that owns a kind of document
allocates its ids, so parallel work cannot collide. An id is never reused, not even from a
rejected change.

## The release check

Once the last part of the first release, or of a change, is accepted, look at what no single part could
show:

- **Coverage**: every capability in scope is in an accepted part, and every `Must` in the matrix is
  designed, built and verified.
- **The whole**: the main journeys run end to end across parts, on the assembled system.
- **Quality**: every key requirement was measured at the stated volume, not assumed; every NFR category
  has its requirements or a reason it does not apply; the threat model covers the system as built.
- **Loose ends**: no entry in the register is `open` or `deferred` until something already built; every
  open finding has a decision.
- **The documents**: a stranger could learn the system from `docs/specs/` as it stands.

Fix what it finds as one more part, then present the result for the user to accept.

## Closing a change: merge and archive

The first build has nothing to merge: once the user accepts the release, move its folder to the archive
(step 5). A later change closes in this order:

1. Every part is accepted, the release check is done, and the user has accepted the change.
2. Apply each delta to the living specs: ADDED items go where their topic lives; MODIFIED items replace
   the original; REMOVED items with an id stay, with status `retired` and the reason, and those
   without one are deleted; RENAMED items are updated everywhere — search for the old name.
3. Merge the change's traceability rows into the living matrix — their plan-step cells
   (`CH-NNN/S-NN`) record which change implemented each — and update the glossary.
4. Re-check the merged files: nothing may still point at the change as pending.
5. Move the folder to `docs/changes/archive/YYYY-MM-DD-CH-NNN-<slug>/`. Documents outside the folder
   cite a change by its id (`CH-007`, `CH-007/S-02`), never by folder path, so their references survive
   the move.

A change that is closed without the merge leaves the living specs lying about the system — the worst
outcome of this method, because everyone who reads them next is misled.

A rejected change is archived the same way, unmerged, with `rejected` and the reason in its
`proposal.md` — so its ids stay findable and are never reused.

## Concurrent changes

Two open changes may touch the same item. The second to close reconciles against the merged result,
like a code merge conflict. A MODIFIED delta whose "Was" no longer matches the living spec is a conflict
to resolve with the user — never an overwrite.
