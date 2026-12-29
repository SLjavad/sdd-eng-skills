# Discovery — understanding, questions and ideas

**Goal:** understand the problem before proposing anything, settle early what is expensive to change,
and keep every other question and idea visible without making the user work through all of them first.
Discovery opens the project and runs again, small, at the start of every part.

## Contents
- Understand the problem first
- Now, later, or yourself
- How to ask
- The gray-area register
- Techniques that surface what nobody said
- Research
- The proposal register
- Pre-mortem

## Understand the problem first

Start from what the user said and what the repository holds, and work out, in business terms only, what
`product-spec.md` asks for: the problem, the users, the outcome, the scope and the expensive questions.

**Then play it back in the conversation**: a few sentences in your own words, marking what you inferred.
A playback catches the misunderstanding no single question would, because it shows the whole picture you
are about to build on. Once corrected, it becomes the first lines of the product overview — there is no
separate file for it.

**Technology waits.** Ask nothing technical before the outline is approved. When the user brings up a
technical wish — a language, a cloud, a database — write it in the register as `deferred` until the
foundation, say in one line that it is noted, and return to the problem. Only what the business is
*obliged* to use is part of the problem (`product-spec.md`, the CONSTRAINT exception).

The technical side is swept at the foundation (`tech-spec-structure.md`), and at each part for what that
part needs.

## Now, later, or yourself

Sort every question and gap you find before it reaches the user:

| It… | Then |
|---|---|
| is one of the expensive questions, or changes the foundation | ask it **now**; it is never assumed |
| changes the part being detailed — its rules, money, security, what the user sees | ask it **in this part's brief** |
| touches only a later part | record it as `deferred` until that part, and do not raise it |
| has a sensible default and is cheap to change | **decide it yourself**, and list it as assumed |

When you cannot tell whether a question is expensive, ask what would have to be rebuilt if the answer
came in three months. Data already stored, contracts others use, or most of the code: now. One screen or
one rule: later.

Tell the user how many questions wait for later, not what they all are; the register shows them.

## How to ask

As software-engineer's "Resolving ambiguity" describes, with three additions: draft first — never
interrogate from a blank page; ask at most four questions per round, the ones with the most impact,
each with options and your recommendation; and record every answer immediately, in the documents it
changes.

**Aim to finish the outline in two or three rounds.** If more seem needed, the questions are probably
about parts, not about the whole — or the scope is too large, and the first release should be cut.

## The gray-area register

`docs/discovery/questions.md` holds every question that outlives the conversation it came up in.

```markdown
### Q-012 — <the question>
Status: open | answered | assumed | deferred until <foundation | part> | obsolete | superseded by Q-NNN · Raised: YYYY-MM-DD
Why it matters: <what it blocks or changes>
Options: A — <…> · B — <…> · Recommended: A, because <…>
Answer: <…> — by <the user | the approved spec, where>, YYYY-MM-DD
Applied to: <FR-/ADR-/file>
```

- **Every would-be `TBD` becomes an entry**, and the document cites it where the doubt sits — `[Q-012]`.
  What is about to be built cites no `open` entry.
- **A question asked and answered in the same round needs no entry**: the answer goes into the document
  it changes.
- **`assumed`** means you decided a routine point yourself. Technical defaults are yours to decide
  this way — lifetimes, limits, page sizes, timeouts, retry counts; ask the user only about product
  behaviour, money, legal and security posture, and anything hard to reverse. The assumptions a part
  rests on are listed in its brief, for the user to confirm or correct.
- **When a part starts, collect everything deferred until it.** Nothing deferred may outlive its part.
- **A changed answer is a new entry** that supersedes the old one; the history stays readable.
- **Who may answer**: the user; an agent only where the approved spec already answers it.
- When the file passes 300 lines, move the closed entries to `docs/discovery/questions-archive.md`.

## Techniques that surface what nobody said

- **Ask for the worked example.** "Show me one real order, with its numbers" exposes rounding, time
  zones and edge cases faster than any abstract question.
- **Example mapping**, when detailing a part: rules become requirements, concrete examples become
  acceptance criteria, and unanswered points become questions. Many questions means the part is not
  ready; many rules means it is too big and should split.
- **Assumption mapping**: rate each assumption by importance and by the evidence behind it. Validate
  the important, weakly evidenced ones first.
- **Pre-mortem** — below.

## Research

A design or solution choice is researched as software-engineer's "Thinking beyond the ask" says, with
queries kept generic (`security.md`). Record the sources, what each contributed and the date, in the
ADR.

## The proposal register

`docs/discovery/proposals.md` holds the ideas worth keeping that go beyond the approved scope — a
product improvement, an optimization, a refactor, a new dependency, a better process — from any agent,
at any time. Each entry, `### P-NNN — <title>`, uses the one proposal format in software-engineer's
`references/quality/review.md` ("Improvements are proposals").

- **`idea`** is noted but not yet worked up; it becomes `proposed` once its fields are filled in.
- **Hard rule: nothing in this register is built until the user accepts it.** An accepted proposal
  enters the work by the normal route — a requirement, an ADR, a part, a change.
- **Bring the user few, and in their place.** An idea reaches them with the part it would improve, or
  at the outline or foundation if it changes those — one to three at a time, the most valuable first.
  The rest stay in the register for the user to browse, or for when they ask.
- **Keep rejections, with their reasons.** They stop the same idea coming back every month.

## Pre-mortem

Before presenting the foundation, and before a part that moves money, changes stored data or crosses a
trust boundary: assume it shipped and failed badly six months later. List the likeliest causes —
product, technical, security, operational — and fix the draft. Bring the user only what is theirs to
decide.
