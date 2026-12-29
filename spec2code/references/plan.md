# Stage 4 — Parts: detail, build, show

**Goal:** the product grows one working part at a time. Each part is specified just before it is built,
ends with something the user can try, and leaves the specs truer than it found them.

**Hard rule: the plan makes no new decisions.** It orders work the part's requirements and design
already settled. If a step needs a decision, go back and settle it there.

A plan belongs to a change: write it to `docs/changes/CH-NNN-<slug>/plan/` — `README.md` as the plan's
index, with each step as a section of it, or as its own file in `steps/S-NN-<slug>.md` once the index
would pass 300 lines or more than one agent works on the project.

## Contents
- Cut the work into parts
- The loop of one part
- The brief
- The result
- Steps inside a part
- Step template
- Verification is per step and must be real
- The plan index
- Keep it alive

## Cut the work into parts

A **part** is the smallest piece of the product a user can try and judge: one capability working end to
end, or a thin first version of a large one. Never a layer — "all the tables" shows nothing.

- **The order is proposed with the foundation**, as the plan index's first content: first the part with
  the most risk or the most unknowns on the main journey, while it is cheap to discover the outline was
  wrong; then what the main journey depends on; then the supporting capabilities; then hardening.
- **Every capability of the release belongs to a part**, and so does bringing over existing data where
  the outline asks for it. One that belongs to none is work nobody planned.
- **Only the next part is detailed.** The later ones are one line each, and their order may change
  whenever the user wants. With several agents, one may detail the next part while another builds the
  current one — never further ahead than that.
- **A part needing more than about six steps is two parts.**

## The loop of one part

1. **Collect** what the register deferred until this part, and what earlier parts taught.
2. **Detail** what it must do: its requirements and the product side of its capabilities
   (`requirements.md`; `product-spec.md`, "What each part adds").
3. **Design** only what it adds (`tech-spec-structure.md` and `tech-spec-behaviour.md`, the sections it
   needs), and check it against the "Quality bars".
4. **Check for the expensive.** Run "The expensive questions" (`product-spec.md`) over the part once
   more. A new one, or a conflict with the outline or the foundation, is raised before anything else —
   on its own, with what it would change.
5. **Write the steps**, then **send the brief**, in the message that shows the result of the part before
   it, and wait for the answer.
6. **Build** step by step, verifying each.
7. **Review** the part (`review.md`) and fix what blocks.
8. **Mature the specs**: correct whatever the part proved wrong or incomplete in the outline, the
   foundation, the glossary and the playbook, as the skill's "Amending an approved spec" says.
9. **Show the result.** Run steps 1 to 5 for the next part first, so its brief goes in the same message.
   After the last part, the release check comes instead (`changes.md`).

## The brief

One message in the conversation, short enough to answer in a few minutes:

- **What this part will let the user do**, in their words, and what it leaves for later — with a quick
  sketch of any new screen, since a layout is far cheaper to correct before it is built.
- **The rules as understood**, with one worked example where numbers or money are involved.
- **The questions** — at most four, each with options and a recommendation.
- **What was assumed**, so a wrong assumption can be corrected.
- **Anything decided in the design that is theirs to decide**: a new dependency, a change to a contract,
  stored data or security, an ADR.
- **At most a few proposals** that belong to this part.
- **Links** to the requirements, the design and the steps, for whoever wants the detail.

The answer approves the part's requirements and design as corrected. A part with no questions still
gets a brief and a yes; it is just shorter.

## The result

- **What works now, and how to try it**: the command, the page, the account to use.
- **What was verified and what it showed**, and what could not be verified.
- **What differs from the brief**, and why.
- **What the user must decide**, if anything.

The user accepts it or says what is wrong. A correction inside the part's scope is fixed before the next
part; a new wish becomes a later part or a proposal.

## Steps inside a part

- **The first step of the project is the skeleton** (`tech-spec-structure.md`, "The skeleton"). Every
  later step builds on it.
- **Each step is independently verifiable** and leaves the project working. If a step's result can only
  be checked after two more steps, the boundaries are wrong.
- **One session per step.** With more than one agent, it is also exactly one handoff.
- **No step contains "and also".** A step that implements a feature and refactors something else is two
  steps.
- **Every step cites the requirement ids it implements**, and the matrix's Plan step column is filled in
  as the steps are written.
- **Dependencies are stated**: which steps must be complete first, and which can run in parallel —
  disjoint files, no dependency.

## Step template

Its status and its place in the order live only in the plan index, so the step itself holds neither,
and it does not change during development except by a logged amendment. One agent building its own steps
may leave out any field that would only repeat the design it has just written — never *Verification*,
*Tests* or *Files in scope*.

```markdown
# S-NN — <imperative title>
Implements: <FR/NFR ids> · Spec: <tech spec files this builds>
Summary: <one line: what this step delivers>

**Files in scope.** The paths to create or modify — nothing outside them without a question.

**Read first.** The exact spec files this step needs — at most six.

**Details.** What specifically to build, referencing spec files rather than restating them. Anything the
implementer would otherwise have to infer; traps and ordering constraints included.

**Latitude.** What the implementer decides itself — internal structure, naming, local algorithm
choices that satisfy the contracts. Everything else is decided by the spec, or asked.

**Tests.** Per lens that applies — business, technical, performance, security — and per other risk the
step carries (concurrency, idempotency, resilience, …), what the tests must try to break. Integration
tests with Testcontainers wherever the step crosses an external dependency.

**Verification.** The exact command or procedure, and the expected result. Not "it builds" — the tests
that pass by name, the request and its expected response, the row that appears, the log line.

**Result.** Filled in once when done: what was run, what it showed — or, where another agent builds the
step, a link to its report.
```

## Verification is per step and must be real

A step whose verification is "the project compiles" is unverified. Choose the method from
software-engineer's `testing.md` ("Choosing the verification method"), strongest first; a manual
procedure is written precisely enough that someone else would perform it identically.

State the **expected** result, not just the action. "Run the tests" is an instruction; "all tests pass,
including the three new ones named X, Y, Z" is a verification. Include at least one negative case
wherever the step implements a rule — the invalid input, the absent value, the failure branch.

A requirement verified by something other than an automated test — an evaluation, a probe, an exercise,
a dedicated plan — has a step that runs it, with the passing result stated.

## The plan index

`plan/README.md`:

```markdown
# CH-NNN — Plan
Status: in progress | done
Summary: <what this change delivers>

## Parts
| Part | The user can then… | Capabilities | Status |
|---|---|---|---|

## Steps
| Step | Part | Title | Depends on | Status |
|---|---|---|---|---|

## Deferred
Work deliberately out of this change, and why.

## Amendment log
| Date | Change | Reason |
|---|---|---|
```

A part is `later`, `next`, `briefed`, `building`, `shown` or `accepted YYYY-MM-DD`. A step is `planned`,
`in progress`, `blocked`, `done YYYY-MM-DD` or `superseded by S-NN` — or, with more than one agent, a
value from the protocol's "Step status" (`roles.md`). Step ids run on through the whole change and never
restart per part.

## Keep it alive

- **Status lives in one place: these two tables.** Whoever resumes after a break sees where things stand
  from them alone, without the code or the chat.
- **Record a result once**, in the step or its report. The matrix and the tables never copy it.
- **When a step turns out wrong, amend the plan and log it.** Never silently do something different; the
  next reader will trust the document.
- **If building reveals the design is wrong**, stop, say what is wrong and propose the amendment — the
  skill's "Amending an approved spec" — then continue.
