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
| `get job` | declared | no provider answers `job` in this build |
| `inspect process` | declared | use the generic `inspect` instead — it works |
| `enter process` | declared | |
| `set process` | declared | |

## Getting them

```text
local://~ > get process
local://~ > get process 4419
local://~ > get process | where name == "postgres"
local://~ > get process | where name ~= /postgres|redis/
local://~ > get process | where user.name == "root" | count
local://~ > get process | sort memory desc | take 10 | select pid name memory
```

`get process` accepts `--user <ref>` and `--tree`. Both are **declared and currently ignored** —
`get process --user root` answers with every process on the machine. Filter with `where` until
that is fixed; it is a known item on the project's board.

### The CPU column is null, and that is the honest answer

```text
local://~ > get process | where cpu != null | count
VALUE
0
```

A CPU share is a rate. One procfs read cannot produce one, so the provider says `null` instead
of inventing a zero. Two samples exist inside `watch`, so that is where CPU numbers come from:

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

`inspect process <pid>` — the richer, dedicated variant — is declared but not implemented; the
generic `inspect` above is what you want.

## Stopping and killing

```text
stop process 4419                                   # SIGTERM semantics
kill process 4419                                   # SIGKILL by default
kill process 4419 --signal SIGHUP
get process | where name == "sleep" | stop process   # from the pipeline
```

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
TARGET                                     OPERATION  STATUS  CHANGED  DURATION
ono.process/1[1, 2026-08-20T14:55:06.25Z]  stop       failed  false       492us
```

That row is data. Pipe it:

```text
get process | where name == "worker" | stop process | where status == failed | count
```

**In v0.2.0 a failed result still exits 0.** Check the rows.

## Watching

```text
watch process                       # live table, updates in place, Ctrl-C to stop
watch process --every 5s
watch process 4419                  # one process
watch process &                     # park it as a job
watch process --every 1s | to json  # a stream of event values
```

Events carry `kind` (`snapshot`, `added`, `changed`, `removed`), `at`, the `process` itself, and
for a change the list of fields that moved. Every event says `source: poll`, because in this
build the runtime polls — and a cost you cannot see is a cost you cannot budget for. The default
interval is 2 seconds.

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

`get job` is declared, and no provider answers `job` in this build:

```text
local://~ > get job
ono: Ono-Sendai-E0102 no provider answers `job`
```

The shell's own job control is alive and well, just under different names — `jobs`, `fg`, `bg`,
`&`. See [Running Unix Programs](Running-Unix-Programs).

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

---

Next: [Files](Files), or [Trace and the Graph](Trace-and-the-Graph).
