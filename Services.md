# Services

Units as the service manager sees them, over systemd's D-Bus API, with no `systemctl` output
and no regex on top. (`systemctl list-units` and `systemctl show` do have declared adapters, so
`systemctl list-units --type service | where …` answers `ono.service/1` too; see
[External Command Adapters](External-Command-Adapters).)

| Command | Status | Notes |
|---|---|---|
| `get service` | works | list or resolve units |
| `start service` | works | needs privilege |
| `stop service` | works | needs privilege |
| `restart service` | works | needs privilege |
| `watch service` | works | live state transitions |
| `trace service` | works | unit → processes → sockets → files |
| `enter service` | works | the object context |
| `set service` | works | `--enabled`, needs privilege |
| `get journal` / `tail journal` | works | the journal as `ono.journal-event/1` records |
| `get log` | works | the severity-levelled view, `ono.log-record/1` |

## Listing

```text
local://~ > get service | where name ~= /ssh/ | select name state substate enabled
NAME                      STATE     SUBSTATE   ENABLED
sshd-unix-local.socket    active    listening  null
sshd-keygen.service       inactive  dead       true
system-sshd.slice         inactive  dead       null
ssh.service               active    running    false
sssd-ssh.service          inactive  dead       null
sshd@sshd-keygen.service  inactive  dead       null
ssh.socket                active    running    true
sssd-ssh.socket           inactive  dead       true

local://~ > get service | group state
KEY       COUNT
inactive    213
active      363

local://~ > get service | where state == "failed" | select name description
```

`ono.service/1` carries `name`, `description`, `state`, `substate`, `pid`, `enabled`, `since`,
`restarts`, `provider`, `unit_file` and `dependencies`. `restarts` *(new in v0.6.4)* is systemd's
`NRestarts`, how often the manager restarted the service since it loaded the unit, null for a
unit that is no service; it is the evidence behind the `restarting` landmark. `dependencies` is
`Requires`, `Requisite`, `BindsTo` and `Wants` merged — what the unit needs, never the ordering.
The selector is a unit name — `get service ssh.service` — and `--provider` picks a named service
provider in place of the active one.

A name ending in `.service` means the service *(since v0.6.4)*: a bare `enter ssh.service` moves
to the service's place, and a control group never answers to a unit's name. A cgroup is named by its
path, `/system.slice/ssh.service`, and `get cgroup` lists them (see
[Processes](Processes)). A process in a user's own systemd service belongs to that user's
manager, `user@<uid>.service` *(since v0.7.1)*: a user unit named like a system unit, say a
delegated `sshd.service`, is never taken for the system's.

On a machine without systemd — or in a build without the systemd provider — the commands answer
`provider.unavailable` (E0401), never an empty list, so "there is no service manager here" stays distinguishable from
"there are no services".

## Starting, stopping, restarting

```text
start service nginx
stop service nginx
restart service nginx
get service | where state == "failed" | restart service
```

All three are `privilege: elevated`, and the answer is an `ActionResult` per target, never a
thrown error:

```text
local://~ > stop service ssh.service
TARGET                               OPERATION         STATUS  CHANGED  DURATION
ono.service/1[systemd, ssh.service]  ono.service.stop  failed  false        18ms
```

That is what a refusal looks like when you are not root. Nothing was stopped, nothing threw,
and the row is data you can filter — `| select error | to json` shows polkit's own message and
the help text. Elevate the way you always did (`sudo ono -c '…'`), or run Ono as a privileged
user for that session — there is no persistent root context. The acceptance suite proves only
the refusal; the privileged success path is unproven there.

**A `failed` row makes the exit status 1.** A script can rely on the status, and still read the
rows when it needs to know which target refused:

```text
get service | where state == "failed" | restart service | where status == failed | count
```

### Plan the restart first

`plan` with the same command shows what a restart would touch, how it is protected and how its
success would be checked, and restarts nothing:

```text
local://~ > plan restart service ssh.service
PLAN / 7822  rev 1  sealed

intent
  restart service ssh.service

targets
  ssh.service

planned
   1  ~ restart service ssh.service  systemd:ssh.service#generation=2026-10-0...

impact
  direct        ssh.service
  related       6 direct dependents
  unknown       ? its `cgroup`, its `listeners`, its `namespaces`

protection
  COMPENSATABLE ⇝

  by domain
    process-runtime       restore-semantic      COMPENSATABLE  ⇝
    network-runtime       no-recovery-required  UNPROTECTED    !

  not covered
    ssh.service - §34: live sessions and in-flight connections are not restor...

not recoverable
  nothing was recorded as irreversible

risk
  UNKNOWN
    unknown-impact - the impact graph ends at 3 boundary/boundaries Ono canno...

reboot
  no

verification
  service ssh.service state == running

approval
  none required

PLAN NOT EXECUTED
```

COMPENSATABLE means the unit's state can be brought back by acting again, while the sessions
the restart drops cannot. From here, `apply` executes the plan (with the privilege the restart
needs), `verify` checks `state == running` afterwards, and `recover` plans the way back if it
did not hold. [Changing Things](Changing-Things) walks through the cycle.

## Enabling and disabling

```text
local://~ > set service cron.service --enabled false
TARGET                                OPERATION        STATUS  CHANGED  DURATION
ono.service/1[systemd, cron.service]  ono.service.set  failed  false        16ms
```

`set service <unit> --enabled <bool>` is what `systemctl enable`/`disable` does, through the
same D-Bus API, and answers the same per-target row — failed with `io.permission_denied` when
polkit says no, as above. It also works from the pipeline:
`get service | where state == "failed" | set service --enabled false`. A `set` with nothing to
set is refused before anything is resolved:

```text
local://~ > set service cron.service
ono: error: Ono-Sendai-E0201 type.mismatch `set service` needs a property to set, and none was given
  help: name what should change: --enabled
```

## Standing inside a service

```text
local://~ > enter service ssh.service
local/service/ssh.service://service/ssh.service > get process | select pid name
    PID  NAME
2600624  sshd
local/service/ssh.service://service/ssh.service > get context
DEPTH  KIND    TARGET   IDENTITY
    0  local   null     null
    1  object  service  ssh.service
local/service/ssh.service://service/ssh.service > leave
local/service/ssh.service://~ >
```

The frame contributes an implicit selector and nothing else, and `explain` prints the longhand
it amounts to:

```text
local/service/ssh.service://service/ssh.service > explain get process
PIPELINE
1. get process
   command      ono.process.get
   narrowed     get process | where service == ssh.service
   provider     linux.procfs
…
```
A command with no meaning for a service fails with `resolve.target_not_found` naming the frame
— it never quietly widens back to the whole machine. That refusal is the entire safety argument
for object contexts. More in [Context and Navigation](Context-and-Navigation).

## Watching

```text
watch service
watch service --every 5s | to jsonl
```

State transitions arrive as events, and they are pushed: systemd announces each one over
D-Bus, so every event says `source: subscription` and `--every` only matters where a provider
has no event source.

```text
local://~ > watch service | take 1 | select kind source | to json
[{"kind":"snapshot","source":"subscription"}]
```

In a terminal the table updates in place; piped, you get plain event values. An unbounded live
stream whose output is neither a terminal nor a serialiser is refused with the fix named:

```text
local://~ > watch service
ono: error: Ono-Sendai-E0801 stream.unbounded_operation a live stream needs a representation when nobody is watching it
  help: write it as it arrives with the streaming serializer — `watch process | to jsonl` — or bound it with `take` (spec §18.3, ADR-0954)
```

(That is what you see when stdout is not a terminal — at a prompt you get the live table. Since
v0.7 a plain or dumb terminal gets the rows that changed appended, with `removed <identity>` for
a unit that went away.)

## Tracing

```text
local://~ > trace service ssh.service
ssh.service
+-- owns -> process/796001 sshd
|   +-- parent -> process/1 systemd
|   |   +-- child -> process/449 systemd-oomd
…
```

Unit to processes, sockets, configuration files and dependencies. `--depth` and `--relations`
narrow it. `trace service <name> | view tree` if you would rather walk it with arrow keys.

## The journal

```text
local://~ > get journal | take 2
TIMESTAMP                   PRIORITY  IDENTIFIER  MESSAGE
2026-09-04 15:29:19 +02:00         5  kernel      ptrace attach of "/usr/bin/...
2026-09-04 15:29:19 +02:00         5  kernel      ptrace attach of "/usr/bin/...

local://~ > get journal --boot 0 | where priority <= 3 | take 2 | select identifier message
IDENTIFIER  MESSAGE
kernel      KHO: Failed to reserve lowmem scratch buffer
xrdp        [ERROR] libxrdp_force_read: header read error

local://~ > tail journal --lines 1 | take 1 | select identifier message
IDENTIFIER  MESSAGE
mars-agent  [Error] [CollectionFailed] plugin=mkbackup section=mkbackup: opti...
```

`get journal` is the raw record — `ono.journal-event/1`, with `timestamp`, `priority`,
`identifier`, `unit`, `pid`, `uid`, `message`, `boot_id` and the journal `cursor`; every field
journald exported and the schema does not name sits under
`org.ono.compat.systemd.journalctl`. `--since <timestamp>` and `--boot <int>` (0 is the running
boot, -1 the one before) narrow it, and `tail journal --lines N` follows as records are
appended. The records come from `journalctl --output=json` — its machine format, decoded, not
its human text parsed — and a machine without journald answers `provider.unavailable` (E0401),
never an empty journal. Typed `journalctl -u ssh.service -n 20` with a typed stage after it goes
through the same decoder.

A `where` directly after `get journal` is handed to journald where it can be *(since v0.6.4)*:
the journal provider declares that it decides `priority` comparisons at the source, so
`get journal | where priority <= 3` asks `journalctl --priority` for those entries alone, and the
`where` still checks every record that comes back. On a large journal that is the difference
between reading everything and reading the few lines you asked for. `explain` names the handover:

```text
local://~ > explain get journal | where priority <= 3
PIPELINE
1. get journal
   command      ono.journal.get
   provider     systemd-journal
…
   note         hands the provider `systemd-journal` the comparison `priority <= 3` of the `where` after it, which the provider declared it can decide at its source; the `where` still decides every record (ADR-0980)
…
```

The setting `providers.pushdown` (default `true`) turns the handover off. A journal entry's
`PRIORITY` is read only as one digit `0`–`7`, the form journald writes itself; anything else —
`03`, `+2`, `8` — is `Ono-Sendai-E0908 adapter.schema_violation` from `get journal` and `get log`.
With the handover on, such an entry, or one without `PRIORITY`, is left out of the answer to a
priority `where`, because `journalctl --priority` never returns it.

`get log` is the severity-levelled view over the same records, `ono.log-record/1`, with a
`level` word (`emerg` … `debug`) beside the numeric priority:

```text
local://~ > get log --level error | take 2
TIMESTAMP                   LEVEL  UNIT        MESSAGE
2026-09-07 13:41:46 +02:00  error  init.scope  snapd.service: Watchdog timeou...
2026-09-07 13:48:58 +02:00  error  init.scope  Failed to start NetworkManager...

local://~ > get log --service ssh.service | take 1 | select level unit message
LEVEL  UNIT        MESSAGE
info   init.scope  Stopping ssh.service - OpenBSD Secure Shell server...
```

Options: `--service <ref>`, `--since`, `--until`, `--level <word>` (a minimum severity). Filter
severity with `--level`, not with `where level >= error`: `level` is a string, so that
comparison is alphabetical and lets `info` through. A field the schema does not declare —
`where prio == 1` — is refused before the journal is read.

One rough edge, left open in v0.7 (DF-8): completion after a service verb offers the working
directory's files. `stop service ` + Tab Tab lists paths, and `get service cr` + Tab offers
nothing. Type the unit name, or find it with `get service | where name ~= /cr/` first.

## Recipes

```text
# what is broken
get service | where state == "failed" | select name description

# what is enabled but not running
get service | where enabled == true | where state != "active" | select name state

# restart everything that failed, and report what refused
get service | where state == "failed" | restart service | where status == failed

# what is this unit actually running
enter service nginx
get process
leave

# stop a unit from starting at boot
set service nginx --enabled false

# the last errors of one unit
get log --service nginx --level error | tail 20

# the shape of the machine
get service | group state
```

## A service as a place

```text
local://~ > jump service/ssh.service; look
ssh.service / example   local/service/ssh.service

 exits
   processes      1
   dependencies   5
   cgroup         unsupported — no provider answers for the `cgroup` of a Ser...
   listeners      unsupported — no provider answers for the `listeners` of a ...
   dependents     0

 landmarks
   sshd           recently changed — started 2026-12-06T13:34:43.18Z
   ssh.socket     recently changed — since 2026-12-06T13:34:43.353738Z
   ssh.service    recently changed — since 2026-12-06T13:34:43.353526Z
   sshd           privileged — running as root
```

`dependencies 5` and `dependents 0` are the unit's real graph — `follow dependencies` walks it.
The service's own `cgroup` and `listeners` exits still have no provider; the process's `cgroup`
exit does, so `follow processes` and then `follow cgroup` reaches the unit's control group.
`enter service ssh.service` does the same movement *and* pushes the context frame that narrows
subsequent commands; see [Context and Navigation](Context-and-Navigation) for the difference.

---

Next: [Storage](Storage).
