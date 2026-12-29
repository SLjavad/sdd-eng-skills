# Small track

**Goal:** the user says what they want, and gets it. One page records it, one approval starts it, and
nothing else stands between the request and the working tool.

This file replaces every stage file for small work: no outline, foundation, plan, registers, ADRs or
review files.

## Contents
- When it applies
- How it runs
- The page
- What never relaxes
- Outgrowing it

## When it applies

Take it for anything the user wants small and fast — a script, a utility, a one-job tool, a quick
project — when what it must do fits one page. Take it without asking: say in one line that you are
treating it as small. The user can always choose the full flow, or choose this one for something
larger.

Two signs say it is not small, whatever its length: other people will depend on it as a product, or it
carries a legal, contractual or audit duty. Then say so and let the user choose.

## How it runs

1. **Understand the request.** Ask only about a gray area where a wrong guess would give the user the
   wrong tool, or is costly to undo — deleting or overwriting data, spending money, sending something
   to other people. Decide everything else yourself. A clear request gets no questions.
2. **Write the page**, `docs/spec.md`, from what the user said and what the repository holds.
3. **Explain it in the conversation, and stop once.** In a few lines: what you understood the user
   wants, what it will do and will not do, how you will build it, and what you assumed. Link the page.
   The user approves from your explanation alone or reads the page first — either is enough — or
   corrects it. Put the corrections in the page. No code is written before the yes.
4. **Build it**, verifying each item under "What it must do" as it says.
5. **Review your own work** (software-engineer `review.md`), security included, and fix what you find.
6. **Report**: what works and how to run it, what each check showed, and anything you could not check.

**A later change** edits the page and the code together, after the same short explanation and yes. An
idea beyond the page is one line in the report, and is built only after the user's yes.

## The page

Kept to about a page, and never past 150 lines. Leave out a section that has nothing to say.

```markdown
# <Project>
Status: draft | approved

## What it is
Two to four sentences: the problem, what the tool does about it, and for whom.

## What it must do
1. <one behaviour, in one sentence> — checked by: <the test, or what to run and what to see>

## Out of scope
What it will not do.

## How it is built
The language and runtime with their versions; each library with its reason; where it runs; what it
reads and writes.

## What can go wrong
What happens when an input is bad or something it depends on is down; the secrets and personal data
it handles, and where they live.

## Assumptions
What you decided without asking.
```

- **What before how**, here too: "How it is built" follows from "What it must do".
- **Every item under "What it must do" names its check.** An item nobody can check is a wish.
- **Versions, libraries and checks follow software-engineer**: `modern-practices.md` for what is
  pinned, `testing.md` for each check.
- **`AGENTS.md`** gets the purpose, the commands and a link to the page, and `CLAUDE.md` its
  `@AGENTS.md` line, so the next session finds them. A single script needs neither.

## What never relaxes

Being small removes documents and stops, never scrutiny. software-engineer applies in full: ask instead
of guessing where it matters, test the rules that are hard to get right, treat security as part of
correctness, keep confidential data out of remote tools, and verify before reporting. A small tool that
moves money still gets full tests on its money rules and a security review.

## Outgrowing it

When it gains a second job, users who depend on it, or data others rely on, say so and propose the full
flow. With the user's yes, it is an existing project (`setup.md`, "Existing projects"): the page's
content moves into `docs/specs/` as the tool is today, the page is deleted, and the next addition is
its first change.
