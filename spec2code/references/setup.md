# Project files

**Goal:** the project explains itself to any agent from its files alone. This is housekeeping: do it
while the business outline is written, and do not make a stage of it. The only thing to ask the user
is the project's own rules, each at the moment given below.

## What to create

The folders, the naming and size rules, and the templates of `AGENTS.md` and `CLAUDE.md` are in
software-engineer's `references/project/project-knowledge.md`. On top of it:

- **Create each folder and file when it gets its first content**, never as an empty placeholder.
- **An existing `AGENTS.md`** is updated, not replaced. Instruction files for other tools
  (`.cursorrules`, Copilot instructions and the like): fold their content into it, and leave each as a
  short shim pointing to it.
- **The project's own rules** — what agents may do in git, which licences are allowed, the runtime and
  tools — are the user's. Ask for the technical ones at the foundation (`tech-spec-structure.md`), and
  for any other just before the first action it would govern. Record each in `AGENTS.md` under "Rules
  for this project", with its reason. The skills set none of them.
- **The initial build is change CH-001.** Its product, requirements and tech spec are written directly
  into `docs/specs/` — nothing is built yet, so there is nothing to diverge from — while its plan, task
  files and reviews live in `docs/changes/CH-001-initial-build/`. It needs no `proposal.md`: the
  business outline is its proposal.

## Existing projects

A project with code but no specs does not get a reverse-engineered bundle of everything. Write
`AGENTS.md`, a short product overview and the glossary, and the living specs for the area the first
change touches; the specs grow change by change. Backfill ADRs only for decisions that matter now.

**The order still holds.** Read the code as much as you need to understand what the product does today,
but settle the problem and the requirements of the new work with the user before proposing how to build
it.

Its architecture is the one that exists: record its shape and style as the first ADR instead of
choosing again — under the style's usual name, layered for example, even where software-engineer has
no file for it; changing it is a proposal, like any other. The living specs for the area describe the
system as it is, so there is no initial build and no skeleton: the first change, CH-001, writes deltas
against them like any later one (`changes.md`).

A requirement the code already meets is marked `existing` in the matrix; one it fails gets a *Known
defect* (`requirements.md`).
