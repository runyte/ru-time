# ru-time

A workspace task list and time tracker for [Runyte](https://github.com/runyte/runyte).
Python 3.10 or newer, standard library only. No pip install, service account,
network connection, or background daemon is needed. Supports Linux and macOS.

```text
Status           Time    Task
todo         00:00:00    Write release notes
in progress  01:24:36 >  Implement authentication
done         00:42:18    Fix startup crash
```

The native task buffer supports ordinary navigation, selection, search, copying,
and splits. Status and time have aligned widths; task titles retain their full
text and can use Runyte's ordinary soft wrapping. Hours can exceed 99.
`>` identifies the running task; `!` identifies an interrupted interval needing
review. Task order stays stable when status or elapsed time changes.

## Install

Use Runyte **>=0.4.0, <0.7.0** with the stable `runyte-1` application
protocol. Runyte 0.4 changes editor launch modes; this plugin initializes its
test workspace separately and starts the editor with `--ide` or `--mux`.
Regenerate plugin configuration and restart any existing persistent host when
upgrading from the 0.3 line.

When upgrading to Runyte 0.6, regenerate the plugin configuration so its
`runyte` range admits 0.6, and restart the persistent host as described below.

The supported range is authored in `ru_time/compatibility.py`. The separately
recorded SDK source revision in [VENDOR.md](VENDOR.md) identifies the vendored
client bytes; it does not set the minimum host release. Compatible host updates
do not require replacing the client.
```sh
git clone https://github.com/runyte/ru-time.git
cd ru-time
python3 time_plugin.py --print-config
```

The last command prints JSON, which is valid YAML, with this checkout's absolute
script path and the current interpreter. Add its plugin entry to the `plugins`
list in your Runyte configuration. Keep any other entries and settings.
The equivalent YAML is:

```yaml
plugins:
  - id: time
    enabled: true
    api: runyte-1
    runyte: ">=0.4.0, <0.7.0"
    executable: /absolute/path/to/python3
    args:
      - /absolute/path/to/ru-time/time_plugin.py
    capabilities: [views, interaction, activity, providers, documents, jobs]
    bindings:
      open: Space = =
      add: Space = a
      pause: Space = p
      delete: Space = d
      note: Space = n
```

Restart Runyte after changing configuration. An existing persistent session host
must be restarted too; `:plugin-restart time` reloads the script but keeps the
host's previously loaded configuration. A moved checkout requires regenerating
the configuration paths. The checkout is self-contained, including its Python
protocol client. It needs no Runyte source checkout beside it.

The grants cover native views, input, timer activity, and editable note documents
with host-owned open/save jobs.
The program accesses its local database directly as your user; Runyte plugins
are trusted programs, not sandboxed extensions.

## Keys and commands

Use these bindings in Normal or Select mode. `Space =` is a prefix and exposes
the available continuations through Runyte's native key hints.

| Key | Command | Behavior |
| --- | --- | --- |
| `Space = =` | `::time` | Open the retained task buffer in this pane |
| `Space = a` | `::time-add` | Prompt for a task title, from any document buffer |
| `Space = p` | `::time-pause` | Pause this workspace's running timer |
| `Space = d` | `::time-delete` | Confirm deletion of the selected task and its time |
| `Space = n` | `::time-note` | Add or edit the selected task’s note |
| Enter, over one task | `::time-toggle` | Start or pause that task |
| Tab, in the task buffer | Native action menu | New task, status changes, note, rename, delete, recovery, and timer toggle |

**Add task here** in the Tab menu opens the same prompt as `Space = a` and
`::time-add` and needs no selected row. It is registered as
`:plugin.time.new` without a short alias, so `::time-add` stays the one short
name for adding.
Status actions are `::time-todo`, `::time-in-progress`, and
`::time-done`. Rename and recovery are `::time-rename` and
`::time-recover`. Type `::` to browse plugin commands. These short names are
registered aliases;
full names such as `:plugin.time.open` and `:plugin.time.delete` remain valid.
The configured ID does not change the authored `::time` names. If another plugin
claims the same alias, Runyte disables that alias for all claimants and reports
their full commands in `:notifications`. Bindings are configurable and Runyte
refuses collisions instead of replacing existing keys. Normal bindings do not intercept
input being sent to an integrated terminal.

Move onto a task row before pressing Enter or invoking a row action. The column
header is not a task. Row actions require exactly one selected task; a selection
across multiple tasks is refused. Adding from another buffer saves the new task
without changing focus; open the list with `Space = =` to see it.

Starting a todo or done task marks it **in progress**. Starting a different task
atomically pauses the previous task and starts the new one. Pausing leaves status
in progress. Marking a task todo or done pauses its timer; manually marking it in
progress does not start timing. Time is the sum of all intervals for the task.

Only one timer runs per workspace database. Different workspaces have independent
lists and may run timers simultaneously. There is no cross-workspace accounting
or cloud synchronization in this version.

Deletion requires physical confirmation and removes the task and all its
intervals and saved note. Escape cancels. Task changes are durable database operations; Runyte's
text undo does not undo them. Export before deleting history you want to retain.

## Task notes

Task titles stay single-line. Select a task and press `Space = n`, run
`::time-note`, or choose **Add or edit this task’s note** from Tab. The note opens
in the current pane as an ordinary editable buffer with Markdown highlighting.
Use normal editing, undo, selections and `:write` (or `:w`) to save. Use
`:buffer-close` to close the note, then `::time` to return to the task list.
Reopening an already open note keeps its unsaved edits.

Clear every character and save to delete the note. Whitespace and blank lines
are content; they are not silently removed. Notes are stored in the SQLite task
database and included in exports. Each note supports up to 8 MiB of UTF-8 text
without NUL characters, with 16 MiB of saved notes per database.

Deleting a task also deletes its saved note. An already open buffer keeps its
text, but saving it cannot recreate the deleted task. Close or copy that buffer
as needed. After restarting the plugin, open a task note to register its document
provider again, then use `:reload` to reconnect any previously open note buffers.
Normal dirty-buffer and conflicting-save protections apply.

This version upgrades databases and exports to version 2. Version 1 databases
and exports are accepted; older ru-time versions cannot open the upgraded data.
Existing installations must add `providers`, `documents`, and `jobs` to the
plugin capabilities and `note: Space = n` to its bindings, then restart Runyte.
If you use an ID other than `time`, generate configuration with
`python3 time_plugin.py --plugin-id YOUR_ID --print-config` so note resources use
the same configured identity.

## Timer lifetime and recovery

Switching buffers, closing the task buffer, or detaching from a persistent session
keeps the timer running. A renewable activity lease protects normal workspace
shutdown and idle retirement. Pause with `Space = p` before quitting, or cancel
the activity through Runyte's plugin manager. Cancellation pauses the timer
before releasing protection. Forced host/plugin termination can interrupt it.

Elapsed time uses Python's monotonic clock. Changing the system clock does not
add or subtract running time. Sleep/suspend behavior follows the platform's
monotonic clock; automatic idle detection and suspend correction are not provided.
UTC timestamps label intervals and allow manual recovery.

While running, the plugin checkpoints to SQLite every 15 seconds. Commands save
immediately. A clean transport EOF pauses at shutdown. After a crash, force-stop,
or restart following termination, the last checkpoint is retained and marked
interrupted. Downtime is never silently added; up to 15 seconds since the last
checkpoint may need manual recovery (long IO stalls can extend that window).

Enter on an interrupted task, or choose **Recover** from Tab. Keep the last
checkpoint, or enter an exact end time with a timezone, such as
`2026-09-12T15:30:00Z`. An explicit end time recalculates that interval using its
UTC start. Recovery never resumes a timer automatically. Multiple imported
interrupted intervals are reviewed one at a time.

The visible counter refreshes once per second while running, and updates pause
while a plugin prompt is open. Hidden timers still accumulate and checkpoint;
paused tasks need no periodic polling. Live refresh follows panes in which the
list was opened with `Space = =`. If you create a new split and hide all previously
observed panes, run `Space = =` in the new pane to enable its live refresh.
Elapsed-time accounting is unaffected.

## Storage and moving machines

Each canonical workspace root maps to a separate SQLite file under
`$XDG_DATA_HOME/ru-time/`, defaulting to `~/.local/share/ru-time/`. The filename is
the SHA-256 of that root. Task data is not stored in the plugin checkout or in
disposable `.runyte/` state. A database has one process owner; a second editor
using the same database is refused instead of interfering with its timer.

Find a workspace's database without creating it:

```sh
python3 time_plugin.py --workspace /path/to/project --print-database
```

Pause and stop the plugin (`:plugin-stop time`) before exporting, importing, or
copying its database. JSON export/import carries task IDs, statuses, and full
interval history across machines and different workspace paths:

```sh
python3 time_plugin.py --workspace /old/project --export tasks.json
python3 time_plugin.py --workspace /new/project --import tasks.json
```

Exports require a new output filename; imports require an empty destination
database. Both refuse to overwrite existing work. Import validates the complete
document before committing any task. Imported running intervals require recovery.
The export format is versioned and human-readable.

Alternatively, copy a stopped database and give its absolute path to
`--database`. Generate the corresponding configuration with:

```sh
python3 time_plugin.py --database /path/to/tasks.sqlite3 --print-config
```

Using the same explicit database for multiple workspaces makes them share a list,
but only one plugin process can open it at a time. Use the default workspace
databases for concurrent editing. Do not use live SQLite files as a cloud sync
format or place them on a filesystem without reliable local locking.

The initial limits are 1,000 tasks, 512 Unicode characters per title, and 100,000
intervals per database. Export and archive an old database before reaching these
limits. Credentials and file contents are never needed by the plugin.

## Development

```sh
python3 -m unittest discover -s tests -v
```

The default suite uses only the standard library. It covers the storage and
controller, and drives the actual shipped process through its public JSON wire
protocol. All data is temporary. A real-editor test is opt-in:

```sh
RUNYTE_BIN=/absolute/path/to/runyte python3 -m unittest discover -s tests -p test_native.py -v
```

It launches an isolated terminal editor, exercises the configured Space prefix,
Enter, Tab status selection, pause, and deletion acceptance/cancellation, and
checks the persisted result. An optional development-only schema check uses
`jsonschema` when already installed:

```sh
RU_TIME_VALIDATE_SCHEMA=1 python3 -m unittest discover -s tests -p test_wire.py -v
```

CI runs the standard-library suite on Linux and macOS with Python 3.10 and 3.14.
Required native CI builds immutable host revisions from
[tests/runyte-hosts.json](tests/runyte-hosts.json), covering the oldest supported
host and newest retained compatible endpoint on both platforms. The retained
0.4.0 floor is an explicit candidate built from an immutable source pin; its
acceptance proves that source construction, not a published release. The newest
endpoint is a 0.6.0 candidate built from the immutable Runyte source pin
`d9a00db3e515c5766166837abdf838447f16b120`. This is candidate acceptance; after
0.6.0 is published, re-pin the newest endpoint to its exact release commit.
Native tests must execute; an unavailable binary or missing test is a failure.
Runyte's
required compatibility lane retains an immutable ru-time revision and client;
its moving-head lane is advisory. Runyte owns new-host regressions against that
baseline; ru-time owns plugin changes and inaccurate minimum-host declarations.
The schema fixture and protocol client are pinned together; see [VENDOR.md](VENDOR.md).

License: [MPL-2.0](LICENSE).
