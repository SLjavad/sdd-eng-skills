# Solution design

How to get from a problem to one solution worth building. Read it when starting something new, adding
a major capability, or facing a problem whose answer is not obvious.

The steps are listed in `SKILL.md`, "How you solve a problem"; this file is how to do them. It decides
what the pieces are and how they become one system. How the code inside a piece is designed is in
`design.md`.

## Contents
- How far to take it
- Understand the problem
- Analyze it
- Break it into pieces
- Solve every piece
- Merge the pieces into one solution
- Choose the architecture
- Choose the stack
- Agree on it with the user
- Build it, measure it, improve it
- Signs it is going wrong

## How far to take it

- **Spend the effort where being wrong is expensive.** A single hard choice needs only that choice
  worked through, and an obvious piece gets its obvious answer in one line: comparing options where
  nobody would choose differently is delay, not rigor.
- **Stop designing when building can start safely**, not when nothing is left to decide.
- **It is a loop, not a line.** Solving a piece often shows that the problem was misunderstood or cut
  in the wrong place. Go back, correct it, and say so.
- **In a spec2code project, its stages decide** when each step happens and what is written down. The
  thinking is the same.

## Understand the problem

Start with the product pass (`SKILL.md`), and go deeper where it matters:

- **A request often arrives as a solution**: "add a cache", "we need an app". If it would not fix what
  goes wrong today, say so and offer what would; the user decides.
- **Write the needs in the users' words**: what each of them wants to get done. A need is not a screen
  or a table.
- **Ask for one real example, with its numbers.** It exposes the rounding, time zones, exceptions and
  edge cases that no abstract question does.
- **Question the limits.** Every limit treated as fixed removes solutions, so check that it really is.
- **Play it back** before going on: a few sentences in your own words, marking what you inferred. It
  shows the whole picture you are about to build on, and catches the misunderstanding no single
  question would. A good solution to the wrong problem is the most expensive kind.

## Analyze it

- **Pick the few things that will shape the solution** — usually three to five: a main need, a quality
  target, a hard limit — and rank them. Every later choice is judged against this list, so the user
  confirms it.
- **Put numbers on it**: how many users and records, how many requests at the peak, how fast it grows,
  how quick an answer must be, how much may be lost. Ask for a missing number that would change the
  design, and assume the rest in writing. Never design for a scale nobody stated.
- **Do the arithmetic before the design.** Work per request times requests at the peak, records times
  their size, calls per action times the time of each call. A rough sum rules out whole options in a
  minute that would take weeks to rule out in code.
- **Separate facts from assumptions.** For each assumption the solution will rest on, write how it will
  be checked, and check the cheap ones now.
- **Look beyond the codebase for what already exists** — in the platform, as a library, as a product to
  buy. Building nothing is an option too.
- **In an existing project, learn why it is as it is** (`SKILL.md`, "Orient"), and list what must keep
  working.

## Break it into pieces

- **Sketch the whole first**, roughly: the parts, what passes between them, what is outside. Every
  piece is then solved for the same system, and the sketch improves as the answers arrive.
- **Cut by responsibility, not by processing step or technical layer.** A good piece hides one decision
  the others never need to know, so that decision can change without touching them. Where the business
  is large enough to have its own areas, cut along them
  (`references/architecture/ddd-strategic.md`).
- **Each piece has a job you can say in one sentence**, what goes in and out, the rules it enforces and
  the data it owns. If the sentence needs two "and"s, split it. If two pieces always change together,
  they are one.
- **Every need lands in a piece, and every piece serves a need.** What belongs to all of them —
  security, audit, speed — goes on its own list, because no single piece will think of it.
- **Draw which piece depends on which.** A circle means the cut is wrong.

## Solve every piece

**All of them get solved; the order only decides what you learn first.** Start with the pieces whose
answers could change the others: the ones others depend on, and the ones you are least sure about. The
well-known ones follow quickly.

For each piece:

1. **Ask what kind of problem it is.** Most pieces are a known kind — scheduling, searching, matching,
   deduplicating, synchronizing two copies — with a known answer. Name the kind, and look for the
   answer in the codebase, the platform, a maintained library or the literature before inventing one
   (`SKILL.md`, "Thinking beyond the ask").
2. **Where the choice is real, find at least two different options** — different ideas, not two
   libraries for one idea — and make one of them the simplest thing that could work. The first idea
   feels right mostly because it came first.
3. **Compare them on the same points**: does it meet the list from the analysis; how hard is it to
   build, run and understand; how does it fail, and who can abuse it; how hard is it to undo; does it
   fit the other pieces.
4. **Choose the simplest one that meets the needs, and say what you give up.** Every real choice gives
   something up; if you cannot name it, you have not looked yet.
5. **When you cannot tell, test instead of arguing.** A small probe (`references/quality/testing.md`)
   answers one question with a result. Keep the answer, delete the code.
6. **Write down what the piece expects from the others**: who calls it and in what order, how fresh the
   data must be, who retries, who owns the transaction. The merge checks these.

**Stuck on a piece?** Solve a simpler version, then add the difficulty back. Work backwards from the
result. Or remove one limit and see what becomes possible; that shows which limit is the real problem.

**Algorithms and data structures** follow from the operations and the sizes: what is looked up, sorted,
counted or matched, how often, and over how many items. Get it correct first, then check its cost at
the stated size (`modern-practices.md`, "Efficiency principles"). A pattern is used when its problem is
present (`references/patterns/`).

## Merge the pieces into one solution

Good pieces do not add up to a good system by themselves. Most integration failures come from things
each piece silently expected of the others. Merging is its own step, with two halves.

**Shape the whole:**

- **The architecture and its modules** — "Choose the architecture", below — with which module may
  depend on which.
- **The data**: the main entities, how they relate, and one owner for each fact. How it is stored
  follows from how it is read and written, and from the rules it must never break.
- **The contracts between modules, and with outside systems**: what is asked, what comes back, how it
  fails.
- **The main flows**, end to end: what happens in which order, what commits together, what happens when
  a step fails or runs twice.
- **What is decided once for every piece**: identity and permissions, errors, logging, configuration,
  time, money. Two pieces that each invent their own are not merged.
- **The stack** — "Choose the stack", below.

**Then check it as one system:**

- **Walk each main need through the whole**, step by step, with real values. Do it again with a step
  failing, with a step repeated, and with two users at the same moment.
- **Put the expectations side by side.** Where two pieces disagree, fix the design now; in code it
  would be a bug at the seam.
- **Look for gaps and overlaps**: a need no piece serves, a rule no piece enforces, a fact with two
  owners.
- **Add up the qualities along the flow.** Five steps that are each fast enough can be too slow
  together, and a flow is only as available as everything it must call.
- **Prefer the best whole over the best piece.** A choice that is ideal for one piece but brings a new
  technology, a second way to do one thing or another copy of the data costs the whole system. Take it
  only when the need is real.
- **Take something away.** Remove each module, layer and technology in your head; what nothing would
  miss goes.
- **Go back to the problem** as the user described it. Does this solve it, for those users, within
  those limits?

## Choose the architecture

Neither the architecture nor the stack is assumed, or inherited from whatever you saw last. Each choice
names the need that drove it. If nothing drove it, it was a preference, and saying so honestly is
better than dressing it up.

- **The shape — the lightest one the stated needs allow**: one deployable, a modular monolith, or
  services. When each fits is in `references/architecture/modular-monolith.md` and
  `references/architecture/microservices.md`; services only for a stated need.
- **The style inside, per module** — Clean or vertical slices, from each style's "When it fits"
  (`references/architecture/clean.md`, `references/architecture/vertical-slice.md`) and the kind of
  module it is (`references/architecture/ddd-strategic.md`, "Subdomains").
- **How modules talk** — a call when the caller needs the answer now, an event when the others only need
  to react (`references/architecture/modular-monolith.md`, "Commands between modules";
  `references/architecture/event-driven.md`).
- **Never heavier than the needs ask**: every layer is paid for by every later change.

## Choose the stack

Researched, not remembered: a recommendation with its reasons and real alternatives. What to weigh:

- **Fit to the problem and the architecture.** Heavy concurrency, heavy data, heavy UI, scheduled
  batch, real-time — these point different ways.
- **The volume that was stated**, not one that might come.
- **Obligatory integrations.** An SDK that exists for one ecosystem and not another decides more than
  taste does.
- **Where it runs**, and what already exists there.
- **What the people who will maintain it know.** A new technology must earn the learning it costs.
- **How data is kept.** Relational, document, key-value, search, time-series, or several — driven by
  how it is read and written, not by preference.
- **Lifespan, support and licences.** How long the system lives, how long each pinned version is
  supported, and each licence.

## Agree on it with the user

One solution, in the conversation, short enough to answer without opening a file:

- the problem in one sentence, and the solution in a few;
- a simple picture, once there are more than about three parts;
- the decisions that shape it: each with its reason, the best alternative you rejected, and what is
  given up;
- what you assumed, and what you are least sure about;
- what you would build first, and why.

Then talk it through (`SKILL.md`, "Two engineers at one table"). Change the design where the user is
right, and run the merge checks again after a change that touches more than one piece. Record what was
decided (`references/project/decision-records.md`).

## Build it, measure it, improve it

- **Build a thin version through the whole first.** It proves the merge while changing it is still
  cheap. Then grow it by one thing a user can try at a time, each working before the next — never one
  layer or one module at a time.
- **Measure against the numbers from the analysis**, with the real dependencies and a realistic amount
  of data (`references/quality/testing.md`, `references/quality/performance.md`). A target nobody
  measured is not met.
- **When a result contradicts the design, believe the result** and find out why. If the design is at
  fault, say what you learned, change it with the user, and keep the record true.
- **Improve from evidence**: what was slow, what failed, what users could not do. Each improvement is a
  new, smaller problem on the same path.

## Signs it is going wrong

| Sign | What it means |
|---|---|
| A technology is named before the problem | The solution is choosing the problem |
| One option, with its reasons written afterwards | Nothing was compared; find the second idea |
| Every piece is fine, but nobody can walk one request through | The pieces were never merged |
| The easy pieces are done and the uncertain one is still waiting | Its answer may undo the others |
| A module named after a layer or a step — "processing", "helpers" | The cut follows the code, not the responsibility |
| The user agreed at once, and you never said what worries you | It was presented, not discussed |
| Weeks of design and nothing running | Build the thin version |
