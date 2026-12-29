# Reviewing a part

**Goal:** find what the implementation got wrong while it is still cheap, record every finding in a
file, and close the loop so the same correction is never needed twice.

**Every part is reviewed before it is shown.** A later release check looks only at what no single part
could show (`changes.md`).

**Any agent can run this** — the one that wrote the code, or a fresh one with no history. So it is
written to work from the artifacts alone: the specs, the plan and the code. A reviewer with no memory of
writing the code catches more than one that has; where the project has another agent, or the user can
open a fresh session, prefer that for the parts that carry money, security or data.

Write the review to one file, `docs/changes/CH-NNN-<slug>/reviews/R-NN.md`: a short summary first —
the part, counts by severity, blockers by name, what was checked — then the findings, grouped by lens.
**File only what outlives the session**: findings another agent must fix, or that stay open. When the
same agent reviews and fixes at once, the part's result names what was found, fixed and checked
instead.

## Contents
- What to review against
- Finding format
- Verifying the requirements
- Spec defects are findings too
- Improvements are proposals
- The loop
- Feed it forward
- Done when
- Reporting

## What to review against

**The spec, first and above taste.** The tech spec is the agreed design. A deviation from it is a
finding, even when the code is arguably better — because the document is now wrong, and the next reader
will trust it.

Then, in order:

1. **Requirement coverage — start at the matrix, not the code.** Every `Must` of the part with no tech
   spec entry or no plan step is a finding before you have opened a single source file — the cheapest
   finding you will ever raise. Then follow each plan step to its result and check the claim: a step
   marked `done` whose acceptance criteria are not actually met is worse than one still open.
2. **Spec conformance.** Does what was built match the files it claims to implement — the aggregates,
   tables and contracts as specified?
3. **Requirement verification, FR and NFR** — see below. The part most often skipped, and the part where
   a confident "verified" is most often unearned.
4. **Failure paths.** Every step of every flow — is the failure behaviour the spec specified actually
   implemented, or only the happy path? Every FR's stated failure behaviour, too.
5. **Silent-wrongness risk** — `design.md`'s question for each change: if this were exactly backwards,
   what would tell us? "Nothing" is a finding, whether or not the code is currently correct.
6. **The threat model.** Every mitigation implemented and tested; no trust boundary or data class the
   model does not know about.
7. **Every code-quality lens in software-engineer's `review.md`** — correctness against the spec's
   worked examples and edge cases, design, domain, dependencies, efficiency at the spec's stated scale,
   the security audit (always), tests, readability and leftovers — plus the architecture tests an ADR
   names.
8. **The documents tell the truth.** The specs, ADRs and area records match the code. A mismatch is a
   `spec-defect` finding, or `conformance` where the code is what is wrong.

The order above is the minimum; add any lens the change calls for — a data migration, accessibility,
operability, compatibility with existing clients.

## Finding format

Every finding uses the one finding format in software-engineer's `references/quality/review.md`
("Writing findings"), with these lenses beside its own: requirement-gap, conformance, unverified,
silent-risk, failure-path and spec-defect. `F-` ids are scoped to the change and run in one sequence
across its reviews; cite them as `CH-007/F-12`.

**A defect that pre-dates the change**, in code it did not touch, is recorded with `Introduced by this
change: no` and never blocks the change. Tell the user at once when it is a blocker or major; it
becomes a *Known defect* on the requirement it breaks or a proposal for its own change, and the user
decides when it is fixed.

## Verifying the requirements

Take each requirement's `Verification` field and actually do it, by its method in software-engineer's
`testing.md` — **functional as well as non-functional**. An unverified requirement is reported as
unverified, never as met.

- **Functional requirements: exercise the acceptance criteria, do not read them** — run the test that
  covers each and name it, or probe it, the stated failure behaviour included. **"The implementation
  looks correct" is not verification of an FR** and must not be recorded as one.
- **Non-functional requirements: produce the number** and compare it with the target.
- **Record what each ran against.** A structural check is recorded as one, never as a measurement; a
  dedicated plan the tech spec specified and nobody ran is an open finding; a blank is never "not
  verified".

A requirement whose criteria were checked and **missed** is a finding at the severity its consequence
deserves — for an NFR, read the reason its priority already carries rather than guessing.

## Spec defects are findings too

If the implementation is right and the spec is wrong, that is a `spec-defect` finding against the
document, located by file and id. It is fixed by amending the spec — keeping the superseded decision
visible with the reason it changed, through a superseding ADR where the decision was one — never by
quietly letting the code diverge.

This is the most valuable category the review produces, because an approved spec that disagrees with
working code is worse than no spec: it actively misleads everyone who reads it next.

## Improvements are proposals

An optimization, a refactor, an upgrade or a better design that is not a defect is **not a finding**. It
goes to the proposal register (`discovery.md`) in the one proposal format — with its evidence, expected
gain, cost, risk and verification — and waits for the user. Nothing is changed because a reviewer
preferred it.

## The loop

1. **The reviewer lists all findings** before any fixing starts. Reviewing and fixing in
   the same pass produces a shallow review, because the reviewer starts optimising for what is easy to
   fix.
2. **Present a summary**: counts by severity, and the blockers by name.
3. **The fixer works the findings in severity order**, filling in `Outcome` on each and setting
   `Status` — or, where the fixer is another agent, reporting each outcome for the reviewer to record
   (`roles.md`).
4. **Rejections need a written reason**, in the file, and a blocker or major is rejected only by the
   user — until then it stays open. "Deliberate because X" is a legitimate outcome and becomes an
   area-record entry — see below.
5. **Re-check only what changed.** Verify each fix against the finding that prompted it; do not
   re-review untouched code.
6. **Close the review** with a line stating what remains open and why.

What is still open when the session ends lives in a file, not in chat.

## Feed it forward

The point of recording feedback is that the correction is not needed a second time.

- **A rejected finding that was actually deliberate** belongs in the area record, with the failure it
  prevents. That is what stops the next reviewer — or the next agent — "fixing" it.
- **A finding that recurs across reviews** is not an implementation problem; it is a missing rule. Add
  it to the area record, the stack playbook, `AGENTS.md`, or an architecture test, so it is prevented
  rather than caught.
- **A whole category of finding appearing repeatedly** means the spec was too vague in that area. Note
  it, so the next part's design covers it up front.

## Done when

- Every blocker and major the change introduced is fixed, or rejected by the user with a written
  reason; the ones that pre-date it are with the user.
- Every fix has been verified against the finding that prompted it.
- Every `Must` requirement of the part has been checked against its acceptance criteria, not just
  against its step being `done`.
- Every requirement of the part — FR and NFR — has its verification outcome recorded once, in its step's
  result or report: the test that ran, the probe result and what it ran against, an
  explicit "mechanism checked, outcome not measured", or an explicit "not verified, needs X". No blanks;
  where one falls short, the gap is a finding here.
- The security lens ran, and the critical and high findings the change introduced are closed.
- Every spec defect is amended in the spec, not just in the code.
- Anything deliberate that looked wrong is recorded where the next reader will find it.
- The remaining open findings are listed with the reason each is still open.

## Reporting

Counts by severity, blockers by name, what was fixed, what was rejected and why, what remains open, the
proposals raised, and any rule added to a record. Short — the files hold the detail.

Never report a review as clean without saying what you actually checked. "No issues found" after reading
three files is not a review, and saying so is more useful than the reassurance.
