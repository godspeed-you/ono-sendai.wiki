# Recipes

Things that work today, checked against Ono 0.8.0: the ones that only read were run, the ones
that change something were checked with `explain "…"`. Steal freely.

## Triage a machine you just logged into

```text
look
near --changed 5m
get process | group state
get service | group state
get service | where state == "failed" | select name description
get filesystem | where size > 0B | select target {pct: used / size} | sort pct desc | take 5
get socket --listening | select local.port protocol | sort port
get process | sort memory desc | take 10 | select pid name memory {user: user.name}
```

## Memory

```text
# the ten worst offenders
get process | sort memory desc | take 10 | select pid name memory

# total resident memory, as a byte size
get process | each memory | reduce ($acc + @) --initial 0B

# per user
get process | group user.name

# anything over a gigabyte
get process | where memory > 1GiB | select pid name memory {user: user.name}
```

## CPU

`get process` reports `cpu` as the share over the process's lifetime, with `cpu_window` naming
that window. For a rate over the last second, ask for two samples:

```text
local://~ > get process --sample 1s | where cpu > 10 | select pid name cpu
 PID  NAME           CPU
2329  gnome-shell  13.8%
```

`watch` samples on every tick, so the same question as a running feed is:

```text
watch process --every 2s | where kind == "changed" | where process.cpu > 10 | take 10
```

## Find a process

```text
get process | where name == "postgres"
get process | where name ~= /postgres|redis|nginx/
get process | where user.name == "postgres" | select pid name memory
get process 4419
```

## Stop things, carefully

```text
# see how it would run
explain get process | where name == "worker" | stop process

# see what it would touch, and how it could be undone — runs nothing
plan stop process 4419

# then do it
get process | where name == "worker" | stop process

# and check what refused
get process | where name == "worker" | stop process | where status == failed

# forceful, when you mean it
get process | where name == "zombie-maker" | kill process --signal SIGKILL

# bulk operations need consent
get process | stop process --confirm      # over 100 targets, this is required
```

The bulk threshold is `safety.confirm.bulk_threshold`, 100 by default.

## Ports and connections

```text
# what is listening
get socket --listening | select local.port protocol state | sort port

# is something on this port
get socket 8080 | count

# who is on port 22
get socket 22 | trace socket

# established connections and their peers
get connection | where state == "established" | select {peer: remote.address} | group peer

# only udp
get socket --protocol udp | count
```

## Interfaces and routing

```text
get interface | where state == "up" | select name addresses
get route | where destination == null | select gateway interface
get neighbor | where state == "reachable" | select address mac interface
get interface | where name ~= /^veth/ | count
```

## Services

```text
get service | where state == "failed" | select name description
get service | where enabled == true | where state != "active" | select name state
get service | where name ~= /nginx|postgres/ | select name state substate
restart service nginx
get service | where state == "failed" | restart service | where status == failed

# what does this unit actually run
enter service nginx
get process
leave
```

## Disks

```text
df | where available < 10GiB | select target available
lsblk -d | select name size
get filesystem | where available < 5GiB | select target available size
get filesystem | where size > 0B | select target {pct: used / size} | sort pct desc
get mount | where read_only == true | select target source filesystem
get filesystem | each used | reduce ($acc + @) --initial 0B
```

## Files

```text
# the big ones
find file /var | where size > 100MiB | sort size desc | take 20 | select path size

# how much space a tree takes
find file /var/log | each size | reduce ($acc + @) --initial 0B

# by extension
find file . | where name ~= /\.log$/ | select path size

# touched in the last day
find file /etc | where modified > now() - 1d | select path modified

# most recently touched
find file /etc | sort modified desc | take 10 | select path modified

# copy, rename, chmod, delete — one row per target, exit 1 if any row failed
copy file notes.md notes.bak
set file notes.bak --mode 0600
remove file *.bak

# follow a log; --lines first, then whatever is appended
tail file /var/log/syslog --lines 20 | take 40

# a whole file as one value: at most 128 MiB, and a device or a socket is refused
read file /etc/hostname

# symlinks and their targets
get dir /etc | where kind == "symlink" | select name target
```

## Users

```text
get user | where shell !~= /nologin|false/ | select uid name shell home
get group | where "you" in members | select name members
get process | group user.name
get session | select id user type state
get env | where name ~= /^ONO_/ | select name value
```

## Logs

```text
get log --level error | take 20 | select timestamp unit message
get journal --boot 0 | where priority <= 3 | select identifier message
get journal --since (now() - 1h) | count
tail journal --lines 10 | take 20
```

## Packages and devices

```text
get package bash | select name version installed
get package | where installed == true | count
find package vim | take 5 | select name description
get device --kind block | where size > 1GiB | select path size

# move one installed package to the newest version its repositories offer (as root)
plan set package curl --latest
set package curl --latest
```

## Name and port checks

```text
resolve dns localhost | select type address
test port 127.0.0.1 22 | select reachable duration error
```

## Getting data out

```text
get process | select pid name memory | to json > procs.json
get process | select pid name memory | to csv > procs.csv
get service | where state == "failed" | select name | to json
get process | to json | jq '.[0].name'
get process | select name | to text --field name | sort | uniq -c

# a file gets every value, whatever render.table.max_rows says; bound it with take
get process | sort memory desc | take 20 | select pid name memory | to csv > top20.csv
```

## Familiar tools, typed

The declared adapters make the commands you already type answer with records whenever a typed
stage follows. [External Command Adapters](External-Command-Adapters) has the list.

```text
df | where available < 10GiB | select target available
ps aux | sort memory desc | take 5 | select pid name memory
ss -tln | select local state
findmnt --real | select target source filesystem
journalctl -p err -n 20 | select timestamp identifier message
systemctl list-units --type service | where substate == "failed"
git log -n 10 | select author subject

# the bytes, exactly as the program writes them
raw df -h

# which way did it go?
explain df | where available < 10GiB
```

## Getting data in

```text
cat config.json | from json | where enabled == true
cat data.csv | from csv | sort amount desc | take 10
curl -s https://example.com/api | from json | select id status
podman ps --format json | from json | select Names State
```

## Exploring the shell itself

```text
get command | group verb
get command | where verb == "trace" | select spelling summary
get command | where privilege == "elevated" | select spelling
get command | where stability == "experimental" | select spelling
resolve command ls
find command socket
get config
help capabilities
```

## Poking at another machine

```text
link host loop --transport local      # no network needed; this binary as its own agent
enter link loop
get process | sort memory desc | take 5
get service | where state == "failed" | count
leave

# on the agent's host: let an observing client read files and the environment too
set client-key <fingerprint> --allow file.read --allow env.read
```

Since v0.7.1 a client added with `add client-key` observes without reading file content or
environment values; `--allow` sets the exact list, so name every action the client should keep.
Inside a link frame, `get job`, `get link` and `get host` answer from this session; what the
agent account's shell holds — its plugins, grants, permissions and audit — is not served over a
link (`get plugin` there is `resolve.target_not_found`): ask in a shell on that host. See
[Remote Links](Remote-Links).

## Interactive moves worth learning

```text
get process | sort memory desc | take 20 | view table
@ | inspect
@ | trace process

get process | sort memory desc | take 5
@1 | inspect
@3 | stop process
```

## What appeared or vanished between two moments

```text
let before = get process | select pid name
sleep 10
get process | select pid name | diff $before --identity [pid] | where change != "changed"
```

Dropping `changed` keeps the answer to "what appeared or vanished". The `changed` rows are real
changes, and a running machine has plenty: a kernel worker renames itself as it switches queues,
so a ten-second window typically shows a handful:

```text
CHANGE   KEY     WAS                                NOW
changed  853201  kworker/7:0-events                 kworker/7:0-mm_percpu_wq
changed  897008  kworker/4:0-mm_percpu_wq           kworker/4:0-events
```

Diff whole process records and every row is `changed`, because `cpu` and `cpu_window` move on
every read; select the fields you care about first. See [Data Transforms](Data-Transforms).

## Look back in time

Time questions answer from recorded evidence, so start the recorder first (or set
`temporal.recording.enabled` in your configuration). [Time and History](Time-and-History)
explains what it keeps.

```text
start recorder

# the machine ten minutes ago, as far as anything recorded it
get process --at -10m | sort memory desc | take 5
at -10m
look
now

# what changed in the last hour
changes --since 1h

# what Ono itself did
timeline --since 1h | where kind ~= /^action/
```

Where nothing covered the instant you ask about, the answer is a refusal, never an empty list:

```text
local://~ > get process --at -10m
ono: error: Ono-Sendai-E1302 temporal.not_recorded nothing recorded 2026-12-06 14:35:23 +01:00 for host:example
  help: ono.session did not answer; ono.recorder did not answer (disabled)
```

## Plan before you change

`plan` in front of a mutating command answers what it would touch, how it is protected and how
it would be verified — and changes nothing. [Changing Things](Changing-Things) goes further.

```text
local://~ > plan remove file notes.txt
PLAN / 98a8  rev 1  sealed

intent
  remove file notes.txt
…
protection
  PROTECTED ↔  byte-consistent
…
verification
  file /home/operator/notes.txt exists == false

approval
  none required

PLAN NOT EXECUTED
```

```text
get plan                          # the plans you have made
get recovery                      # the recovery points that exist
```

## A health-check script

```ono
#!/usr/bin/env ono

echo "failed units:"
get service | where state == "failed" | select name description

echo "filesystems over 90%:"
get filesystem | where size > 0B | select target {pct: used / size} | sort pct desc | take 5

echo "top memory:"
get process | sort memory desc | take 5 | select pid name memory

echo "listening ports:"
get socket --listening | select local.port protocol | sort port

echo "errors in the last hour:"
get log --level error --since (now() - 1h) | select timestamp unit message
```

---

More context: [Processes](Processes), [Network](Network), [Services](Services),
[Files](Files), [Storage](Storage).
