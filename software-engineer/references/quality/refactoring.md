# Changing existing code safely

Refactoring changes the structure of code without changing what it does, in small steps that each
leave the system working. A restructuring that leaves it broken for days, or changes behaviour on the
way, is a rewrite under another name — and carries a rewrite's risk. You know the refactorings; this
file holds the discipline.

## Contents
- When to refactor
- Pin the behaviour first
- Small steps
- Structure and behaviour apart
- Getting untested code under test
- Replacing something large
- What to avoid

## When to refactor

- **To make the change in hand easy**: reshape the code first, then make the change, which is now
  small. Structure the approved change needs is part of the work — its own steps, done first, and
  named in the report.
- **Anything else is a proposal** — code you passed through, a shape you would prefer, a module in an
  older style (`review.md` "Improvements are proposals").
- **Before changing code that looks wrong, look for its reason** (`decision-records.md` "Code that
  looks wrong and is not").
- **Leave it alone** when it works, rarely changes and nobody needs to understand it, or when it is
  about to be replaced.

## Pin the behaviour first

- **Run the tests that cover the code before touching it**; they must pass first, so a later failure
  is yours.
- **Where it has no tests, add characterization tests**: record what it does today, including what
  looks wrong (`testing.md`, the method table). A bug found this way is reported, not fixed inside the
  refactoring.
- **Pin what callers observe**, not how the code is built (`testing.md` "Writing a test worth
  having").

## Small steps

- **One named transformation per step**, with the tests run after each. A step that fails is undone,
  not debugged forward.
- **Use the automated refactorings** of the editor or language tooling where they exist.
- **Each green step can be undone alone** — its own commit where the project's git rules let agents
  commit.
- **The system works and can be released after every step.** If it cannot, the steps are too big.
- **Contracts stay stable while callers move**: add the new form, keep the old one delegating to it,
  move the callers, then remove the old one.

## Structure and behaviour apart

- **A step changes structure or behaviour, never both.** The structural change goes first, as its own
  change.
- **When a structural need appears in the middle of a behaviour change**, finish or set aside the
  behaviour change, make the structural one separately, then continue.
- **A behaviour difference found during a refactoring is named**, even when it fixes a bug
  (`SKILL.md` "Behaviour never changes silently").

## Getting untested code under test

- **Look for a seam**; where there is none, make the smallest mechanical change that creates one —
  pass the dependency in instead of creating it inside — and nothing more until the tests exist.
- **Test from outside when a seam would need a large change.** An integration test against the real
  dependencies (`testing.md`) needs no seam.
- **New logic goes into new code**, with its own tests, called from or wrapped around the old code.
- **To understand tangled code, refactor a scratch copy freely, learn, and throw it away**; then make
  the real change in steps, with tests.

## Replacing something large

- **No big-bang rewrite.** It chases parity with a system that keeps changing, and nothing ships until
  the end.
- **Replace gradually**, releasable throughout: an abstraction in front of a component, the callers
  moved, the new implementation behind it; for a whole system, one capability at a time.
- **Where results must match, run old and new side by side** and compare their outputs before
  switching; then remove the old one and every transitional piece.
- **A large replacement is an architecture decision**: an ADR, decided by the user
  (`decision-records.md`).

## What to avoid

- **Refactoring and changing behaviour in one step.**
- **Refactoring with no tests running.** "It compiles" proves the syntax, not the behaviour.
- **A long-lived branch** that drifts from the main line while the refactoring grows.
- **Editing behaviour tests to make a refactoring pass.** A test that must change was testing the
  implementation.
- **Tidying code the change does not need**, folded into the change instead of proposed.
