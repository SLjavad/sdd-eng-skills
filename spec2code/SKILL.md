---
name: spec2code
description: Runs a project spec-first without front-loading it - agree the business problem and then the technical foundation in outline, build a running skeleton, then detail, design, build and review one part at a time, so the specs grow with the code. Keeps technology out until the problem and key requirements are approved, settles the expensive-to-change questions before any code, and writes small, linked, agent-readable files - product outline, numbered testable FR/NFR, ADRs, a stack playbook, a living plan and a traceability matrix. A script or small tool takes one page and one approval. Works with any number of agents in the roles the user chooses, communicating through files, with AGENTS.md as the entry point and the user approving every decision beyond the approved spec. Use when starting a new project, a major feature or a small tool, writing product or technical specs, requirements or ADRs, planning an implementation, splitting work between agents or tools, or reviewing an implementation against its spec.
---

# Spec-driven development

**Agree on the whole in outline, then detail and build one part at a time.** The outline makes sure the
right thing is being built on a foundation that will hold; the parts turn it into working software
early, and the specs mature beside the code instead of in front of it.

What is written is a **cook book**: complete enough, for the part being built, that a different agent —
on a different model, in a different tool, with none of the conversation — can implement it correctly,
and split finely enough that it loads only the pages its task needs. Exact where an implementer would
otherwise guess wrong, silent where the code can decide. This skill builds on `software-engineer`,
which applies throughout; load both. That skill is how to think and solve; this one is how to agree on
it, record it and deliver it. Use the project's own refactoring or cleanup skill when one exists.

## The flow

```
1. Business outline      problem, users, scope, capabilities, the expensive questions  → docs/specs/01-product/, 02-requirements/
   ─────────────── the user approves ───────────────
2. Technical foundation  architecture, stack, main data model, security model          → docs/specs/03-tech/, docs/adr/, docs/engineering/
   ─────────────── the user approves ───────────────
3. Skeleton              a thin running version of the whole structure                 → code
4. Parts, one at a time  detail → design → brief → build → review → show               → specs, code, docs/changes/CH-NNN-<slug>/
   ─────────────── one message to the user per part ───────────────
5. Close                 release check; merge a later change; archive                  → docs/specs/, docs/changes/archive/
```

**Small work skips all of this.** A script, a utility or a one-job tool takes the **small track**
(`references/small-track.md`): the user says what they want, reads a short summary, approves it, and it
is built.

Four rules carry the method:

- **The problem before the technology — always.** Until the user has approved the business outline,
  do not ask about, propose or decide anything technical: not the architecture, the stack, the hosting,
  the project's technical size, nor its technical rules. The solution answers the problem, so it cannot
  come first. Inside each part the order is the same: what it must do, then how. Technology the user
  brings up early is noted for the foundation and left there (`references/discovery.md`).
- **The expensive decisions before any code.** What would force a rebuild if found late — who may see
  what, money, legal duties, history, outside systems, volume — is decided by the user in the outline,
  never assumed and never left open (`references/product-spec.md`, "The expensive questions").
- **Everything else as late as it is useful.** Details, gaps and ideas that touch only one part wait
  for that part. They are cheap to settle then, and better informed.
- **Reach running software soon.** The outline and the foundation are done when the next part can start
  safely, not when nothing is left to ask. More documents before the first running code is a cost the
  user pays; justify it or stop.

**The specs are living.** `docs/specs/` always describes the system as it is — or, before the first
release, as it is being built. A later major feature is a *change* with its own folder: a short outline,
a check of the foundation, then parts, merged into the living specs when the user accepts it
(`references/changes.md`).

**Scale the ceremony to the change.** A small change to an existing project needs no change folder and
no plan: run software-engineer's product pass, add or amend the affected requirements and design items
in the living specs — ids, statements, the traceability row, its Plan step cell naming the change as
`YYYY-MM-DD-<slug>` — in the same edit as the code, and report it as one step; that report is its
record. Heavy process on small work is how spec-driven development gets abandoned.

## Agents and roles

**The user decides how many agents work on the project and what role each one has** — one agent doing
everything, or any number in any roles: lead, coder, reviewer, tester, whatever fits. Never assume a
number, and never push one. With nothing said, carry on as the one agent there is, and ask once, at the
foundation, when the amount of work is known. As soon as there is more than one agent,
`references/roles.md` sets up how they work together through files. **The user starts every agent**:
never launch one yourself, as a subagent or otherwise, without their yes.

## Every document is small, focused and linked

A single long specification is expensive for an agent to load and mostly irrelevant to any one task.
Write **small topic files**, each opening with its header, cited by stable id, and reachable from
`AGENTS.md` in two hops. Start with the few files a stage names and split one when it outgrows its
budget; never create a file for content that does not exist yet. The rules and the `AGENTS.md` and
`CLAUDE.md` templates are in `../software-engineer/references/project/project-knowledge.md`.

- **Every plan step names the exact files it needs**, so nobody reads the whole bundle.
- **Each fact is written once; everything else links to it.** A result, a status, a rule or a decision
  copied into a second file drifts, and costs an edit every time it changes. A decision lives in one
  file — its ADR, or the one spec file it shapes — with the user's approval and its date recorded
  there once. Git log is the history: no file keeps a change narrative.

## Load the stage you are in

Read the files for the current stage, not all of them; where a row names sections, read only those.

| Stage | Read |
|---|---|
| Small track | `references/small-track.md` only |
| 1 — Business outline | `references/discovery.md`, `../software-engineer/references/principles/solution-design.md` ("Understand the problem" only), `references/product-spec.md`, `references/requirements.md` ("At the outline, and with each part"), and `references/setup.md` for the project's files |
| 2 — Technical foundation | `references/tech-spec-structure.md`; `../software-engineer/references/principles/solution-design.md`; `references/tech-spec-behaviour.md` ("Cross-cutting concerns", "Performance, and how every NFR is met", "Security"); `references/plan.md` ("Cut the work into parts"); `../software-engineer/references/project/decision-records.md` for ADRs; `../software-engineer/references/principles/modern-practices.md` for the stack playbook; `../software-engineer/references/quality/security.md`; the style files under `../software-engineer/references/architecture/` it names |
| 3 — Skeleton | `references/tech-spec-structure.md` ("The skeleton"), `references/plan.md` ("Step template"), plus `software-engineer` |
| 4 — A part: detail and design | `references/plan.md`, `references/requirements.md`, `references/product-spec.md` ("The expensive questions", "What each part adds"), `../software-engineer/references/principles/solution-design.md` ("Solve every piece", "Merge the pieces into one solution"), then the sections of `references/tech-spec-structure.md` and `references/tech-spec-behaviour.md` the part needs |
| 4 — A part: build | the plan step and the files it lists, plus `software-engineer` |
| 4 — A part: review | `references/review.md`, `../software-engineer/references/quality/review.md`, `../software-engineer/references/quality/security.md`, `../software-engineer/references/quality/testing.md` |
| 5 — Close, and any later change | `references/changes.md` |
| More than one agent | `references/roles.md` |

**Coming back to a project** in a new session, read `AGENTS.md`, then the plan index of the change in
flight under `docs/changes/`: its tables say which part and step come next. With no plan yet, the
`Status:` line of each document says whether the outline or the foundation still waits for approval.

## The handoff contract

Every document satisfies all of these, for what it covers so far. An outline is allowed to be short; it
is not allowed to be vague about what it does say.

- **Self-contained for its topic.** No "as we discussed", "the approach above", "the usual pattern", or
  reference to anything outside the repository. Other files are cited by id and path from the
  repository root.
- **No pronouns pointing at the conversation.** The reader was not there.
- **Every decision carries its reason** — in the document for a small one, in an ADR for a significant
  one. A decision without a rationale gets silently reversed by the next reader who prefers something
  else.
- **No `TBD`, no `etc.`, no "to be determined during implementation".** Either decide it, or record it
  in the register with the part it waits for and cite its `Q-` id where the doubt sits. An implementer
  must never have to invent a requirement.
- **Concrete over descriptive, where it matters.** Not "store the amount" but the field, its type, its
  precision, its nullability, and its unit. Not "handle errors" but which error, what the caller sees,
  what is logged, what is stored. Specify what an implementer could not guess or would get wrong —
  rules, money, security, user-facing text, the schema, contracts between modules, and concurrency
  and consistency (transaction boundaries, idempotency, lock order); what they decide well in code is
  the plan step's latitude, not a gap.
- **Terms are defined once, in the glossary, and used consistently.** Two words for one concept is how
  two implementations of it get built.
- **Everything downstream of the requirements cites their ids.** Aggregates, contracts, flows, plan
  steps and review findings name the `FR-`/`NFR-` they serve, and the traceability matrix is the one
  place coverage is recorded.

Before building a part, run this test: *if I handed only these files to a competent stranger, in
another tool, what would they have to ask me about this part* — that they could not decide well
themselves? Every answer is a gap. Fix it, or ask it.

## Working method

**Understand, then ask — as software-engineer's "Resolving ambiguity" describes**
(`references/discovery.md`): draft first and mark every inference, never invent a requirement to fill
silence, and ask now only what the current stage or part needs.

**Research, think, propose** — software-engineer's "Thinking beyond the ask". Ideas go to the
proposal register, and only the ones that matter to the current stage or part reach the user. **Hard
rule: a proposal is never built until the user accepts it.**

**No code before the foundation is approved, and none for a part before the user has answered its
brief.** One exception: to check a library's behaviour, or to put a real number on an NFR, build a
throwaway probe in a scratch directory, keep the number, and say that is what you did.

## Each document answers one question

The product files say what and why, and name no technology. The requirements say exactly what, testably,
in no solution language. The tech spec says how, and makes no product decision. The plan says in what
order, and decides nothing. A sentence that answers another file's question belongs in that file, and a
question found while writing a later one goes back to the user and into the earlier one first.

That is the method working: the outline and the foundation are expected to mature as the parts teach
you something.

## Where the user decides

Present every stop as a short summary in the conversation that the user can answer without opening a
file, with links to the files for whoever wants the detail. A stop is a discussion, not a form to sign:
software-engineer's "Two engineers at one table".

- **The business outline** — what is being built, for whom and why, with the expensive questions
  answered (`product-spec.md`, "Then stop").
- **The technical foundation** — the architecture, the stack, the main data model and the order of the
  parts (`tech-spec-structure.md`, "Step 3").
- **The skeleton** — shown running, with the first part's brief in the same message.
- **Each part, in one message** — the result of the part just finished and the brief of the next, which
  the user answers together (`plan.md`, "The brief" and "The result").
- **The release**, or a later change — accepted after the release check, then closed (`changes.md`).

**During a part**, work the plan step by step: verify each as it says, record the result, mark it done,
and do not improvise work that is not in it — if the plan is wrong, say so and amend it.

**A stage the user skips** is recorded in `AGENTS.md` or the change's proposal, and the checks that cite
its ids are dropped for that work — never filled with invented ids. A user who wants more detailed
before building, or less, gets it: that is their decision.

## Amending an approved spec

Specs mature. When a part reveals that the outline, the foundation or an earlier part is wrong, that is
a **finding against the spec**, not a licence to diverge.

1. Stop and say what the spec got wrong, propose the amendment, and say what it costs — what is already
   built on it.
2. With the user's yes, amend the document, keeping the superseded decision visible with the reason it
   changed — a superseding ADR where it was an ADR's decision. The rejected reason is what stops it
   being re-proposed.
3. Then continue.

The user may reopen any decision at any time, the expensive ones included; the same three steps apply.
Code that silently disagrees with an approved spec is the worst outcome of this method, because the
document is now actively misleading — worse than having no document.

## Anti-patterns

| Symptom | What it means |
|---|---|
| A technical question before the outline is approved | The solution is choosing the problem |
| Every capability detailed before the first one runs | Waterfall; outline the whole, detail the next part |
| A round of twenty questions, or a page of proposals | Sort them: now, a later part, or decide it yourself |
| An expensive question marked `assumed` | A rebuild waiting to happen; the user decides it in the outline |
| The full flow on a weekend tool | The weight gets the method abandoned; take the small track |
| Spec full of `TBD` | Decisions deferred to whoever is least equipped to make them |
| One 900-line spec file, or one chopped up afterwards | Every task pays for all of it; design files for how they are loaded |
| Ten scenarios on one requirement | The spec enumerating what the tests should; keep the examples to the edges |
| `AGENTS.md` importing specs, or restating the directory tree | Everything loads at startup, and the tree was derivable anyway |
| A step that says "see the tech spec", or "wherever needed" | The files were never worked out; name them |
| A step that copies spec text, or a result copied into a second table | Two sources of truth; the copy drifts |
| Tech spec naming no versions | "Latest" is not reproducible |
| An accepted ADR edited in place | The rejected reasoning is lost; supersede it instead |
| A proposal that is already implemented when presented | Scope taken, not asked |
| Living specs describing a later change not yet built | Readers can no longer trust them; that is what the change folder is for |
| A change closed without merging its deltas | The living specs now lie about the system |
| Two agents writing the same file | Ownership broken; neither version can be trusted |
| A review round that adds new requirements | Moving goalposts; the loop never ends |
| Flow with only a happy path | The failure behaviour will be invented under pressure |
| Findings reported only in chat | Lost at the end of the session |
| "The implementer can decide" about a rule, money, security or a contract | Specify it, or ask — escalate, do not guess |
| A spec file listing helpers, mappers and private types | Code detail in the spec; reviewed twice, and wrong once the code moves |
| Nearly every requirement a `Must` | No release was cut; propose one |
