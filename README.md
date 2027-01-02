# sdd-eng-skills

**Two agent skills that make your coding agent work like a senior engineer — and take bigger work
spec-first.**

![Format: Agent Skills](https://img.shields.io/badge/format-Agent%20Skills-blue)
![Platforms](https://img.shields.io/badge/install-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)
![License: MIT](https://img.shields.io/badge/license-MIT-green)

They run in Claude Code, OpenAI Codex, GitHub Copilot, Cursor and Gemini CLI — any tool that reads the
open [Agent Skills](https://github.com/agentskills/agentskills) format (`SKILL.md` folders) — and fall
back to plain project files for tools that don't.

## Quick start

You need Git — or the repository as a ZIP — and, on macOS and Linux, bash. Windows needs nothing else.

```bash
git clone https://github.com/SLjavad/sdd-eng-skills.git
cd sdd-eng-skills
```

| | Windows | macOS / Linux |
|---|---|---|
| **See what it would do** — writes nothing | `.\install.cmd --dry-run` | `./install.sh --dry-run` |
| **Install, or update after a `git pull`** | `.\install.cmd` | `./install.sh` |

Then start a new session in your agent tool and ask which skills it has: `software-engineer` and
`spec2code` should be listed. Your tool can stay open while you install.

## What you get

### `software-engineer` — solve the problem, then build it

- **Solves problems, not only tickets**: it finds the problem behind the request, breaks it down, solves
  every piece and merges them into one solution — architecture, modules, data, contracts and flows. From
  scratch or in an existing project.
- **Thinks with you, like a second engineer**: it brings real options and its own recommendation, tells
  you when it sees a problem in your idea, and you decide.
- **Asks instead of guessing**, and brings ideas as proposals — nothing outside the task is built
  without your yes.
- **Designs simply**: the project's own rules, then SOLID, DRY and KISS/YAGNI; rich domain entities;
  no abstraction without a present need.
- **Follows your architecture** — Clean, vertical slices, modular monolith, microservices,
  event-driven, DDD — and uses patterns only where they earn their place.
- **Treats security as correctness**, and keeps secrets and confidential data out of web searches and
  remote tools.
- **Tests what the code should do, then tries to break it** — business rules, the technical solution,
  performance and security, with real dependencies through Testcontainers and end-to-end tests for the
  critical journeys.
- **Has a procedure** for debugging, for performance investigation and for safe refactoring, plus code
  review and ADRs.

### `spec2code` — spec first, without the paperwork up front

1. **Business outline** — the problem, the users, the scope and the questions that are expensive to get
   wrong. No technology is discussed yet. *You approve.*
2. **Technical foundation** — architecture, stack and main data model, chosen from what you approved.
   *You approve.*
3. **Skeleton** — a thin running version of the whole structure.
4. **One part at a time** — detail it, design it, build it, review it, show it. You answer one short
   message per part, and the specs grow with the code.
5. **Close** — the whole release is checked end to end, and the specs describe the real system.
   *You accept.*

- **Few questions at a time**: only what changes the foundation or the part in hand; the rest wait for
  their part.
- **Small tools stay small**: say what you want, read a short summary, approve it, get the tool. One
  page records it.
- **Your team of agents**: one, or as many as you like, in the roles you give them. They work together
  through files.
- **Traceable**: numbered, testable requirements linked to design, steps and tests; decisions kept as
  ADRs.
- **Living specs**: a later feature is a change folder, merged into the specs when you accept it.

`spec2code` builds on `software-engineer` and links to it as `../software-engineer/`, so the two
sit side by side — the installer takes care of that.

## How to use them

There are no commands to learn. Say what you want; most tools load the right skill by themselves.

| You want to… | Say, for example | What happens |
|---|---|---|
| Work on code | *"The checkout total is wrong when a coupon is used. Find out why."* | `software-engineer` applies: it reads the project, asks if something is unclear, fixes the cause, tests it and reports what it checked |
| Find a solution | *"Our monthly report takes an hour and people keep re-running it. What should we do?"* | It looks for the real problem and the numbers, compares real options, recommends one, and builds it after your yes |
| Start a project or a major feature | *"Use spec2code: I want a booking system for a small clinic."* | It asks about the problem first, never the technology. You approve the outline, then the foundation, then answer one message per part |
| Get a small tool | *"I need a script that merges these CSV files."* | A short summary of what it understood, your yes, then the tool |
| Change a project that has specs | *"Let patients move a booking themselves."* | A small change updates the spec and the code together. A larger one gets its own change folder and the same flow, smaller |
| Work with several agents | *"Use three agents: a lead, a coder and a reviewer."* | It writes the shared protocol into the project. You start each agent, and each one ends its turn with the prompt for the next |
| Continue later | *"Continue the project."* | A new session, or another tool, picks up from the files |

If your tool doesn't load a skill by itself, name it, as in the second row.

## Installation details

Projects whose integration tests run their real dependencies also need Docker, or another runtime
Testcontainers supports. On Windows you can also double-click `install.cmd`.

<details>
<summary><b>Where it installs, and why it is safe to run again</b></summary>

- **Where** — `~/.claude/skills/`; also `~/.agents/skills/` when Codex, Cursor or Gemini CLI is
  installed, and `~/.copilot/skills/` when GitHub Copilot is. Set `CLAUDE_CONFIG_DIR` to install into
  another Claude Code folder. Cursor and VS Code read `~/.claude/skills/` too, so they may list a skill
  twice; the copies are the same.
- **Backed up** — every file it replaces or removes is first copied to
  `~/.claude/backups/sdd-eng-skills/<date-time>/`. To undo a change, copy the file back.
- **Repeatable** — it changes only what differs, and says "Already up to date" when nothing does.
- **Contained** — it touches only the skill folders it installs; your other skills and settings keep
  their place. Those skill folders belong to the installer: installing makes each one match the
  repository and uninstalling removes it — files you added included, backed up first. A skill folder
  that is a link, and a tool folder that *is* this repository, are left alone.
- **Windows** — `install.cmd` runs `install.ps1` without changing your execution policy. From Git Bash,
  `./install.sh` hands over to the PowerShell installer.

</details>

<details>
<summary><b>Options — dry run, uninstall, one skill only</b></summary>

| Option | Effect |
|---|---|
| *skill names* | Only these skills, separated by spaces or commas. None named means all of them. |
| `--dry-run` | Show the plan; write nothing |
| `--uninstall` | Remove the skills, with backups; your other skills stay |
| `--help` | Show the options |

In PowerShell, `-DryRun` and `-Uninstall` work as well. On Windows the same arguments go after
`.\install.cmd`:

```bash
./install.sh spec2code
./install.sh --uninstall spec2code
```

- **Installing named skills** puts in only those, plus any skill they link into — `spec2code` brings
  `software-engineer`, and the installer says so — and leaves the others as they are.
- **Uninstalling** removes the named skills — or, with none named, both — from every tool folder. It
  refuses, and changes nothing, when a skill you keep links into one you are removing, such as
  `software-engineer` while `spec2code` stays.
- **An unknown name** stops it before anything changes, listing the skills it knows.

</details>

<details>
<summary><b>Claude Code only — clone straight into its skills folder</b></summary>

```bash
git clone https://github.com/SLjavad/sdd-eng-skills.git ~/.claude/skills
```

The skills are then live where Claude Code reads them, and updating is a `git pull`. This needs
`~/.claude/skills` to be empty or absent; skills you add there later are ignored by Git. The installer
skips that folder and still updates every other tool's.

</details>

<details>
<summary><b>Installing by hand, or in another tool</b></summary>

Copy the two skill folders into the tool's skills folder:

| Tool | For you, in every project | For one project (commit it to share) |
|---|---|---|
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| OpenAI Codex | `~/.agents/skills/` | `.agents/skills/` |
| GitHub Copilot (VS Code, CLI, cloud agent) | `~/.copilot/skills/` | `.github/skills/` or `.agents/skills/` |
| Cursor | `~/.cursor/skills/` or `~/.agents/skills/` | `.cursor/skills/` or `.agents/skills/` |
| Gemini CLI | `~/.gemini/skills/` or `~/.agents/skills/` | `.gemini/skills/` or `.agents/skills/` |

`~/.agents/skills/` is shared by Codex, Cursor and Gemini CLI, and a project's `.agents/skills/` by all
four non-Claude tools. These locations were checked in December 2026; tools move fast, so check your
tool's documentation if one doesn't work.

- **A tool that supports Agent Skills** — its documentation mentions "Agent Skills" or `SKILL.md`:
  copy the folders where it says.
- **A tool that doesn't, but reads `AGENTS.md`**, as most coding agents do: copy the folders into the
  project, for example under `.agents/skills/`, and add this to the project's `AGENTS.md`:

  ```markdown
  ## Engineering baseline
  Before any task, read .agents/skills/software-engineer/SKILL.md and follow it. For a new project, a
  major feature, a small tool, a project with specs, or work shared between agents, also read
  .agents/skills/spec2code/SKILL.md. Open the reference files they point to only when the task needs
  them.
  ```

- **A tool that reads only its own instruction file**: put the same lines there, or one line telling it
  to read `AGENTS.md` first.

When an agent without the skills will work on a `spec2code` project, the project also gets
`docs/engineering/principles.md` — the rules distilled for it.

</details>

## Security

The skills tell the agent never to put secrets, credentials, personal data, internal hostnames or
proprietary code into web searches, MCP servers or any other remote tool. That is an instruction, not
enforcement — so also block secret files in your tool's permissions. In Claude Code, for example, add
deny rules such as `"Read(//**/.env)"` and `"Read(~/.ssh/**)"` under `permissions.deny` in
`~/.claude/settings.json`.

## License

MIT — see [LICENSE](LICENSE).
