# Remote Links

A link makes another machine a *place*. `get process` on the far side is the same command, the
same schema and the same code path it was locally — the values just arrive stamped with which
machine observed them.

| Command | Status |
|---|---|
| `link host`, `get link`, `enter link`, `leave` | works |
| `get host`, `add/set/remove host`, `test host`, `connect host`, `trace host`, `watch host` | works |
| `detach link`, `add/set/rename/remove link`, `watch link`, `trace link` | works |
| `--agentless` | recorded and visible; the agent still answers (see below) |

Every command of the family runs on the `implementation` branch documented here. What is still
shallow is listed honestly at the end of the page.

## Making one

```text
local://~ > link host prod-db
linked prod-db (ssh): process signal file dir user group env mount filesystem device package container image interface route neighbor socket connection journal log job link host plugin capability audit assistant model finding dns port service session
```

That line is the negotiation result: the transport, and the targets the far end offered. What
happened underneath:

```text
ssh -o BatchMode=yes -T -- prod-db ono --agent
```

OpenSSH does the authentication and the host verification; the far end is `ono --agent` reading
the same pipe. `BatchMode=yes` is unconditional, on purpose — a refusal is never a prompt, and
ssh asking a question underneath a shell that is mid-pipeline is exactly the failure this
avoids. So `ono` must be installed on the remote host and your key must already work.

### Trying it without a network

```text
local://~ > link host loop --transport local
linked loop (local): process signal file dir user group env mount filesystem device package …
```

`--transport local` spawns *this very binary* as `ono --agent` over a pipe pair. Everything
below — negotiation, mounted providers, provenance, `enter link` — is real; only the network is
absent. It is how the project tests links offline, and it is the fastest way to see the feature
without touching a server.

## Listing and entering

```text
local://~ > get link
NAME  HOST  TRANSPORT  MODE   STATE      TARGETS
loop  loop  local      agent  connected  [process, signal, file, dir, user, g...

local://~ > enter link loop
loop:///tmp/onosbx > get process | take 2 | select pid name
PID  NAME
1    systemd
2    kthreadd
loop:///tmp/onosbx > leave
local:///tmp/onosbx >
```

The prompt's first segment is the link. `get link` is a `stream<ono.link/1>` like any other
table — `name`, `host`, `transport` (`ssh` or `local`), `mode` (`agent` or `agentless`), `state`
(`defined`, `connected`, `closed`) and `targets`; `to json` adds `protocol` and the negotiated
`providers`. So `get link | where state == "connected" | count` is an ordinary pipeline.

## Hosts are objects too

`get host` enumerates the hosts the shell knows about, with where each came from:

```text
local://~ > get host
NAME     ADDRESS    SOURCE      LINK  TRANSPORT
prod-db  10.4.2.12  ono         null  null
devbox   10.4.2.11  ssh-config  null  null
```

Three sources feed it: your `~/.ssh/config` (`ssh-config`, with `user` and `port` where the
file sets them), the shell's own host file (`ono`, written by `add host`), and the links
currently held (`link`). Editing the shell's own list is a mutation with an `ActionResult` row:

```text
local://~ > add host prod-db --address 10.4.2.12
TARGET               OPERATION     STATUS   CHANGED  DURATION
ono.host/1[prod-db]  ono.host.add  success  true        168us
local://~ > set host prod-db --address 10.4.2.13 | select status changed | to json
[{"changed":true,"status":"success"}]
local://~ > remove host prod-db | select status | to json
[{"status":"success"}]
```

`test host` runs the handshake and reports what it negotiated, without keeping anything:

```text
local://~ > test host loop
HOST  PORT  PROTOCOL  REACHABLE  DURATION  ERROR
loop  null  ono       true            9us  null
local://~ > test host loop | select agent protocol_version | to json
[{"agent":"ono/0.3.0","protocol_version":1}]
```

A host that cannot be reached is a structured refusal, after ssh has said its piece:

```text
local://~ > test host nowhere.invalid --timeout 2s
ssh: Could not resolve hostname nowhere.invalid: Name or service not known
ono: Ono-Sendai-E0601 the remote link is not available: the peer closed the link without answering
```

## Link definitions: recorded, not connected

`add link` records a link without establishing it; `set link` and `rename link` change the
record; `remove link` forgets it — and tears the link down if it is up:

```text
local://~ > add link staging --host 10.4.2.20 --transport ssh
TARGET           OPERATION     STATUS   CHANGED  DURATION
{name: staging}  ono.link.add  success  true         18us
local://~ > set link staging --transport local; rename link staging preprod; get link
NAME     HOST       TRANSPORT  MODE   STATE    TARGETS
preprod  10.4.2.20  local      agent  defined  []
```

`state: defined` with an empty target list is the tell: nothing has been negotiated yet.

## Detach keeps, remove tears down, connect is one-shot

```text
loop:///tmp > detach link loop
TARGET        OPERATION        STATUS   CHANGED  DURATION
{name: loop}  ono.link.detach  success  true         13us
local:///tmp > get link | select name state
NAME  STATE
loop  connected
```

`detach link` pops the context frame and leaves the link established, so a later `enter link`
is instant. `remove link` closes it and forgets it (`get link` is `[]` afterwards).
`connect host loop --transport local` does the opposite of `link host`: it opens the link,
enters it, and when you `leave` the link is gone.

## Provenance says which machine

```text
loop://~ > get process | take 1 | inspect | select provenance | to json
[{"provenance":{
  "link":"loop",
  "provider":"linux.procfs",
  "observed":"2026-08-27T10:53:16.854018672Z",
  "source":"/proc/1/stat + /proc/1/status + /proc/1/cmdline + /proc/1/cgroup",
  "schema":"ono.process/1"}}]
```

The provider id stays the *remote* provider's — `linux.procfs` is who produced the record — and
the machine appears where it belongs, in `link`. On a chained link the origin stays the machine
that actually observed the record, not the last hop.

An unavailable provider on the far side is mounted too, marked unavailable with its reason, so
"the remote has no systemd" stays distinguishable from "there are no services".

## Watching and tracing a link

`watch link` and `watch host --every 1s` stream `ono.link-event/1` / `ono.host-event/1`
snapshots (`kind: snapshot`), and `trace link` / `trace host` draw what the link offers:

```text
local://~ > trace host loop
host/loop
+-- link -> link/loop
|   +-- offers -> linux.procfs
|   +-- offers -> linux.fs
|   +-- offers -> linux.nss
|   +-- offers -> ono.session
…
```

`watch host` polls reachability on the interval you give it; it does not probe the host
between polls.

## Mutations cross the link, and `explain` says so

A mutation inside a link runs on the far side and answers with the same `ActionResult` rows it
would locally — here a pid nothing answers to:

```text
loop:///tmp > stop process 4000000
TARGET                  OPERATION         STATUS  CHANGED  DURATION
ono.process/1[4000000]  ono.process.stop  failed  false         1ms
```

Before you run one, `explain` inside a link adds two blocks the local plan does not have:

```text
loop:///tmp > explain stop process 1
PIPELINE
1. stop process 1
   …
   risk         mutate

EXECUTION CONTEXT
   link         loop (remote)
   transport    local
   mode         agent
   identity     william

MUTATION
   stage        1. stop process 1
   operation    signal TERM
   targets      null | stream<ono.process/1>
   risk         mutate + remote
   privilege    conditional
```

`risk mutate + remote` is the line to read twice.

## Capabilities cross the link typed

The handshake carries each capability with its risk and elevation, not just its name. A remote
`process.signal` arrives as a mutation requiring elevation, exactly as the remote declared it —
a remote mutation must never look like a read. A risk level a build does not recognise decodes
as *destructive*: an unintelligible claim is over-stated, never under-stated.

## Security, stated plainly

- Over `ssh`, the authentication and host verification are OpenSSH's, using your `known_hosts`.
  Ono does not re-implement that stack and does not double-pin the key — the transport
  truthfully reports that *it* verified nothing, and the protocol-level policy is
  "unauthenticated by name" rather than a silent default.
- Ono's own pinned-key trust store exists for transports that certify a peer key. When one
  arrives, a changed key is `remote.host_key_changed` (E0603) and it is a refusal, not a
  warning. A changed host key is indistinguishable from an interception; verify out of band and
  record the new one deliberately.
- Closing a link closes stdin and reaps the child rather than killing it, so the agent gets to
  exit cleanly instead of racing a signal.

## What is still shallow

- **Agentless mode is recorded, not served.** `link host loop --transport local --agentless`
  gives a link whose `mode` is `agentless` — and the link line says exactly what happens:

  ```text
  linked loop (local, agentless requested — served by the agent until the fallback exists): …
  ```

  There is no reduced provider set over plain ssh yet, so a host without `ono` installed still
  fails the handshake. The flag is honest about itself everywhere the link is shown.
- **`watch host` polls; it does not probe.** The events are snapshots of what the shell
  already knows about the host.
- **`trace link` shows the offered providers**, not the multiplexed streams the contract
  promises.
- The piped forms work and answer one row per link (ADR-0118): `get link | remove link`,
  `… | detach link`, `… | set link --transport local`, `… | rename link preprod`. Commands
  that take nothing from the pipe — `connect host`, `link host`, `test host`, `add link` —
  refuse a piped record before anything runs: `E0201 `connect host` takes nothing from the
  pipe: name the host — `connect host <name>``.

## Recipes

```text
# see the feature without a server
link host loop --transport local
enter link loop
get process | sort memory desc | take 5
leave

# what is listening on the database box
link host prod-db
enter link prod-db
get socket --listening | select local.port protocol
leave

# record a box now, connect later
add link staging --host 10.4.2.20 --transport ssh
get link | where state == "defined"

# is the box up, and what does its agent offer
test host prod-db | select reachable agent providers

# compare two machines
link host a
link host b
enter link a
get service | where state == "failed" | count
leave
enter link b
get service | where state == "failed" | count
leave
```

---

Next: [Plugins (KUANG/11)](Plugins-KUANG-11).
