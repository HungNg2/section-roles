# section-roles

A Claude Code plugin that gives one session group in the Claude desktop app (Code tab) four roles:

- **coordinator**: holds the overview, assigns work, relays decisions, calls the advisor.
- **explainer**: read-only, answers questions about the project.
- **executor**: one per ticket or branch, does the work, uses subagents inside.
- **advisor**: read-only critic at checkpoints (before plans, before every MR).

Commit, push, MR, merge and ticket changes happen only on the user's own words.

## Install

```
/plugin marketplace add https://github.com/HungNg2/section-roles.git
/plugin install section-roles@section-roles
```

Then, in a session of the project, run `/section-roles` to make it the coordinator.

If you used a copy in `~/.claude/skills/section-roles/` before, remove it (or the `section-roles` line in `~/.claude/CLAUDE.md`) so the skill is not loaded twice.

## Requirements

The Claude desktop app: the roles use its session tools (start a session, message it, rename it). Ledgers are kept per machine in `~/.claude/section-roles/`.
