# Huginn — a local interface for agents to personal content: design

**Status:** Phase 1 (core and read-only mail) is implemented in [SiliconSaga/huginn](https://github.com/SiliconSaga/huginn); later phases are design only.
**Date:** 2026-11-27
**Owner:** Rasmus Praestholm
**Arc:** `pkm-life-organization` on the Dionysus thalamus
**Related:** the [Muninn design](2026-11-27-muninn-design.md) (the Thunderbird extension behind the mail adapter) · the [Knarr design](2026-04-02-knarr-design.md) (chat, social content and notifying the user) · [naust](https://github.com/SiliconSaga/naust) (the scheduled-run pattern the first callers follow)

## The outcome

Any agent, script or person on the user's machine reaches the user's personal content (mail, tasks, later calendar and more) through one small local service. The caller needs no credentials for the sources behind it and no knowledge of how each one is reached, and is not tied to one AI vendor: the interface is plain HTTP and JSON.

Huginn runs on its own, started at login or by hand the way a naust watch is. Each kind of content sits behind an **adapter**. Adapters differ in how they reach their source; callers see one interface, one pair of tokens and one audit log.

Huginn contains no AI and does nothing on its own initiative. A long-running agent or a scheduled job calls it or polls it.

## Vocabulary

| Term | Meaning |
|---|---|
| **Huginn** | Old Norse, *thought*; one of Odin's two ravens. The local service. It shares its name with an unrelated automation project. |
| **Adapter** | The part of Huginn that reaches one source. Each has its own operations, its own narrow access and its own fixed rules. |
| **Muninn** | The Thunderbird extension the mail adapter talks to. A separate component with its own design. |
| **Relay** | A tiny program shipped with Huginn that Thunderbird starts on Muninn's behalf. It passes messages between Muninn and the running Huginn and does nothing else. |
| **Read token, write token** | Two bearer tokens. The read token can only list, search and read. The write token can also make the changes each adapter allows. |

## Adapters

| Adapter | Source | Reached through | Can change | Never | Phase |
|---|---|---|---|---|---|
| **Mail** | Every account Thunderbird syncs | Muninn, over the relay | Folder, tags, read and flagged state; save drafts | Send, delete, move to Trash or Junk | 1–3 |
| **Tasks** | Google Tasks | Google's Tasks API with a tasks-only permission | Create, edit and complete tasks | Delete tasks or lists | 2 |
| **Calendar** | Google Calendar | Google's Calendar API, read-only at first | Nothing at first | Edit or delete the user's events | Later |
| **Knarr** | The user's Matrix rooms and bridged chats | Knarr's HTTP entry point | Send a notification to the user | Post anywhere else | Later |

The first two are designed here. The last two are sketched under *Later adapters* so the interface is shaped with them in mind.

## Shape

```text
 long-running agent ─┐
 scheduled job ──────┼─▶ HTTP 127.0.0.1 ─▶ ┌──────────── Huginn ────────────┐
 huginn CLI ─────────┘    bearer token     │ auth ▶ rules ▶ adapter         │
                                           │           └▶ audit log         │
                                           │  mail adapter ◀─ relay ◀─ Muninn (in Thunderbird) ─▶ IMAP
                                           │  tasks adapter ─▶ Google Tasks API
                                           └────────────────────────────────┘
```

### How the mail adapter meets Muninn

A Thunderbird extension cannot be reached from outside; it has to open the connection itself. Muninn does that through native messaging: when Thunderbird starts, Muninn asks for its registered native program, and Thunderbird launches the relay. The relay connects to the running Huginn over a local socket and passes messages both ways.

- Everything on the Thunderbird side is Muninn. The relay is a pipe with no logic, and exists only because native messaging is the one channel an extension can open without a network permission.
- Huginn does not depend on Thunderbird. With Thunderbird closed, the mail adapter reports `adapter_unavailable` and the other adapters work as usual.
- Start order does not matter. If Huginn is not running when Thunderbird starts, the relay exits at once and Muninn tries again at least once a minute for as long as Thunderbird is open, and every 15 seconds for the first few minutes while Thunderbird keeps Muninn's background script loaded. The same retry reconnects after Huginn restarts.
- The relay socket is protected on its own; the HTTP tokens do not cover it. The relay and Huginn prove themselves to each other with a secret, kept in a file only the user's account can read, before any request passes. That check is what keeps other accounts on the machine out, on both platforms.
  - On Linux the socket file also sits in a directory only the user can enter.
  - On Windows the access list of the pipe is not relied on: the standard library creates the pipe with Windows' default list, which lets any account open it. Huginn therefore runs the secret check for each newcomer on a thread of its own with a time limit of a few seconds. An account without the secret is dropped, and cannot hold up the real relay by connecting and staying silent.
- The secret check does not tell Huginn or the relay apart from another program running as the user, which can read the same secret; as with the HTTP tokens, the defence against that is the narrow access each adapter has. This holds whichever socket type is chosen.

The alternative considered: Muninn connects straight to Huginn over a local WebSocket. It needs no relay and no registration, but it gives a mail-reading extension a network permission, which the Muninn design is built to avoid.

## The HTTP interface

Endpoints are grouped by adapter under a version prefix, for example `POST /v1/mail/messages/search` and `POST /v1/tasks/tasks/create`. Request and answer bodies are JSON. A few fixed rules:

- **Authentication** is a bearer token on every request.
- **Errors** carry a stable `code` (`bad_request`, `unauthenticated`, `denied`, `not_found`, `ambiguous`, `adapter_unavailable`, `source_error`, `timeout`, `too_large`) and a readable `message`.
- **Paging** is by an opaque cursor.
- **Polling.** What "new since last time" means depends on the adapter, and each says which it offers. Tasks accepts `updated_since` and reports every task changed after that moment, because Google records a change time. Mail has no such record in Thunderbird, so the mail adapter keeps its own; see *The mail adapter*.
- **Dry run.** Every changing endpoint accepts `dry_run: true` and returns what would be done.
- **Idempotency.** Changing requests may carry an `idempotency_key`; a repeat with the same key inside a day returns the first result and does nothing more.
- **`GET /v1/health`** lists each adapter, whether it is available, and its version details.

Content from every adapter is returned as data in fields of its own. Message bodies, task titles and notes, and event descriptions can all contain text written to steer an agent, and Huginn's behaviour never depends on them.

## The mail adapter

Its operations are the ones in the Muninn design, passed through unchanged. Muninn's permission list is the hard limit, and Muninn itself refuses moves into Trash or Junk. On connecting, the adapter asks Muninn for its granted permissions and refuses to serve mail if the list contains a send or delete permission.

There is no archive operation: archiving is a move to a folder the caller names.

**Naming a message.** Thunderbird's own message ids are short-lived: they change when a message moves and do not survive a restart. Callers therefore identify a message by its account and its `Message-ID` header, which travels with the message. The adapter looks that pair up at the moment of each request and returns every copy it finds with its folder, since a copied message, or one seen under several Gmail labels, exists in more than one place. Thunderbird's ids never leave the adapter.

- **Changing one copy.** A request that changes a message (move, copy, tag, flag) may also name the folder of the copy it means. The request goes through only when it matches exactly one copy. If several match, whether across folders with no folder named or inside the named folder, it is refused as `ambiguous` and nothing is changed.
- **Mail without a `Message-ID`.** The header is optional in the mail standard, though rare to be missing. Such a message appears in search results and the arrival journal with its headers and a `no_message_id` mark, and it cannot be fetched or changed through Huginn. The user handles it in Thunderbird.

**Noticing new mail.** Muninn passes Thunderbird's new-mail event to Huginn as each message arrives, and the adapter appends it to a small arrival journal with a running number. A caller asks for journal entries after the last number it saw, which is exact and does not depend on dates.

- The journal can have gaps: mail that arrived while Huginn was down or the relay was disconnected was never reported. The adapter records a gap marker each time Muninn reconnects.
- A caller that sees a gap marker catches up with two searches and drops what it has already seen, matching on account and `Message-ID` together so the same mail delivered to two accounts counts twice. The first is by date over a window wider than the gap. The date Thunderbird searches on is the sent date in the message, not the arrival time, so the second is a search for unread mail in the watched folders with no date range, which finds mail that arrived in the gap carrying an older date.
- Mail with no `Message-ID` cannot be matched this way, so catch-up returns every such message it finds and a caller may see one twice.
- One case is not recovered: mail that arrived in the gap with a sent date before the window and that the user has already read. The user has seen it, so the cost is that no caller acts on it.
- Changes to mail already seen (a tag, a move, a read flag) are not journalled. A caller that cares looks the message up again by its `Message-ID`.
- To confirm during implementation: which folders the new-mail event covers, and whether it fires for mail fetched when Thunderbird starts.

## The tasks adapter

Google Tasks is where the user's voice-dictated reminders land, in the default list.

| Op | Does | Notes |
|---|---|---|
| `lists.list` | The user's task lists | |
| `tasks.list` | Tasks in one list | Filter by open or completed, and by `updated_since` |
| `tasks.get` | One task | Title, notes, due date, status, parent, links |
| `tasks.create` | A new task in a named list | Returns the task id |
| `tasks.update` | Title, notes, due date | |
| `tasks.complete` | Mark done, or reopen | |

- **No delete.** The adapter has no operation that deletes a task or a list, although Google's permission would allow it. Completed tasks stay in Google's own history.
- **Due dates are dates.** Google's interface does not expose a time of day.
- **No knowledge of the caller's world.** How a task relates to a note in a vault, or which line it came from, is the caller's business. The adapter returns stable ids so a caller can keep that binding.
- **Access.** Huginn signs in as the user once, through a browser, with a permission limited to Tasks, and keeps the resulting token in a file only the user's account can read. It uses its own Google client registration; it does not borrow one from another application.

## Access rules, kept light

A small configuration file says which adapters are on, which mail accounts and task lists the write token may change, and nothing more:

```toml
[adapters.mail]
write_accounts = ["personal"]

[adapters.tasks]
write_lists = ["Agent test"]
```

The file is TOML because Python reads it without an added dependency.

- The read token may read everything an enabled adapter offers. The write token may also change what the file lists. Anything not listed is denied.
- Each adapter's "never" column above is fixed in code and cannot be configured away.
- That is the whole model for now. Richer policy (per-caller rules, limits, conditions) is deliberately absent: a general policy engine is the likely long-term answer, and a home-grown rule language would only have to be replaced.

## Tokens and secrets

- The two bearer tokens are generated at install and stored in files readable only by the user's account. They are never logged.
- They separate roles and guard against accidents. Any process running as the user can read them, so they are not a defence against malware already running as that user. The defences there are the narrow access each adapter has: Muninn's permission list for mail, a tasks-only permission for tasks.
- Huginn holds credentials only for the adapters that reach a source directly, such as the Google Tasks token. It never holds or reads mail credentials or the Thunderbird profile.

## Audit log

One JSON line per changing request and per denied request: time, token name, adapter, operation, the ids touched, the target, the result. Titles, subjects and bodies are not logged. A caller can quote its own lines in its report, which is how the user sees what was done without opening the log.

## Later adapters

- **Calendar.** Read-only to begin with: list calendars and upcoming events. The use in mind is one place that reminds the user, replacing separate reminder pop-ups on each computer that do not agree on what has been dismissed. A caller reads upcoming events from Huginn and sends reminders through Knarr to the user's Matrix room, where dismissing one dismisses it everywhere. Writing comes later and only to a calendar the adapter created itself, which Google offers a narrow permission for; whether that permission is enforced as its name suggests is to be confirmed.
- **Knarr.** A way for a caller to notify the user through the same interface it already uses, by passing the request to Knarr's HTTP entry point. Knarr stays the user of chat content and delivery; this adapter is a client of it and holds no chat credentials.
- **Contacts** could follow the tasks pattern.

Thunderbird is not the route for calendar and tasks: an extension cannot use the Google sign-ins Thunderbird holds, and Thunderbird has no stable extension interface for either. The Muninn design tracks the upstream work that could change this.

## Running it

- `huginn serve` runs the service in the foreground. Starting it at login is a per-machine choice; the relay never starts it.
- `huginn install` writes the relay's native-messaging registration for the current user and generates the tokens; `huginn uninstall` removes them. Neither needs administrator rights. Thunderbird reads the registration from the places Firefox does: a value under `HKCU\Software\Mozilla\NativeMessagingHosts` on Windows, a file in `~/.mozilla/native-messaging-hosts` on Linux. This is read from Mozilla's code, not from Thunderbird's documentation, and is to be confirmed hands-on.
- `huginn auth google` runs the one-time browser sign-in for the tasks adapter.
- A small command-line client covers every endpoint, so a shell script or a person can call it without writing HTTP.

## Implementation choices

- **Repository and licence:** its own repository, separate from Muninn's, under the Apache 2.0 licence.
- **Language:** Python. The core and the mail adapter use the standard library only; the tasks adapter may use Google's sign-in library if doing the sign-in by hand proves fragile.
- **Adapters are modules** with a common small interface (operations, health, fixed rules), so adding one does not touch the others.
- **Platforms:** Windows 10 first, where the first testing happens without containers; Linux next, for a homelab virtual machine that will host Thunderbird, Huginn and the callers.

## Testing

- Unit tests cover the access rules, idempotency, the relay framing and each adapter's fixed rules.
- The mail adapter is tested against a fake Muninn that speaks the same protocol from canned answers; the tasks adapter against a fake Google endpoint.
- Hands-on checks use a dedicated test mail account and a dedicated test task list before any real account or list is made writable.

## Phases

1. **Core and read-only mail.** The service, tokens, health, the relay, the command-line client, and mail reading with Muninn's first phase.
2. **Tasks.** The tasks adapter in full, with the audit log, dry run and the write token. This comes before mail filing because it is independent of Thunderbird and empties the user's largest backlog.
3. **Mail filing and drafts,** following Muninn's phases.
4. **Calendar read, then the Knarr adapter,** once Knarr's HTTP entry point exists.

## Open questions

1. **A private pipe on Windows.** The relay socket is a named pipe on Windows and a Unix socket on Linux, both through Python's standard connection module. Giving the Windows pipe an access list of its own, so that other accounts cannot open it at all, needs Windows calls the standard library does not offer. It is left out while the time-limited secret check covers the same ground.
2. **Google sign-in lifetime.** A Google client left in testing status loses its authorization every seven days. A weekly browser confirmation is acceptable to start with; `health` reports the days left so a caller can remind the user. A longer-lived arrangement is looked at only if that becomes a nuisance.
3. **Per-caller tokens.** Two role tokens to start; a token per job would make the audit log name the job.
4. **Policy engine.** Which engine to adopt when the light rules stop being enough, and whether it sits inside Huginn or in front of it.
