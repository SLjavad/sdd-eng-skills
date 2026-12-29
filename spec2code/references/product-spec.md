# Stage 1 — Business outline

**Goal:** the user and the agent agree on what is being built, for whom, and why — and on every business
question that would be expensive to get wrong. A reader who knows nothing about the project can explain
it from these files.

**It is an outline.** It covers the whole product at low detail, and only the expensive questions in
depth. The rules, screens and edge cases of each capability wait for its part (`plan.md`).

**Hard rule: no technology in these files.** No framework, language, database, library, hosting or
protocol. If a sentence names one, it is a decision made before its reason. The one exception is a
technology the business is *required* to use — an interchange standard its customers mandate, an
existing system it must work with. That is not a design choice: record it in the scope as a CONSTRAINT,
with its source.

Write to `docs/specs/01-product/` — or, for a later change, as product deltas in the change folder
(`changes.md`).

## Contents
- What to establish
- The expensive questions
- The files
- The glossary is not optional
- What each part adds
- Done when
- Then stop

## What to establish

Draft an answer to each from what you have been told, mark what you inferred, then ask about the gaps
that would change the outline (`discovery.md`).

**Purpose**
- What is this, in one paragraph a non-specialist understands?
- What problem does it remove, for whom? Describe the situation *today* and what it costs — in time,
  money, errors, or lost work. A problem with no stated cost cannot be prioritised.
- What is the single outcome that would make this a success, and how will it be seen? One, not five.

**Users**
- Who are the distinct roles, and what is each trying to get done? Which is primary?
- What do they use today, and why is that inadequate? "Nothing" is a real answer and a warning sign.
- Who else is affected without using it — operators, support, finance, auditors? These surface late and
  expensively.

**Capabilities**
- What does the product let each role do? One line each, in the user's language.
- Which are the product, and which support it? If everything is essential, scope has not been decided.

**The main journey**
- The primary journey end to end, in numbered steps, in user language — no components, no calls — and
  what the user can do when it goes wrong. Other journeys are named in one line and written with their
  part.

**Scope**
- In the first release, out, and explicitly later. The "out" list is what prevents scope creep, so it
  is written down even when it feels obvious.

## The expensive questions

These are the business answers that shape the data, the structure or the security of the whole system.
Found late, they mean rebuilding. Go through every row against every capability, before any code:

| Subject | What to settle |
|---|---|
| Who may see and do what | roles and their limits; whether separate customers or departments must never see each other's data |
| Money | what is charged, refunded, split or taxed; currencies; rounding; who carries a loss |
| Law and contracts | privacy, consent, retention and deletion duties; the industry's rules; what a contract promises |
| History and proof | what must be provable later: who did what, the price at that moment, what a record said before it changed |
| Outside systems | what it must work with, who owns the truth of each piece of data, what happens when it is down |
| Volume | how many users, transactions and records now, and growing how fast; the peaks |
| Availability and recovery | what a stop costs, and when one is acceptable; two numbers — how soon it must be back, and how much of the latest work may be lost |
| What cannot be undone | payments, messages to people, deletions; two people wanting the same last item |
| Place and language | countries, languages, time zones, calendars; devices; use without a connection |
| Existing data | what must be brought over, from where, and how clean it is |

- **The user decides each row**, or says it does not apply. None is `assumed` and none stays `open` when
  the outline is approved. Propose an answer wherever you can, so most need only a yes.
- **Ask in business words.** "May one branch see another branch's customers?" — not "is it
  multi-tenant?".
- **Only the row that applies gets depth.** Most products have three or four that matter; the others
  take one line together: "does not apply: …".
- **A row the table does not name counts too.** Ask what else, if it changed next year, would hurt most.
- **Decided does not mean frozen.** The user may change any of them later; you then say what is already
  built on it and what the change costs (the skill's "Amending an approved spec").

Each answer lands where it will be used: a duty or a limit as a key requirement (`requirements.md`), a
constraint in the scope, a rule of the business in the glossary or its capability.

## The files

Start with these. Each opens with the standard header (status, summary, ids, related):

| File | Holds |
|---|---|
| `overview.md` | The summary; the problem today and its cost; the outcome that means success and how it is measured; the users; the capabilities, one `C-NN` line each; the main journey, `J-01`; scope — in, out, later, and constraints with their source; the main risks |
| `../glossary.md` | Every domain term used so far, defined once |
| `../02-requirements/overview.md` | The key requirements: what the expensive questions decided (`requirements.md`, "At the outline") |

Split a section into its own file — `users.md`, `capabilities.md`, `scope.md`, `journeys/J-NN-<slug>.md`
— when `overview.md` passes the size budget, not before.

Assumptions and open questions are not sections. They are entries in `docs/discovery/questions.md`,
cited by id where they apply.

## The glossary is not optional

It is the highest-value file for handoff and the one most often dropped. Two words for one concept —
"order" and "purchase", "client" and "customer" — reliably produce two models of it, two sets of
names, and a bug at the seam. Fix the vocabulary here, in the product's own language, and the tech
spec inherits it. Include the terms the users themselves use — in their own language where that
differs — even where they are imprecise, and note the precise meaning this project gives them. The
glossary lives at `docs/specs/glossary.md` and is shared by every stage; past 300 lines, split it by
domain area. A term that means different things in different bounded contexts gets one entry per
context — `Customer (Billing)`, `Customer (Support)` — added once the tech spec names the contexts
(software-engineer `ddd-strategic.md` "Ubiquitous language").

## What each part adds

When a part is detailed, its side of the product files grows with it: the capability's role, frequency
and what happens if it is unavailable; its journeys, step by step, with what the user sees when each
step goes wrong and what they can do next; its new terms. That is product work, done before the part's
design.

## Done when

- A stranger reading only these files can explain the project, its users and its purpose.
- Every capability of the first release is named, and the scope has an explicit "out" list.
- The main journey is written, with what happens when it goes wrong.
- Every expensive question is answered by the user or marked as not applying.
- No technology appears anywhere, and nothing technical has been asked.
- Details of single capabilities are absent or in the register, deferred until their part.

## Then stop

Present the outline in the conversation: the problem and the product in a few sentences, what is in and
out, the expensive questions with their answers, anything you assumed, and how many questions wait for
their part. Link the files. Get approval or corrections, and once approved set the files' `Status` to
`approved`, with the date. Do not mention a stack — the foundation is where that conversation starts.
