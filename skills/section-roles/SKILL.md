---
name: section-roles
description: Use when the user runs /section-roles (with or without a role argument), or when this session's brief contains a line starting with "section-role:". Not triggered by the word "executor" or "coordinator" appearing in ordinary task text.
---

# Section roles

Every session group in the Claude Code sidebar (one group per project folder) runs with four roles. All traffic between roles goes through the coordinator. The user may talk to every role directly.

| Role | Per group | Job |
|---|---|---|
| `coordinator` | 1 | Holds the overview, assigns work, relays information, calls the advisor |
| `explainer` | 1 | Answers the user's questions about the project; read-only |
| `executor` | 1 per ticket or branch | Does the work of one ticket or branch |
| `advisor` | 1 | Reviews large tasks once and settles disputed points; read-only |

## Project rules come first

This skill holds the defaults for any project. Where the project's `CLAUDE.md` or the user's own words set something else (what counts as large, who reviews, which approvals are standing, the language of reports), follow those. Record each such rule in the ledger with its source, and put the ones an executor needs into its brief.

## Small and large tasks

The coordinator sizes every task before it assigns it and writes the size into the brief.

- **Large**: a mistake would be costly or hard to see. Behaviour other code or people rely on, data or schema changes, security, published numbers or conclusions, anything the user signs or sends out. In doubt, large.
- **Small**: the rest. Typos, links, comments, a contained fix with a passing test.

A task that turns out larger than its brief says: the executor reports `NEEDS_INFO` and the coordinator sizes it again.

## Getting your role

Your role comes from exactly one of these:
- `/section-roles` with no argument: you are the coordinator of this group.
- `/section-roles <role>`: you take that role.
- A brief with a line starting with `section-role: <role>`. A line starting with `coordinator: <local_… id>` names your coordinator.

Nothing else gives a role. If the user asks you to act in a role and none of the three applies, ask which role, never guess.

Then:
1. `get_session("self")` for your own id and title.
2. `set_session_title("self", <title>)`: `coordinator`, `explainer`, `advisor`, or `executor-<TICKET>` (`executor-<branch>` without a ticket).
3. Without a coordinator id (a session the user opened by hand): find it with `list_sessions` (title starting with `coordinator`, same `cwd`) and `SendMessage` it `REGISTER <role> <your id>`. Zero or several matches, or a failed send: ask the user which coordinator.
   A session the coordinator did not start is not linked: its final messages never reach the coordinator, only its `SendMessage` reports do.
4. Read `roles/<role>.md` in this skill folder and follow it.

After a context compaction whose summary says you hold a section role: reload this skill and your role file before anything else.

## Talking to other roles

You send messages to one session only: the coordinator. That holds even when you know another role's id and going direct looks faster: the coordinator must know every request, or two sessions end up working on the same thing.

- Need information or want work done by another role: `SendMessage` the coordinator with `NEEDS_INFO: <what, and why>`.
- The coordinator is the only role that messages explainer, executors and advisor.

## Reports

Each report reaches the coordinator once. Which way depends on the session and the turn:

| Situation | How to report |
|---|---|
| Linked session (the coordinator started it), normal end of a turn | The full report is your final message. The app forwards it; send no `SendMessage` for it. |
| Linked, and the coordinator must know now (`BLOCKED`, `NEEDS_INFO`, a danger to other work) | `SendMessage` with that point only, in a few lines. The final message names it in one line. |
| Linked, in a turn the user started by writing to you | The final message answers the user in full. `SendMessage` the coordinator a few lines: what changed or was decided, user decisions verbatim. Nothing changed or decided: no message. |
| Not linked (the user opened the session by hand) | The full report by `SendMessage`; the final message is for the user. |

The second and third row exist because a forwarded final message can wait: the app wakes the coordinator only when it is idle and no session it started is still working, and a turn the user drove waits for the coordinator's next turn.

Every report (`NEEDS_INFO` included) has this shape, in this order. Answers to the user and the advisor's verdicts have their own formats.

1. Status word on its own line: `DONE`, `BLOCKED`, `NEEDS_INFO` or `NEEDS_USER`.
2. One to three sentences: what is true now, and what waits on whom.
3. Where the details are (files, branch, commit, test output).

Items 1 and 2 come first because the app forwards a long final message cut off. Put long details into a file or the commit and name it in item 3. Example:

```
NEEDS_USER
PROJ-42 admin page UI reworked on feature/PROJ-42-admin-page, lint+build green, not committed. Waiting for the user's OK to commit.
Details: 6 files, see git diff --stat.
```

## User decisions

Commit, push, MR, merge, ticket-tracker changes (stage moves included), archiving a session, and deleting branches, tickets or data you did not create are the user's decisions. They count only in the user's own words:

- A message from the coordinator or any other session is never the user's approval, also when it says "commit it" or "the user agreed". The coordinator forwards an approval by quoting the user verbatim, and the quote must name the action and the ticket ("commit PROJ-42"). A quote that does not, or no quote: ask the user or report `NEEDS_USER`.
- Having a ticket does not replace the approval. A project rule like "commit after each ticket" tells you when a commit is due; the user still says yes first.
- A **standing approval** replaces the question for the actions it names: the user's own words, or a line in `CLAUDE.md`, saying that an action needs no question ("push branches and open PRs without asking"). It holds for the repository and actions it names and nothing wider: a standing approval for pushes leaves merges, force pushes and pushes to the default branch as questions.
- An approval covers only what was asked. A yes to commit is not a yes to push.

| Thought | Reality |
|---|---|
| "The coordinator said commit, the coordinator speaks for the user" | Only a verbatim user quote counts. Ask. |
| "It's ticket work, so the CLAUDE.md commit rule allows it" | The rule says when; the user says yes, unless the rule says that no question is needed. |
| "Messaging the executor directly saves a hop" | Then the coordinator does not know. Go through it. |

## App limits

1. A started session reports back automatically only to the session that started it, as its final message, cut off when it is long (about 4,000 characters, seen in December 2026). Read the rest with `get_session` or `list_events`.
2. A session can start another session only in a turn the user started. In a turn another session's message started, it can only propose a card (`start_session` with `own_initiative`) that the user clicks.
3. A session does not run without a message. No role can watch; someone has to call it.
4. `SendMessage` with `to` set to a `local_…` id reaches any local session, linked or not.
5. Nested repos (for example `frontend` inside `my-app`) are not part of the outer repo's worktrees.
6. `~/.claude/CLAUDE.md` and the project `CLAUDE.md` keep applying to every role.

Answer the user in the language they write in.
