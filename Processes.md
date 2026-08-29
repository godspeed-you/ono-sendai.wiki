# Processes

The family that will sell you on the whole idea. `get process` produces
`stream<ono.process/1>` from procfs — no parsing of anyone's `ps` output, ever.

| Command | Status | Notes |
|---|---|---|
| `get process` | works | enumerate or resolve |
| `watch process` | works | live stream of events |
| `stop process` | works | graceful, SIGTERM semantics |
| `kill process` | works | explicit signal, SIGKILL by default |
| `trace process` | works | the relationship graph |
| `get job` | works | the session's jobs as `ono.job/1` records |
| `inspect process` | works | the dedicated detail view, `ono.process-detail/1` |
| `enter process` | works | the object context |
| `set process` | works | `--priority`, via `setpriority(2)` |
| `send signal` | works | the pipeline spelling of a signal |

## Getting them

```text
local://~ > get process
local://~ > get process 4419
local://~ > get process | where name == "postgres"
local://~ > get process | where name ~= /postgres|redis/
local://~ > get process | where user.name == "root" | count
local://~ > get process | sort memory desc | take 10 | select pid name memory
```

`get process` accepts `--user <ref>`, `--group <ref>` and `--tree`, and all three are honoured:

```text
local://~ > get process --user root | count
VALUE
155
local://~ > get process | count
VALUE
380
```

`--tree` streams the *roots* rather than the whole table, and each root carries its descendants
under `children`:

```text
local://~ > get process --tree | take 1 | to json
[{"children":[{"children":[],"command":["/usr/lib/systemd/systemd-journald"], …
```

At a terminal the tree still renders as a table of the roots' columns — a tree renderer for
`--tree` is on the project's board, not in this build. `trace process` is the tree view that
draws branches today.

### The CPU column names the window it is a share over

```text
local://~ > get process | take 1 | select name cpu cpu_window | to json
[{"name":"systemd","cpu":3.1010720034379844,"cpu_window":"191833340000000ns"}]
```

A CPU share is a rate, and one procfs read cannot produce an *instantaneous* one. Rather than
inventing a number or answering `null` (which is what v0.3 did), the provider gives you the
share over the process's whole lifetime and says, in `cpu_window`, exactly how long that is.

The consequence to keep in mind: a process that is hammering the machine right now but has been
idle since Tuesday scores low. For a rate over the last few seconds, two samples exist inside
`watch`:

```text
local://~ > watch process --every 2s | where kind == "changed" | where process.cpu > 10 | take 5
```

Everything else — memory, state, threads, command line, start time — is there on the first
read.

## Looking closely

```text
local://~ > get process | where pid == 1 | inspect
```

Fields, types, whether each value is known, and provenance down to the `/proc` path that was
read. Fields you are not allowed to see come back as errors rather than as blanks:

```text
"cwd": {"error": {"code": "io.permission_denied", "message": "/proc/1/cwd: Permission denied"}}
```

`inspect process <pid>` is the dedicated variant, and it answers a different record —
`ono.process-detail/1`, with the parent, the cgroup, open files and sockets on top of the
ordinary fields:

```text
local://~ > inspect process 1
pid        1
name       systemd
parent     null
user       ono.user/1 {uid: 0}
cpu        3.1005985968547414
memory     11.60 MiB
started    2026-08-27 15:37:16 +02:00
service    null
cgroup     /init.scope
open_files io.permission_denied: /proc/1/fd: Permission denied (os error 13)
sockets    io.permission_denied: /proc/1/fd: Permission denied (os error 13)
```

The object may also arrive through the pipeline — `get process 1 | inspect process` — and a
pid nothing answers to is `io.not_found` (E0301) with exit status 1. The generic `inspect` is
still the one that shows provenance field by field.

## Stopping and killing

```text
stop process 4419                                   # SIGTERM semantics
kill process 4419                                   # SIGKILL by default
kill process 4419 --signal SIGHUP
get process | where name == "sleep" | stop process   # from the pipeline
get process | where name == "sleep" | send signal SIGHUP   # the signal is the selector
```

`send signal` is the pipeline spelling: `kill process` names a process and takes the signal as
an option, `send signal` names the signal and takes the processes from the pipeline. The child
dies of exactly that signal — a `sleep` sent `SIGTERM` exits 143.

| | `stop process` | `kill process` |
|---|---|---|
| Selector | `pid` | `pid` |
| Options | `--timeout <duration>`, `--confirm` | `--signal <string>` (default `SIGKILL`) |
| Input | `null \| stream<ono.process/1>` | same |
| Output | `stream<ono.action-result/1>` | same |

The two verbs exist separately so that "ask politely" and "use force" cannot be confused for one
another at a glance. `--confirm` is how a bulk stop says yes non-interactively; without it a
selection over the bulk threshold fails with `safety.confirmation_required` rather than waiting
for a TTY that a cron job does not have.

Both answer with one result per target:

```text
local://~ > get process 1 | stop process
TARGET                               OPERATION         STATUS  CHANGED  DURATION
ono.process/1[1, 2026-08-27T13:3...  ono.process.stop  failed  false       826us
```

That row is data. Pipe it:

```text
get process | where name == "worker" | stop process | where status == failed | count
get process 1 | stop process | select error | to json      # the structured refusal
```

**A `failed` row makes the exit status 1.** `ono -c 'stop process 4000000'` answers one failed
row (`io.not_found`, "the process is gone") and exits 1; a script can rely on the status and
still read the rows. Since v0.4 a dotted path reaches into the error, so
`select error.code | to json` gives you `[{"code":"Ono-Sendai-E0301"}]` rather than the whole
error under that key.

## Priority

```text
local://~ > get process 2602442 | set process --priority 10
TARGET                               OPERATION        STATUS   CHANGED  DURATION
ono.process/1[2602442, 2026-08-2...  ono.process.set  success  true        753us

local://~ > get process 2602442 | set process --priority -5
TARGET                                OPERATION        STATUS  CHANGED  DURATION
ono.process/1[2602442, 2026-08-27...  ono.process.set  failed  false       781us
```

`set process --priority <int>` is `setpriority(2)`: niceness from -20 to 19. Lowering the
priority of your own process succeeds and `/proc/<pid>/stat` shows the new niceness; raising it
needs `CAP_SYS_NICE`, and an ordinary user gets one failed row with `io.permission_denied` and
exit status 1. The privileged success path is not part of the acceptance suite.

## Watching

```text
watch process                       # live table, updates in place, Ctrl-C to stop
watch process --every 5s
watch process 4419                  # one process
watch process &                     # park it as a job — `get job` lists it as kind native
watch process --every 1s | to json  # a stream of event values
```

Events carry `kind` (`snapshot`, `added`, `changed`, `removed`), `at`, the `process` itself, and
for a change the list of fields that moved. Every process event says `source: poll`, because
there is no kernel notification for the process table to subscribe to — and a cost you cannot
see is a cost you cannot budget for. The default interval is 2 seconds. (`watch file`,
`watch interface` and `watch route` do say `subscription`; the field exists so you never have to
guess which you got.)

Rows update in place because identity is `(pid, started)`. A recycled pid is a *new* row, not
the old one behaving oddly. Full details in [Live Watching](Live-Watching).

## Tracing

```text
local://~ > trace process 1
process/1 systemd
+-- child -> process/401 systemd-journal
|   +-- parent -> process/1 systemd (already shown)
+-- child -> process/1177 avahi-daemon
|   +-- child -> process/1250 avahi-daemon
```

Parents, children, open files, sockets, cgroup, service — assembled from `/proc/<pid>/fd`, the
socket inode table and friends. Options `--depth <int>` and `--relations <list>` narrow it.
Cycles are marked `(already shown)` rather than looping.

`trace process 1 | view tree` gives you the same graph with arrow keys. More in
[Trace and the Graph](Trace-and-the-Graph).

## Jobs

`get job` answers the session's jobs as `ono.job/1` records — backgrounded external pipelines
and detached native ones alike:

```text
local://~ > sleep 5 &
[%1]
local://~ > get job
ID  STATE    KIND      COMMAND           STARTED
 1  running  external  /usr/bin/sleep 5  2026-08-27 18:38:26 +02:00

local://~ > watch process --every 200ms &
[%2]
local://~ > get job | select id kind state command
ID  KIND      STATE    COMMAND
1   external  running  /usr/bin/sleep 5
2   native    running  watch process --every 200ms
```

Each record carries `id`, `kind`, `state`, `command`, `started`, `pids`, `process_group`,
`exit_status` and `current`; `get job 1` resolves one by its number. The shell's own job control
— `jobs`, `fg`, `bg`, `&`, `kill %N` — is the same table under its Unix names. See
[Running Unix Programs](Running-Unix-Programs).

## Standing inside a process

```text
local://~ > enter process 1
local://process/1 > get process | select pid name
PID  NAME
1    systemd
local://process/1 > inspect process | select pid | to json
[{"pid":1}]
local://process/1 > get context
DEPTH  KIND    TARGET   IDENTITY  SELECTOR
0      local   null     null      null
1      object  process  1         --process 1
```

Inside the frame `get process`, `inspect process` and `trace process` need no selector. See
[Context and Navigation](Context-and-Navigation).

## Recipes

```text
# the ten biggest memory users
get process | sort memory desc | take 10 | select pid name memory {user: user.name}

# total resident memory of everything
get process | each memory | reduce ($acc + @) --initial 0B

# what state is this machine in
get process | group state

# everything a user is running
get process | where user.name == "postgres" | select pid name memory

# stop a fleet of workers and see what refused
get process | where name == "worker" | stop process | where status == failed
```

## A process as a place

```text
local://~ > jump process/1
systemd / PC12-Ubuntu   local/process/systemd

 exits
   children       43
   cgroup         1
   user           1
   parent         0
   namespaces     permission denied — /proc/1/ns/pid: Permission denied (os error 13)
   sockets        permission denied — /proc/1/fd: Permission denied (os error 13)
   endpoints      unsupported — no provider answers for the `endpoints` of a Process
   container      0
   files          permission denied — /proc/1/fd: Permission denied (os error 13)
```

Three separate facts on that screen: `parent 0`, `namespaces permission denied` and
`endpoints unsupported` mean different things, and none of them is rendered as an empty list.

Identity here is a **lifetime descriptor**, not a pid — so a process that exits leaves a
tombstone, and the process that inherits its pid is a different place. `follow parent`,
`follow children`, `follow socket :443`. See [Spatial Navigation](Spatial-Navigation).

---

Next: [Files](Files), or [Trace and the Graph](Trace-and-the-Graph).
