# Processes

The family that will sell you on the whole idea. `get process` produces
`stream<ono.process/1>` from procfs — no parsing of anyone's `ps` output. (`ps` itself has a
declared adapter, so `ps aux | where cpu > 20` answers the same schema; see
[External Command Adapters](External-Command-Adapters).)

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
266
```

`--tree` streams the *roots* rather than the whole table, and each root carries its descendants
under `children`:

```text
local://~ > get process --tree | take 1 | to json
[{"children":[{"children":[],"pid":449,"ppid":1,"name":"systemd-oomd","command":["/usr/lib/systemd/systemd-oomd"], …
```

At a terminal it draws the tree (since v0.6.3, ADR-0948): one row per process, indented under
its parent, in the default columns:

```text
local://~ > get process --tree | take 1
    PID  NAME                                      CPU      MEMORY  USER
      1  systemd                                  0.8%   14.25 MiB  root
    449  +-- systemd-oomd                         0.0%    6.21 MiB  systemd-oom
    454  +-- systemd-udevd                        0.0%   11.98 MiB  root
    458  +-- systemd-resolve                      0.0%    8.70 MiB  systemd-resolve
   1180  +-- avahi-daemon                         0.1%    4.76 MiB  avahi
   1240  |   +-- avahi-daemon                     0.0%    1.39 MiB  avahi
   1181  +-- chronyd-starter                      0.0%    1.78 MiB  root
   1275  |   +-- chronyd                          0.0%   10.56 MiB  _chrony
   1285  |       +-- chronyd                      0.0%    2.90 MiB  _chrony
…
```

Anywhere else — a pipe, a file, `to json` — it stays the stream of roots with their `children`,
so a script reads the same records as before. `trace process` draws the relations around one
process instead. A tree nests at most 256 levels *(v0.7.1, ADR-1429)*: in a longer chain of
parents, every 256th process continues as a root of its own, carrying the key `cut_at_depth` with
the depth it really has; its `ppid` still names its parent, and every process is in the answer
exactly once.

A process whose name is not valid UTF-8 is listed with U+FFFD in place of the bytes that do not
decode *(v0.7.1, ADR-1427)*, where such a process used to be missing from the table.

### The CPU column names the window it is a share over

```text
local://~ > get process | take 1 | select name cpu cpu_window | to json
[{"name":"systemd","cpu":0.5954788449913129,"cpu_window":"345300260000000ns"}]
```

A CPU share is a rate, and one procfs read cannot produce an *instantaneous* one. So the
provider gives you the share over the process's whole lifetime and says, in `cpu_window`,
exactly how long that is. The table renders the share as a percentage (`0.6%`); the value
underneath stays the exact float.

The consequence to keep in mind: a process that is hammering the machine right now but has been
idle since Tuesday scores low. For the rate right now, `--sample` reads twice and reports the
share over the interval between:

```text
local://~ > get process --sample 500ms | sort cpu desc | take 3 | select pid name cpu cpu_window
   PID  NAME           CPU  CPU_WINDOW
  2329  gnome-shell  27.4%       511ms
855671  2.1.286       3.9%       515ms
901120  ono           3.9%       516ms
```

`watch` samples the same way on every tick:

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
local://~ > get process | where pid == 1 | select pid cwd | to json
[{"pid":1,"cwd":{"code":"Ono-Sendai-E0302","name":"io.permission_denied","kind":"permission","message":"/proc/1/cwd: Permission denied (os error 13)","target":"/proc/1/cwd","source":null,"help":null,"retryable":false,"span":null,"metadata":{}}}]
```

`inspect process <pid>` is the dedicated variant, and it answers a different record —
`ono.process-detail/1`, with the parent, the cgroup, open files and sockets on top of the
ordinary fields:

```text
local://~ > inspect process 1
pid        1
name       systemd
parent     null
user       root
cpu        0.6%
memory     17.82 MiB
started    2026-10-01 09:02:54 +02:00
service    null
cgroup     /init.scope
open_files io.permission_denied: /proc/1/fd: Permission denied (os error 13)
sockets    io.permission_denied: /proc/1/fd: Permission denied (os error 13)
```

The object may also arrive through the pipeline — `get process 1 | inspect process` — and a
pid nothing answers to is `io.not_found` (E0301) with exit status 1. The generic `inspect` is
still the one that shows provenance field by field.

`service` and `container` are read from the process's control group, and since v0.7.1 they
follow what systemd delegated (ADR-1443). A process anywhere below a user's own service manager
belongs to `user@<uid>.service` — the unit the system manager knows — whatever the user named the
groups below it:

```text
local://~ > get process | where name == "pipewire" | select pid name service
 PID  NAME      SERVICE
5505  pipewire  user@1000.service
5550  pipewire  user@1000.service
```

A container is named only where an engine puts its id in the path, so **a rootless container's
processes have `container = null`**, and the map composes no membership for them; `get container`
still lists the containers, and `cgroup` and `user` say where such a process runs.

### Around a process: cgroups, namespaces, the kernel

Three targets answer the questions a process record points at *(new in v0.6.4)*. `get cgroup`
lists the control groups by path, `get namespace` the namespaces with their type and how many
processes share each, and `get kernel` the machine they all run on — release, architecture, boot
time, uptime and `memory_total`:

```text
local://~ > get kernel | select release architecture memory_total uptime
RELEASE           ARCHITECTURE  MEMORY_TOTAL   UPTIME
7.0.0-44-generic  x86_64           60.79 GiB  23h 02m
```

A control group is called by its path and never answers to a unit's name, so
`enter <unit>.service` means the service. [Spatial Navigation](Spatial-Navigation) shows them as
places, and [Context and Navigation](Context-and-Navigation) reads `get kernel` across a link.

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
ono.process/1[1, 2026-10-01T07:0...  ono.process.stop  failed  false       624us
```

That row is data. Pipe it:

```text
get process | where name == "worker" | stop process | where status == failed | count
get process 1 | stop process | select error | to json      # the structured refusal
```

**A `failed` row makes the exit status 1.** `ono -c 'stop process 4000000'` answers one failed
row (`io.not_found`, "the process is gone") and exits 1; a script can rely on the status and
still read the rows. Since v0.4 a dotted path reaches into the error, so
`stop process 4000000 | select error.code | to json` gives you `[{"code":"Ono-Sendai-E0301"}]`,
just the code.

### Before you stop anything important

`plan` in front of the same command reads the target, follows what depends on it and says how
much of the change could be undone — without sending a signal:

```text
local://~ > plan stop process 1
PLAN / 8658  rev 1  sealed

intent
  stop process 1

targets
  systemd
…
protection
  UNPROTECTED !
…
risk
  HIGH
    irreversibility - 2 effect(s) cannot be undone by any recovery asset: the...
…
approval
  --accept-risk           risk.irreversibility.effect: 2 effect(s) cannot be...
  --accept-irreversible   risk.irreversibility.effect: 2 effect(s) cannot be...

PLAN NOT EXECUTED
```

A stopped process cannot be restored, so `stop` and `kill` plan as UNPROTECTED;
`plan set process … --priority` is COMPENSATABLE, because the old niceness can be written back.
[Changing Things](Changing-Things) explains the levels and the `apply` that follows a plan.

## Priority

```text
local://~ > get process 905229 | set process --priority 10
TARGET                               OPERATION        STATUS   CHANGED  DURATION
ono.process/1[905229, 2026-10-05...  ono.process.set  success  true        670us

local://~ > get process 905229 | set process --priority -5
TARGET                                OPERATION        STATUS  CHANGED  DURATION
ono.process/1[905229, 2026-10-05T...  ono.process.set  failed  false       645us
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
watch process --every 1s | to jsonl # a stream of event values, one JSON line each as it arrives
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
+-- child -> process/449 systemd-oomd
|   +-- parent -> process/1 systemd (already shown)
+-- child -> process/454 systemd-udevd
|   +-- parent -> process/1 systemd (already shown)
+-- child -> process/458 systemd-resolve
…
```

Parents, children, open files, sockets, cgroup, service — assembled from `/proc/<pid>/fd`, the
socket inode table and friends. Options `--depth <int>` and `--relations <list>` narrow it.
Cycles are marked `(already shown)` and the walk moves on. Since v0.6.4 the tree is read from the
kernel's own children lists and the provider is asked for exactly those pids (ADR-0986); with
2,330 processes, `trace process <pid> --depth 1` went from 0.47 s to 0.11 s.

`trace process 1 | view tree` gives you the same graph with arrow keys. More in
[Trace and the Graph](Trace-and-the-Graph).

## Jobs

Every backgrounded line is a job, and since v0.6.4 every job runs on an evaluator of its own,
native-only lines included (ADR-0958): its scope, its redirections, its failures and its status
are what the same line would have in the foreground. `get job` answers the session's jobs as
`ono.job/1` records:

```text
local://~ > sleep 5 &
[%1]
local://~ > get job
ID  STATE    EXIT_STATUS  KIND      COMMAND           STARTED
 1  running         null  external  /usr/bin/sleep 5  2026-12-06 14:21:31 +01:00

local://~ > watch process --every 200ms &
[%2]
local://~ > get job | select id kind state command
ID  KIND      STATE    COMMAND
 1  external  running  /usr/bin/sleep 5
 2  native    running  watch process --every 200ms
```

Each record carries `id`, `kind`, `state`, `command`, `started`, `pids`, `process_group`,
`exit_status` and `current`; `get job 1` resolves one by its number. The shell's own job control
— `jobs`, `fg`, `bg`, `&`, `kill %N` — is the same table under its Unix names. See
[Running Unix Programs](Running-Unix-Programs).

A job that failed says so *(new in v0.7)* — `failed` in `jobs` and in `get job`, and in words in
the prompt, `+3 (1 stopped, 1 failed)` — until `fg %N` collects it with its error and status:

```text
local://~ > get file /no/such/file &
[%1]
local://~ > jobs
[%1] failed (status 1) get file /no/such/file
local://~ > fg %1
ono: error: Ono-Sendai-E0301 io.not_found /no/such/file: No such file or directory
  target: /no/such/file
```

A backgrounded line that holds a block, a function call or a program between native stages is a
`native` job like the others (since v0.6.3, ADR-0952): listed by `jobs` and `get job`, collected
with its output and status by `fg %N`, ended by `kill %N` with its children reaped. It never
reads the terminal, and what it rebinds stays inside it:

```text
local://~ > get process | take 3 | each { @.pid } &
[%1]
local://~ > jobs
[%1] done get process | take 3 | each { @.pid }
local://~ > fg %1
VALUE
1
2
3
local://~ > let n = 1
local://~ > fn bump() { let n = 5 }
local://~ > bump &
[%1]
local://~ > fg %1
local://~ > echo $n
1
```

In the foreground the same `bump` would leave `n` at 5. A job may not change the working
directory, because the shell has one and the job shares it (ADR-0955): `cd`, `enter <dir>` and a
restoring `leave` inside a job are refused, and `fg` shows the refusal:

```text
local://~ > fn go() { cd /etc }
local://~ > go &
[%1]
local://~ > fg %1
ono: error: Ono-Sendai-E0201 type.mismatch a background job cannot change the working directory: `cd` would move the shell with it
  help: a job runs where it was started; `cd` before backgrounding it, or give the program its directory (`make -C <dir>`, `sh -c 'cd <dir> && …'`) (ADR-0955)
```

Four rules keep a job honest *(v0.6.4)*:

- **Relative paths mean the directory the job was started in** (ADR-0957) — an argument, a glob,
  a redirection, a piped record's path, a program's working directory, a plugin reference —
  whatever the foreground does with `cd` afterwards.
- **What a job keeps is bounded** by `limits.command_capture_bytes` (256 MiB by default), as is
  every collection of a program's output in the foreground. A line whose program writes more than
  that between two stages, or into a capture, ends with `resource.byte_limit`; raise the setting
  deliberately for such a line.
- **`fg %N` waits for the job and shows its values once**, with the status the line ended with,
  with or without a terminal.
- **Every job ends with the shell** (ADR-0959). Leaving it — `exit`, end of input, `SIGHUP`,
  `SIGTERM` — sends each owned process group `SIGTERM`, then `SIGKILL` after one bounded grace
  period. There is no `disown`; a program meant to outlive the shell belongs to a service manager
  (`systemd-run --user …`).

A job that is blocked on a KUANG/11 package's command ends on `kill %N` too *(v0.6.5)*, and the
package stays loaded; see [Plugins](Plugins-KUANG-11). After any program that had the terminal,
including one an `apply` ran, Ono hands the terminal back with the cursor, the keypad and mouse
and focus reporting restored before the next prompt *(new in v0.7)*;
`set terminal sane` restores more, and fails with `io.busy` where the terminal belongs to another
process group. In [The Deck](The-Deck) *(new in v0.8)* the jobs are one of the side views.

Three rough edges are still there in 0.8.0, and on [What Is Not Built Yet](What-Is-Not-Built-Yet):
a bare `cd /etc &` runs in the foreground and moves the shell, a bare `fg` can answer
`there are no jobs` for an evaluator job that `jobs` lists (write `fg %N`), and `bg %N` does not
find a native job.

## Standing inside a process

```text
local://~ > enter process 1
local/process/systemd://process/1 > get process | select pid name
PID  NAME
  1  systemd
local/process/systemd://process/1 > inspect process | select pid | to json
[{"pid":1}]
local/process/systemd://process/1 > get context
DEPTH  KIND    TARGET   IDENTITY
    0  local   null     null
    1  object  process  1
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
local://~ > jump process/1; look
systemd / example   local/process/systemd

 exits
   children       35
   cgroup         1
   user           1
   parent         0
   namespaces     permission denied — /proc/1/ns/pid: Permission denied (os e...
   service        0
   sockets        permission denied — /proc/1/fd: Permission denied (os error...
   endpoints      permission denied — /proc/1/fd: Permission denied (os error...
   container      0
   files          permission denied — /proc/1/fd: Permission denied (os error...

 27 more neighbours not shown — `near` lists them
```

(The exit lines are cut to the width, marked `...`. A namespace link and the descriptor table
are readable only for a process you may inspect, so for pid 1 an ordinary user reads
`Permission denied (os error 13)` on both.)

Two separate facts on that screen: `parent 0` and `namespaces permission denied` mean different
things, and neither is rendered as an empty list. `endpoints` read `unsupported` until v0.6.4;
it now reaches the remote ends of the process's connections, composed from the sockets it holds,
and a `cgroup` or a namespace is a place of its own (ADR-0971, ADR-0972).

Identity here is a **lifetime descriptor**: a process that exits leaves a tombstone, and the
process that inherits its pid is a different place. Since v0.6.4 that identity is keyed on
`start_ticks`, the kernel's own start time in clock ticks since boot, which `started` is computed
from and which does not move when the wall clock is stepped (ADR-0969):

```text
local://~ > get process 1 | select pid name started start_ticks | to json
[{"pid":1,"name":"systemd","started":"2026-12-05T14:18:54.27Z","start_ticks":27}]
```

`follow parent`, `follow children`, `follow socket :8080` (from a process that holds that
socket). A process with a lot of resident memory is pointed out as a `high_memory` landmark, and
its evidence measures it against the **host's** memory —
`memory 6.00 GiB, 38% of host memory 16.00 GiB` *(v0.6.4)*; a cgroup's memory limit is not read,
so inside a container place the share is still of the host. See
[Spatial Navigation](Spatial-Navigation).

---

Next: [Files](Files), or [Trace and the Graph](Trace-and-the-Graph).
