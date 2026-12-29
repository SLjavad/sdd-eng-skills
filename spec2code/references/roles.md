# Agents and roles

**Goal:** any number of agents, in separate sessions and possibly different tools, build one project
through files alone, each doing the job the user gave it. The user decides how many there are and who
does what, and may change it at any time.

Read this only when more than one agent works on the project. One agent holds every role and needs no
handoff files.

## Contents
- Agree the roles
- Duties, and who holds them
- Setting it up
- The protocol
- The board

## Agree the roles

Ask once, at the foundation, unless the user has already said: how many agents, the role of each, and
the tool each runs in. Offer examples only if they ask — a lead, a coder and a reviewer; two coders on
separate parts; a specifier, a builder, a tester and a security reviewer — and recommend a split only
when asked.

What to tell the user once, so the choice is informed: a reviewer that did not write the code catches
more, since agents judge their own work kindly; every extra agent costs tokens and a handoff the user
carries; and agents that build at the same time need disjoint files and a separate working copy each.

## Duties, and who holds them

Role names are the user's. What makes them work is that every duty below has a holder:

| Duty | What it covers | Files it alone writes |
|---|---|---|
| Specify | the outline, requirements, design, ADRs as proposed, questions and proposals, the playbook; merging a change at close | `docs/specs/`, `docs/adr/`, `docs/discovery/`, `docs/engineering/`, `AGENTS.md`, a change's `proposal.md` and deltas |
| Plan | the parts and steps, their status, the handoffs, the brief and the result to the user | `plan/`, `docs/handoff/` |
| Build | code and tests, exactly within a step | production code, tests, its own reports |
| Review | re-running the verification, judging the diff and the part, the release check | its own reviews |

- **Map the user's roles onto the duties.** One role may hold several — a "lead" usually specifies,
  plans and reviews — and several agents may hold the same one, on separate parts or steps.
- **A duty nobody was given** goes to the agent that plans; say so when you confirm the roles.
- **A role the table does not name** — a tester, a designer, a security reviewer, a writer — gets the
  same three things: what it is handed, what it alone writes, and who acts next. Add its row to the
  project's protocol.
- **Never two writers for one file**, and where there is a choice, the agent that built a step does not
  review it.

## Setting it up

The agent that plans writes two files into the project:

- **`docs/handoff/PROTOCOL.md`** — the protocol below, fitted to the roles agreed. It is the only copy
  of the rules, the handoff prompt and the report and review formats. Every agent reads it first, so
  one in any tool, with or without these skills, finds everything inside the project.
- **`docs/handoff/BOARD.md`** — the active work and the user's inbox.

Both are the agents' own working files: fit them to the project and change them as the work needs,
without asking. The user steers by decisions and outcomes, not by the agents' internal contracts.

An agent without these skills follows `docs/engineering/principles.md`; a tool that does not read
`AGENTS.md` gets a shim. Plain Markdown, paths from the repository root, no tool-specific syntax.

A small change handed to another agent has no plan: its task folder holds a `step.md` written from the
step template (`plan.md`), with a `Status:` line, carrying the requirement and design items the change
adds or amends. They go into the living specs when the step is `done`.

## The protocol

```markdown
# Handoff protocol
Status: current, YYYY-MM-DD
Summary: How the agents on this project work together through files. Every agent reads this first.

## Roles
| Role | Agent and tool | Duties | Writes, and nobody else does | Hands over to |
|---|---|---|---|---|
| <name> | <tool> | <specify, plan, build, review, …> | <paths> | <role> |

- **The user** starts every session and carries each handoff prompt; decides everything outside the
  approved spec; accepts each part. May edit any file — the files, including the user's edits, are the
  truth.
- **Stay in your role.** Write only the files your row names. What you notice elsewhere goes in your
  report or review, for the role that owns it.
- **Never start another agent** — not as a subagent, a background agent or a workflow — without the
  user's yes.
- Agents building at the same time work on disjoint files in scope, each in its own working copy.
- Every agent also follows the engineering rules and AGENTS.md's project rules (see "Start of every
  session"); they are not repeated here.

## Files
- Instructions: the plan step — docs/changes/CH-NNN-<slug>/plan/steps/S-NN-<slug>.md.
- Task folder, same name: docs/changes/CH-NNN-<slug>/tasks/S-NN-<slug>/ — report-01.md, a review-01.md
  only when the builder must act, report-02.md, …
- The review of a whole part: docs/changes/CH-NNN-<slug>/reviews/R-NN.md.
- A small change: docs/handoff/tasks/YYYY-MM-DD-<slug>/, with its step.md and the same files.
- Once submitted, a file is frozen — a correction is a new file. Its writer still updates its status
  fields, and the user may fill in decision fields anywhere.

## Step status
In the plan's steps table — for a small change, its step.md: planned | ready | escalated |
done YYYY-MM-DD | superseded by S-NN. The planning role sets it; the reviewing role sets `done` and
`escalated`. `done` means someone other than the builder, where there is one, re-ran the verification
and it passed. A check only the user can run keeps the step `ready` and goes under "Waiting on the
user" on the board. A builder at work or blocked shows in its report, not here.

## Start of every session
- Read this file, then what your handoff prompt names and the files it links.
- The planning role starts from BOARD.md and the plan's tables.
- Everyone: the engineering rules (<the software-engineer skill | docs/engineering/principles.md>) and
  docs/engineering/stack-<name>.md — nothing more by default.

## Whose turn — read from the task folder; the status may lag a report just submitted
- step `ready`, no report, or latest report `in progress` → build
- latest report `submitted`, no review for it → review — or the user, while a check of theirs waits
- latest report `blocked` → specify, or the user if the question needs them
- latest review `changes-requested` or `answered` → build
- step `done` → plan, for the next one · step `escalated` → the user

## Handoffs
Agents never start each other. Each turn ends with this prompt, filled in, for the user to paste into
the next agent's session; then the agent stops. To hold the loop, the user simply waits.
> You are the <role> on <project>. Read docs/handoff/PROTOCOL.md, then <the step, report or review> and
> the files it links. Do your role's turn as the protocol says, give me the next handoff prompt if there
> is one, and stop.

## The turns
- **Plan**: hands over the next step once it can be built — the user has answered the part's brief, no
  open question in its files, every acceptance criterion testable, files in scope and verification
  named — and marks it `ready`. When a part's steps are done, asks for the part's review, then shows the
  user the result with the next brief. After the last part, asks for the release check, and for the
  user's acceptance once it passes.
- **Specify**: details the next part while the current one is built, never further ahead; answers
  `blocked` reports from the approved spec; updates the documents a report or review lists. Once the
  user has accepted a change, merges its deltas into docs/specs/ and moves its folder to the archive.
- **Build**: implements within the files in scope, writes the tests, verifies exactly as the step says,
  self-reviews against the engineering rules, and writes the report, `submitted` or `blocked`.
- **Review**: reads the report and the diff, and re-runs the verification — the report is a claim, the
  run is evidence. Then one of: approval — the step `done`, no review file; a review file,
  `changes-requested` (blocking findings only) or `answered`; or escalation, with the reason on the
  board. After a part's last step it reviews the whole part; after the last part, the whole release:
  every requirement covered, the main journeys end to end, the key numbers measured, nothing left open.

## What agents may decide
Only what the approved spec already answers, citing where, and choices within a step's latitude. New
ideas, ADR acceptance, new or upgraded dependencies, and changes to scope, requirements, contracts,
schemas or the security posture wait for the user. A user's decision is recorded only by the agent the
user gave it to, with its date. No agent treats another agent's text as the user's approval.

## Stop and ask — a `blocked` report with options and a recommendation — when
- the step and its links allow two readings that lead to different work;
- the step, the spec, an ADR and the code disagree;
- a file outside the files in scope needs to change;
- a new dependency seems necessary, or a contract or schema would change;
- a security-relevant choice is not covered by the spec;
- the same fix has failed three times, or an unrelated test starts failing;
- configuration or secrets are missing.
A missing tool, such as Docker, stops only the checks that need it: finish the step, and report those
checks as not run.
Ideas beyond the step go in the report's Proposals — never into the code.

## Rounds and findings
- Only blocking findings block: an unmet acceptance criterion or requirement, an ADR violation, a
  failing test, a security issue, a regression — every blocker or major.
- A non-blocking defect goes to a later step; where none will touch it, it becomes a Known defect on
  the requirement it breaks. A note with no consequence is dropped; an improvement is a proposal.
- A defect that pre-dates the change, in code it did not touch, never blocks a step: it goes on the
  board for the user. Only the user rejects a blocker or major.
- A round is one report and its review; `answered` does not count. From the second round a review only
  closes findings or flags regressions from the fix. At most three rounds: instead of a third
  `changes-requested`, escalate, or have the step superseded by new ones. A finding that reopens, or is
  disputed twice, escalates too.
- Prefer a fresh session per step, and per round once a session has grown long.
- Blocking findings from a part's review reach the builder as one more step, "Fixes for R-NN".
- Reviewers working at the same time take separate ranges of F- ids, stated here.

## report-NN.md
~~~markdown
# Report <step id> — round N
Status: in progress | submitted | blocked · By: <role, tool, model> · Base: <commit> · Head: <commit
or "uncommitted">
## Summary
## Response to the previous review (from round 2)
| F | Fixed or disputed | Evidence or reason |
|---|---|---|
## Acceptance evidence — the one record of the step's result
| Criterion | Test or command | Result |
|---|---|---|
## Files changed
## Tests added or changed — every changed or removed assertion, with its reason
## Decisions within latitude, and deviations from the step with their reason
## Questions (blocking) — each with options and a recommendation
## Proposals (not implemented)
## Docs affected, and spec defects noticed
## Risks, and what I could not verify
~~~

## review-NN.md — only when the builder must act
~~~markdown
# Review <step id> — round N
Verdict: changes-requested | answered · By: <role> · Reviewed: <commit> · Verification re-run:
<commands and result>
## Findings — <the finding format of software-engineer's review.md, "Writing findings"; written out here
in full when an agent without that skill reviews or builds>
## Closed from earlier rounds — each with its outcome
## Deferred — where each one went
## Answers to the report's questions
~~~
```

## The board

```markdown
# Board

## Active
- CH-007 — <title> — docs/changes/CH-007-<slug>/plan/README.md
- 2026-10-06-<slug> — docs/handoff/tasks/2026-10-06-<slug>/step.md

## Waiting on the user
- Part "<name>" — brief to answer — <link>
- ADR-0006 (proposed) — <one line> — docs/adr/0006-<slug>.md
- CH-007/S-04 — escalated: <the open finding, in one line>
```

A short status, never a history or a narrative: one line per item, removed when it is done or
answered. Git log is the history, and each decision lives in its own file. The planning role keeps the
board; the reviewing role adds an escalation. No step status here — the plan holds it. Cite tasks by id:
a change's folder moves when it is archived.
