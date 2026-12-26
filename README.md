# section-roles

A Claude Code plugin that gives one session group in the Claude desktop app (Code tab) four roles:

- **coordinator**: holds the overview, assigns work, relays decisions, calls the advisor.
- **explainer**: read-only, answers questions about the project.
- **executor**: one per ticket or branch, does the work, uses subagents inside.
- **advisor**: read-only critic; reviews large tasks once and settles disputed points.

Commit, push, MR, merge and ticket changes happen only on the user's own words, or on a standing approval the user has given.

## Adapting it to a project

The plugin holds defaults. Put what differs into the project's `CLAUDE.md`, for example:

```
## Working with roles
- Large tasks: anything touching billing or the public API.
- Reviewer of large tasks: the backend team, on the MR.
- No question needed: commit, push of own branches, opening an MR. Always ask: merge.
```

## Changes in 0.2.1

- A role the coordinator started reports in its final message only; the app forwards it. In 0.2.0 every report arrived twice. `SendMessage` stays for urgent points, for turns the user started, and for sessions opened by hand.

## Changes in 0.2.0

- Tasks are small or large. Small ones skip the advisor; large ones get one review, with the checks split between coordinator and reviewer.
- Disputed points only: at most four rounds, then the user decides.
- One full report per task instead of two copies.
- Standing approvals.
- One internal round, then one message, when talking to another team.
- The ledger keeps open items only; closed ones move to an archive file.

## Install

```
/plugin marketplace add https://github.com/HungNg2/section-roles.git
/plugin install section-roles@section-roles
```

Then, in a session of the project, run `/section-roles` to make it the coordinator.

If you used a copy in `~/.claude/skills/section-roles/` before, remove it (or the `section-roles` line in `~/.claude/CLAUDE.md`) so the skill is not loaded twice.

## Requirements

The Claude desktop app: the roles use its session tools (start a session, message it, rename it). Ledgers are kept per machine in `~/.claude/section-roles/`.
