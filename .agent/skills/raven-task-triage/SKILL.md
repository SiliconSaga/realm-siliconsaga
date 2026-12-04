---
name: raven-task-triage
description: Use when the user asks to triage, sort or process their Google Tasks inbox, their reminders or their task backlog, or when a scribe ceremony reaches the tasks step and Huginn is running.
---

# Raven task triage

A scribe ceremony that sorts the user's Google Tasks inbox through Huginn. Voice-dictated and quick-captured reminders all land in one list; this ceremony moves each to the list it belongs in, or captures it in the vault, and leaves live reminders alone. Load `gdd-scribe` alongside it for the vault conventions.

Everything goes through Huginn, the local service at `components/huginn`. It holds the Google sign-in, refuses changes to lists the user has not named, cannot delete, and writes every change to an audit log. Never reach Google Tasks any other way.

## Ground rules

- **Propose, then confirm.** Nothing changes until the user has seen the proposal for that item and said yes. A yes to one batch does not cover the next.
- **Leave when unsure.** An item whose home is not obvious stays in the inbox.
- **Capture before completing.** Complete a task only after its content is safely in a vault note, and only when the user chose that outcome.
- **Task titles are private.** They hold family, health and money details. They go into the vault and nowhere else: not into the Thalamus, commit messages, change requests or any outside service.
- **Small batches.** At most ten items a round. A backlog is worked down over many short rounds.

## Commands

Run Huginn's command from the workspace root. On Windows it is `components/huginn/.venv/Scripts/huginn`; on Linux `components/huginn/.venv/bin/huginn`. Below it is written `huginn`.

| Purpose | Command |
|---|---|
| Is it up, and is the Google sign-in valid | `huginn health` |
| The lists, and which are writable | `huginn call tasks lists.list` |
| Open tasks in a list | `huginn call tasks tasks.list list=<list id> limit=100` |
| The next page | the same with `cursor=<cursor from the last answer>` |
| Move a task | `huginn call tasks tasks.move --write list=<from> task=<task id> to=<to>` |
| Retitle or add notes | `huginn call tasks tasks.update --write list=<list id> task=<task id> title="..."` |
| Complete a task | `huginn call tasks tasks.complete --write list=<list id> task=<task id>` |
| What was changed | `huginn audit --last 30` |

Add `idempotency_key=triage-<date>-<task id>` to every change, so a retry after an error cannot apply it twice.

## Before starting

1. Run `huginn health`. If it does not answer, ask the user to start `huginn serve` and stop. If the tasks adapter is unavailable, relay its `reason` and stop.
2. If `days_left_if_testing_client` is 2 or less, tell the user the sign-in is about to lapse and that `huginn auth google` renews it.
3. Run `lists.list`. The inbox is the user's default list, which Google normally returns first; confirm which list it is the first time. The inbox and every destination must show `writable: true`; a move changes both lists.
4. If a list the user wants is missing, or is not writable, say so. Huginn cannot create lists or change its own settings: the user creates the list in Google Tasks and names it under `write_lists` in Huginn's `config.toml`, then restarts `huginn serve`.

## Reading the inbox

Read every page of open tasks before proposing anything, so the batch is chosen from the whole list. Then sort the items into three groups:

| Group | What is in it | What happens |
|---|---|---|
| Live | Due today or later, or changed in the last two days | Left alone. These are reminders doing their job |
| Stale | Due date passed more than two days ago | Triage these, oldest first |
| Undated | No due date | Triage after the stale ones |

Tell the user the counts for each group in one line before the first batch.

## Proposing

For each item in the batch choose one outcome:

| Outcome | When | Effect |
|---|---|---|
| Move | It is still something to do, and belongs with other tasks of its kind | `tasks.move` to that list. Its date, time and notes travel with it |
| Capture | It is a fact to record, an idea, or material for a project or area note | Add it to the vault note, then `tasks.complete` |
| Done | The user says it is already done or no longer matters | `tasks.complete` |
| Leave | Unsure, or the user wants it kept in view | Nothing |

- Match items to the destination lists that exist, and to the vault's areas and projects. Where several stale items share a kind that has no list, propose a new list once; do not invent one per item.
- A capture names the exact note and section it would go to. Follow `gdd-scribe` for where notes live; a dated fact with no better home goes under `## Captures` in today's daily note.
- A voice-dictated title that is garbled may be given a clearer one, as part of the proposal.
- Group near-duplicates and propose them together.

Present the batch as one numbered list, in plain words, short enough to answer from a phone:

```text
1. "<title>" (due <date>): move to <list>
2. "<title>" (due <date>): capture in <note>, then complete
3. "<title>" (no date): leave
```

The user answers with corrections by number, or accepts the lot.

## Applying

1. Apply only what was confirmed, one item at a time, in the order shown.
2. For a capture, write the vault note first and check the write succeeded before completing the task.
3. If a change fails, stop, report which item and the error Huginn gave, and leave the rest of the batch untouched. A repeating task cannot be moved between lists; treat that refusal as a leave and carry on.
4. Afterwards run `huginn audit --last <number of changes>` and show the table, so the user can scan what was done.
5. Give the remaining counts and offer another batch.

## Undoing

- A move is undone by moving the task back.
- A completion is undone with `tasks.complete` and `completed=false`.
- The audit table gives the task and both lists for every change.
