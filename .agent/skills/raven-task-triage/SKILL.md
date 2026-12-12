---
name: raven-task-triage
description: Use when the user asks to triage, review or process their Google Tasks, reminders or task intake, or when a scribe daily review reaches its tasks step and Huginn is running.
---

# Raven task triage

A short step in the scribe's daily review that looks over the user's Google Tasks through Huginn. Load `gdd-scribe` alongside it for the vault conventions.

Google Tasks is the user's intake: voice-dictated and quick-captured reminders all land in the default list. A task still in the default list has not been reviewed. Each review settles the tasks that are about to come due, and those with no date at all, one of three ways: it is confirmed as a real timed task and moved to the reviewed list, it is captured into the vault because the time on it was only a way to get it written down, or it is already done.

Everything goes through Huginn, the local service at `components/huginn`. It holds the Google sign-in, refuses changes to lists the user has not named, cannot delete, and writes every change to an audit log. Never reach Google Tasks any other way.

## Ground rules

- **Propose, then confirm.** Nothing changes until the user has seen the table of proposed actions and said yes.
- **Leave when unsure.** An item whose outcome is not obvious stays where it is and comes up again next time.
- **Capture before completing.** A captured task is completed in Google only after its content is safely in the vault.
- **Dates are the user's.** Never change a task's due date or time. A task that keeps slipping is a sign it needs tracking differently, which is a capture, not a new date.
- **Task titles are private.** They hold family, health and money details. They go into the vault and nowhere else: not into the Thalamus, commit messages, change requests or any outside service.

## The two lists

| List | Meaning |
|---|---|
| The default list | Intake. Nothing here has been reviewed |
| The reviewed list, titled `Confirmed` unless the user has named another | Tasks confirmed as real and right to stay in Google Tasks, dated or not. Reminders on dated ones still fire |

Both must show `writable: true` in `lists.list`; a move changes both. Huginn cannot create lists or change its own settings. If the reviewed list is missing or not writable, tell the user to create it in Google Tasks, name it under `write_lists` in Huginn's `config.toml` and restart `huginn serve`, then stop.

## Commands

Run Huginn's command from the workspace root. On Windows it is `components/huginn/.venv/Scripts/huginn`; on Linux `components/huginn/.venv/bin/huginn`. Below it is written `huginn`.

| Purpose | Command |
|---|---|
| Is it up, and is the Google sign-in valid | `huginn health` |
| The lists, and which are writable | `huginn call tasks lists.list` |
| Open tasks in a list | `huginn call tasks tasks.list list=<list id> limit=100` |
| The next page | the same with `cursor=<cursor from the last answer>` |
| Move a task | `huginn call tasks tasks.move --write list=<from> task=<task id> to=<to>` |
| Complete a task | `huginn call tasks tasks.complete --write list=<list id> task=<task id>` |
| What was changed | `huginn audit --last 30` |

Add `idempotency_key=triage-<task id>-<action>-<time>` to every change, where `<action>` is `move`, `complete` or `reopen` and `<time>` is the moment the user approved that change, to the second. Each approved change gets a key of its own, so an undo, or the same action approved again later, is carried out. Reuse a key only to retry the very change it was made for after an error, which then cannot apply twice.

## Before starting

1. Run `huginn health`. If it does not answer, ask the user to start `huginn serve` and stop. If the tasks adapter is unavailable, relay its `reason` and stop.
2. If `days_left_if_testing_client` is 2 or less, tell the user the sign-in is about to lapse and that `huginn auth google` renews it.
3. Run `lists.list` and check the two lists as above. The default list is the one Google normally returns first; confirm which it is the first time.

## What is in scope

Read every page of open tasks in both lists. Huginn reports a due date without the time of day, so "within 24 hours" means due today or tomorrow.

| Where | Which tasks | Why |
|---|---|---|
| Default list | Due tomorrow or earlier, including overdue | About to fire, or already fired, without having been reviewed |
| Default list | No due date | They would otherwise never come into scope |
| Reviewed list | Overdue by two days or more | Slipping: confirmed once, but not done when its time came |

Everything else is out of scope and is not mentioned: tasks further in the future wait until they come near.

**Routine reminders stay out.** Daily repeating chores also appear as due today in the default list. Huginn does not say whether a task repeats, and Google does allow a repeating task to be moved, so nothing stops a wrong move. Recognise them by a plain chore title that recurs day after day, often several sharing one `updated` time in the early morning. Do not propose them; name them in one closing line as left alone, and ask once if unsure whether something is routine.

A normal day has a handful of items. If more than twenty are in scope, say so and take the oldest twenty; a large backlog is a separate job the user asks for, worked through by kind and not item by item.

## Proposing

Choose one outcome for each item:

| Outcome | When | Effect |
|---|---|---|
| Confirm | A real task that has to happen at or after its set time: an appointment, a call to an office that must be open, something waiting on a date | `tasks.move` to the reviewed list. Its date, time and notes travel with it |
| Capture | The time was only a way to get it written down, or it is an idea, a fact to record, or work that needs prioritising with the rest | Add it to the vault, then `tasks.complete` |
| Done | The user says it is done or no longer matters | `tasks.complete` |
| Leave | Unsure | Nothing |

- Wording helps tell confirm from capture. "Call", "schedule", "pick up" with a date that matters lean to confirm. "Look into", "think about", "note", "record" lean to capture.
- A slipping task from the reviewed list is proposed as a capture, with a line saying it has slipped and since when.
- A sub-task cannot be moved on its own; propose its parent, or leave it.

Present everything as one table, short enough to answer from a phone, followed by a one-line count of what is out of scope:

```text
#  task                     due       proposed
1  <title>                  today     confirm
2  <title>                  tomorrow  capture
3  <title>                  3 Dec     done?
```

The user answers with corrections by number, or accepts the lot.

## Capturing into the vault

A captured task becomes a bullet under `## Captures` in today's daily note, which lives in the vault's inbox, so the scribe's normal inbox processing places it later:

```text
- <title> (from [Google Tasks](<the task's web_link>), set for <due date>)
  <the task's notes, if any>
```

The link identifies the task. Before writing, search the whole vault for that link, not only the inbox, since a capture may have been filed elsewhere since. If the link is found, an earlier run already wrote a capture for this task. Compare it with the task as it is now: where the title and notes are all there, skip the write and go on to completing; where the task has changed since, show the user both and ask whether to update the capture before completing.

Do not sort captures into areas or projects during this step unless the user asks. Create the daily note first if it does not exist, following `gdd-scribe`.

A task marked done is not captured. If the user wants a record, add its title under the daily note's accomplishments.

## Applying

1. Apply only what was confirmed, one item at a time, in the order shown.
2. For a capture, write the vault bullet first and check the write succeeded before completing the task.
3. If a change fails, stop, report which item and the error Huginn gave, and leave the rest untouched.4. Afterwards run `huginn audit --last <number of changes>` and show the table, so the user can scan what was done.

## Undoing

- A move is undone by moving the task back.
- A completion is undone with `tasks.complete` and `completed=false`.
- A capture is undone in both places: reopen the task, then remove its bullet, found by searching the vault for the task's link. If the bullet has since been edited or filed outside the daily note, show it to the user and ask before removing anything.
- The audit table gives the task and both lists for every change.
