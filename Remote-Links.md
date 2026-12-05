# Remote Links

A link makes another machine reachable. `get process` on the far side is the same command, the
same schema and the same code path it was locally — the values just arrive stamped with which
machine observed them.

Since v0.4 a linked host is also a **place** in the literal sense: it has a root of its own,
`jump` crosses to it, and `map links` draws the federation. See
[Spatial Navigation](Spatial-Navigation).

| Command | Status |
|---|---|
| `link host`, `get link`, `enter link`, `leave` | works |
| `get host`, `add/set/remove host`, `test host`, `connect host`, `trace host`, `watch host` | works |
| `detach link`, `add/set/rename/remove link`, `watch link`, `trace link` | works |
| `get/add/set/remove host-key` | works — *new in v0.4*; which machines this shell links to |
| `get/add/set/remove client-key` | works — *new in v0.4.1*; which clients a listening agent here accepts |
| `ono --print-peer-key` | works — *new in v0.4.1*; this shell's own link fingerprint, to hand to an agent's operator |
| `--agentless` | works — *new in v0.4*; a reduced provider set that really reads a machine with no `ono` on it |
| `plan` inside `enter link` | works — *new in v0.6*; a change plan frozen through the link and applied only there |

Every command of the family runs, as of Ono 0.6.3. What is still shallow is listed honestly at
the end of the page.

## Making one

```text
local://~ > link host prod-db
linked prod-db (ssh): process signal file dir user group env mount filesystem device package …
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
linked loop (local): job link host host-key client-key process signal file dir user group env mount filesystem device package package-source package package-source container image interface route neighbor socket connection journal log job link host host-key client-key plugin capability permission audit assistant model finding dns port service session
```

Read that list once with care: in 0.6.3 several targets still appear twice (`job`, `link`, `host`,
`host-key`, `client-key`, `package`, `package-source`), in this line and in `get link`'s
`targets`. The duplicates are a defect of the offer's assembly and carry no meaning; each target
is offered once in substance.

`--transport local` spawns *this very binary* as `ono --agent` over a pipe pair. Everything
below — negotiation, mounted providers, provenance, `enter link` — is real; only the network is
absent. It is how the project tests links offline, and it is the fastest way to see the feature
without touching a server.

## Listing and entering

```text
local://~ > get link
NAME  HOST  TRANSPORT  MODE   STATE      TARGETS
loop  loop  local      agent  connected  [job, link, host, host-key, client-k...

local://~ > enter link loop
loop://~ > get process | take 2 | select pid name
PID  NAME
  1  systemd
  2  kthreadd
loop://~ > leave
local://~ >
```

The prompt's first segment is the link. `get link` is a `stream<ono.link/1>` like any other
table — `name`, `host`, `transport` (`ssh`, `tcp` or `local`), `mode` (`agent` or `agentless`),
`state` (`defined`, `connected`, `closed`) and `targets`; `to json` adds `protocol`, the negotiated
`providers`, and the trust fields of the last section: `transport_fingerprint`,
`transport_trust`, `authenticated`, `authorized`, `runtime_user`, `runtime_uid`,
`runtime_elevated` and the clock estimate. So `get link | where state == "connected" | count` is an ordinary pipeline.

## Hosts are objects too

`get host` enumerates the hosts the shell knows about, with where each came from:

```text
local://~ > get host
NAME     ADDRESS    SOURCE      LINK  TRANSPORT
prod-db  10.4.2.13  ono         null  null
devbox   10.4.2.11  ssh-config  null  null
```

Three sources feed it: your `~/.ssh/config` (`ssh-config`, with `user` and `port` where the
file sets them), the shell's own host file (`ono`, written by `add host`), and the links
currently held (`link`). Editing the shell's own list is a mutation with an `ActionResult` row:

```text
local://~ > add host prod-db --address 10.4.2.12
TARGET               OPERATION     STATUS   CHANGED  DURATION
ono.host/1[prod-db]  ono.host.add  success  true        687us
local://~ > set host prod-db --address 10.4.2.13 | select status changed | to json
[{"changed":true,"status":"success"}]
local://~ > remove host prod-db | select status | to json
[{"status":"success"}]
```

`test host` runs the handshake and reports what it negotiated, without keeping anything:

```text
local://~ > test host loop
HOST  PORT  PROTOCOL  REACHABLE  DURATION  ERROR
loop  null  ono       true            2us  null
local://~ > test host loop | select agent protocol_version | to json
[{"agent":"ono/0.6.2","protocol_version":1}]
```

A host that cannot be reached is a structured refusal, after ssh has said its piece:

```text
local://~ > test host nowhere.invalid --timeout 2s
ssh: Could not resolve hostname nowhere.invalid: Name or service not known
ono: Ono-Sendai-E0601 remote.unreachable the remote link is not available: the peer closed the link without answering
```

## Link definitions: recorded, not connected

`add link` records a link without establishing it; `set link` and `rename link` change the
record; `remove link` forgets it — and tears the link down if it is up:

```text
local://~ > add link staging --host 10.4.2.20 --transport ssh
TARGET           OPERATION     STATUS   CHANGED  DURATION
{name: staging}  ono.link.add  success  true          2us
local://~ > set link staging --transport local; rename link staging preprod; get link
TARGET           OPERATION     STATUS   CHANGED  DURATION
{name: staging}  ono.link.set  success  true          1us
TARGET           OPERATION        STATUS   CHANGED  DURATION
{name: staging}  ono.link.rename  success  true          1us
NAME     HOST       TRANSPORT  MODE   STATE    TARGETS
preprod  10.4.2.20  local      agent  defined  []
```

`state: defined` with an empty target list is the tell: nothing has been negotiated yet.

## Detach keeps, remove tears down, connect is one-shot

```text
loop://~ > detach link loop
TARGET        OPERATION        STATUS   CHANGED  DURATION
{name: loop}  ono.link.detach  success  true          2us
local://~ > get link | select name state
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
[{"provenance":{"provider":"linux.procfs","observed":"2026-10-05T06:58:17.230352542Z","source":"/proc/1/stat + /proc/1/status + /proc/1/cmdline + /proc/1/cgroup","link":"loop","schema":"ono.process/1","confidence":null}}]
```

The provider id stays the *remote* provider's — `linux.procfs` is who produced the record — and
the machine appears where it belongs, in `link`. `confidence` is `null` for an observed record; it
carries a value where a provider composed or inferred what it reports. On a chained link the origin stays the machine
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
|   +-- offers -> linux.mountinfo
|   +-- offers -> linux.sysfs
|   +-- offers -> linux.packages
|   +-- offers -> linux.packages.rpm
|   +-- offers -> container-engine
…
```

`watch host` polls reachability on the interval you give it; it does not probe the host
between polls.

## Mutations cross the link, and `explain` says so

A mutation inside a link runs on the far side and answers with the same `ActionResult` rows it
would locally — here a pid nothing answers to:

```text
loop://~ > stop process 4000000
TARGET                  OPERATION         STATUS  CHANGED  DURATION
ono.process/1[4000000]  ono.process.stop  failed  false         1ms
```

Before you run one, `explain` inside a link adds two blocks the local plan does not have:

```text
loop://~ > explain stop process 1
PIPELINE
1. stop process 1
   command      ono.process.stop
   provider     linux.procfs
   capability   process.signal
   input        null | stream<ono.process/1>
   output       stream<ono.action-result/1>
   streaming    yes
   privilege    conditional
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

## Change plans over a link *(v0.6)*

Inside `enter link`, `plan` freezes its targets through the link's providers and records the link
as their host (ADR-0848). Such a plan applies, protects, verifies, rebases and resumes only inside
that link. Anywhere else it is refused, naming the host:

```text
loop://~ > plan stop process 912727
PLAN / 477f  rev 1  sealed
…
protection
  UNPROTECTED !
…
  not covered
    sleep - §34: live sessions and in-flight connections are not restored by...
    loop - no recovery provider of this build runs on the far side of a link,...
…
PLAN NOT EXECUTED
loop://~ > leave
local://~ > apply 477f --accept-risk --accept-irreversible --confirm
ono: Ono-Sendai-E1716 change.precondition_failed plan 477f is about host loop, and the session stands on this machine
  v0.6 §29.1 and §14.4: provider calls go where the session stands, so `apply` would reach this machine with actions frozen for host loop. `enter link loop` first. Nothing was changed
```

Protection is analysed per host, and the plan says plainly that no recovery provider of this
build runs on the far side. An action whose link drops before it answers is `UNKNOWN` and the plan
stays `applying`; `recover` says which host it cannot proceed on. A plan that would stop the
interface a network link leaves by is CRITICAL. A *file* or *directory* plan inside a link is
refused, because its path would be resolved against this machine. See
[Changing Things](Changing-Things).

## Capabilities cross the link typed

The handshake carries each capability with its risk and elevation, not just its name. A remote
`process.signal` arrives as a mutation requiring elevation, exactly as the remote declared it —
a remote mutation must never look like a read. A risk level a build does not recognise decodes
as *destructive*: an unintelligible claim is over-stated, never under-stated.

## Agentless: a machine with no `ono` on it

`--agentless` is a real fallback since v0.4, not a flag that records an intention. The far side
is read with **standard commands**, decoded through the v0.3 adapter layer:

```text
local://~ > link host tb --transport local --agentless
linked tb (local, agentless): process filesystem
```

Two targets, and that line is the whole promise. The reduced set is *structural*, not a
sentence in a message — a target the agent would answer is refused **by name**, never emptied:

```text
local://~ > enter link tb
tb://~ > get env
ono: Ono-Sendai-E0401 provider.unavailable `env` cannot be answered here — remote.agentless: this link is agentless (spec §21.3): it reads the far side with standard commands, and `env` needs the Ono agent of spec §21.4
  the provider exists but the system it reads is not present. This is not the same as there being none of the thing you asked for.
```

`get link` names the mode and what the mode can answer, and `explain` says so before anything
runs:

```text
local://~ > get link | select mode targets | to json
[{"mode":"agentless","targets":["process","filesystem"]}]

tb://~ > explain get process
PIPELINE
1. get process
   …

EXECUTION CONTEXT
   link         tb (remote)
   transport    local
   mode         agentless — a reduced provider set over standard commands (spec §21.3)
   answers      process filesystem
   identity     william
```

The records it does return are real, and they say exactly which command on which host produced
them:

```text
tb://~ > get filesystem | take 1 | inspect | select provenance | to json
[{"provenance":{"provider":"adapter:org.ono.compat.coreutils.df","observed":"2026-10-05T06:58:33.794892339Z","source":"df --block-size=1 --output=source,fstype,size,used,avail,target","link":"tb","schema":"ono.filesystem/1","confidence":null,"adapter":"org.ono.compat.coreutils.df","adapter_version":"0.1.0","executable":"df","executable_version":null,"user_invocation":"df --block-size=1 --output=source,fstype,size,used,avail,target","actual_invocation":"df --block-size=1 --output=source,fstype,size,used,avail,target","decoder":"lines","stability":"stable","exactness":{"available":"normalized","size":"normalized","used":"normalized"},"limits":["`uuid` is not reported by df","`label` is not reported by df","`read_only` is not reported by df","`device_number` is not reported by df","`device` is not reported by df"]}}]
```

`test host` names the far side for what it is — `agentless (Linux x86_64)`, protocol version
`null`, providers `["remote.agentless"]` — rather than claiming an agent it does not have.

## Host keys: trust is an act

A transport that can certify its peer now does. An agent prints the fingerprint a person pins
it by:

```bash
ono --agent --print-host-key
sha256:0364c7e782d9706d79b0a8028fd069c94eecef9bac182ca51e5a347e4f9e8803
ono --agent --listen 127.0.0.1:7734
```

The agent says on start-up what it will do with a connection:

```text
ono: listening on 127.0.0.1:7734
ono: host key sha256:0364c7e782d9706d79b0a8028fd069c94eecef9bac182ca51e5a347e4f9e8803
ono: authorization store /home/william/.config/ono/authorized_clients
ono: authorized clients 0
ono: no client is authorized yet, so every connection will be refused after the cryptographic handshake (v0.4.1 section 11.2). `add client-key <fingerprint>` authorizes one to observe (section 9.4)
```

`--host-key <path>` points the agent at another key file; it bypasses the identity checks the
default path gets, and is left open as #201.

An unpinned host is refused, and **nothing is recorded** as a side effect of the attempt:

```text
local://~ > try { link host 127.0.0.1:7734 --transport tcp } catch e { $e | select code name | to json }
[{"code":"Ono-Sendai-E0702","name":"safety.policy_denied"}]
local://~ > get host-key | to json
[]
```

Pin it deliberately, having checked the fingerprint by some other means. The handshake now
succeeds — and the agent still refuses, because nobody on its side has authorized this client:

```text
local://~ > add host-key 127.0.0.1 --fingerprint sha256:0364c7e7… | select status changed | to json
[{"status":"success","changed":true}]
local://~ > link host 127.0.0.1:7734 --transport tcp
ono: Ono-Sendai-E1202 remote.unauthorized the client sha256:0364c7e782d9706d79b0a8028fd069c94eecef9bac182ca51e5a347e4f9e8803 is authenticated and is not authorized on this host
  holding a private key proves who you are, never that the operator wants you here (v0.4.1 section 9.1). `ono --print-peer-key` prints the fingerprint to send them; on the agent's host, `add client-key <fingerprint>` authorizes it to observe.
```

The client's own fingerprint is what `ono --print-peer-key` prints. Hand it to the agent's
operator over a channel you already trust, and on the agent's host:

```text
local://~ > add client-key sha256:0364c7e7… --label laptop
TARGET                            OPERATION           STATUS   CHANGED  DURATION
{fingerprint: sha256:0364c7e7...  ono.client-key.add  success  true          3ms
local://~ > get client-key
FINGERPRINT                                             LABEL   OBSERVE  ACTIONS
sha256:0364c7e782d9706d79b0a8028fd069c94eecef9bac18...  laptop  true     []
```

Then the link is made over the authenticated transport:

```text
local://~ > link host 127.0.0.1:7734 --transport tcp; get link | select transport mode state authenticated transport_trust | to json
[{"transport":"tcp","mode":"agent","state":"connected","authenticated":true,"transport_trust":"pinned"}]
```

`add client-key` grants observation and nothing else. Since Ono 0.7.1, observation does not include file
content or environment values: `--allow file.read` and `--allow env.read` grant those by name. One action at a time is granted by its
exact capability id — `set client-key sha256:… --allow service.manage` — and `remove client-key`
revokes, so the client's next connection is refused and the agent ends its open sessions within
about a second. A narrowed grant applies to the client's next connection; to cut an open one off,
remove the key and wait for the agent's audit record of the ended connection before adding it back
(adding it back sooner keeps the open session with its old grant), or restart the agent. The store is a plain, strictly parsed file,
`~/.config/ono/authorized_clients`; a malformed line refuses the whole file, which is never read as
empty.

A *different machine* answering for the same host is refused with `Ono-Sendai-E0603
remote.host_key_changed`. Re-trusting after a key really changed is `set host-key <host>
--fingerprint sha256:…` — a separate, deliberate command, because a changed key is
indistinguishable from an interception. `remove host-key` forgets one.

Pins live in `~/.config/ono/hosts.json`; this host's own key is `~/.config/ono/link_identity.pem`
(it was `host_key.pem` before v0.4.1, and is copied over once, never deleted).

## Other hosts are places

```text
local://~ > link host testbox --transport local
linked testbox (local): job link host host-key client-key process signal file dir user group env …
local://~ > jump testbox
ono: crossed the link `testbox`; this place is remote, on host testbox
testbox / testbox   testbox

 exits
   COMPUTE        4
   NETWORK        7
   …
```

The linked host's root is distinct from the local one, the crossing is announced in plain text,
and the trail records it. A hostname that is **not** a link is refused rather than resolved —
`jump` opens no connection because a name resembles a known place. That is
`spatial.remote_search = explicit`, and it is the default.

`map links` draws this host beside the ones you hold links to; see [The Map](The-Map).

## Six things a link keeps apart

A link involves six different questions, and the usual way to get remote trust wrong is to answer
one of them and believe you have answered another. Each has its own section here, and each says
what it does **not** settle. The same table is generated from the project's own contract at
[`docs/reference/remote-trust.md`](https://github.com/godspeed-you/ono-sendai/blob/main/docs/reference/remote-trust.md).

### SSH-carried stdio transport

Over `--transport ssh`, OpenSSH authenticated the far host against your own `known_hosts` before
Ono saw a byte, and the far side is `ono --agent` reading a pipe OpenSSH already trusts.

**It does not establish:** anything Ono verified. Ono never sees the key OpenSSH accepted, so the
link has no `transport_fingerprint` and its `authenticated` field is `false` — "peer key visible
to ono: no". Ono reports the trust source rather than borrowing it. There is no client
authorization on this path either: the far side's policy is the SSH account's.

### Direct mutual-TLS transport

Over `--transport tcp`, both ends prove possession of a persistent key over TLS 1.3, before Ono's
own hello. This is the only transport where Ono did the authenticating, and the only one where
`authenticated` is `true` and `transport_fingerprint` names a key.

**It does not establish:** permission. Encryption is not authentication, and authentication is not
authorization — a mutually authenticated client is **still refused until it is authorized**.
There is no flag that turns client authentication off.

### Server host pinning

`add host-key <host> --fingerprint sha256:…` records that this key is that host's. A different
machine answering for the same name is refused with `Ono-Sendai-E0603
remote.host_key_changed`, because a changed key is indistinguishable from an interception.
`set host-key` is the deliberate re-trust; `remove host-key` forgets one.

**It does not establish:** whether *you* may connect. A pin is about the server. It **says nothing
about whether this client may connect**, which is the server's own decision, and nothing about
what you may then do.

### Client authorization

On the agent's host, `add client-key <fingerprint> --label laptop` records that an authenticated
client may connect, and what it may do: observation by default — which since Ono 0.7.1 excludes file content and environment values —
and exactly the capability ids granted by name with `set client-key <fingerprint> --allow <capability>`. This is the only
thing on this list that grants authority. An authenticated client nobody authorized is refused
with `Ono-Sendai-E1202 remote.unauthorized`, and the refusal names its fingerprint so you can
paste it into `add client-key`.

**It does not establish:** identity. **It is not authentication and does not replace it** — an
unauthenticated peer has no identity to authorize. It is also not the capability negotiation: the
agent checks again at dispatch, so a client that constructs a request the offer omitted gains
nothing.

### Runtime user and UID metadata

A link reports what the far side says it is running as — `runtime_user`, `runtime_uid`,
`runtime_elevated`. Useful when reading results: a value observed as root is a different
observation from one observed as a service account.

**It does not establish:** authority. **It grants nothing.** The far side is the one telling you,
and a self-report is not a credential — it is kept in separate fields from the transport identity
for exactly that reason.

### Capability negotiation

`link host` prints the targets the far end offered this connection, and that offer is already
filtered by your authorization: an unauthorized client is not told what it is missing.

**It does not establish:** what is permitted. **The offer is a view of the policy**, never the
policy itself — the agent refuses at dispatch as well. A target appearing in an offer is also not
a promise the provider will answer: a denied door renders as a locked door.

## Security, stated plainly

- Navigation never escalates privilege, and crossing a link is never implicit. Discovery does
  not reach across a link unless you ask.
- Closing a link closes stdin and reaps the child rather than killing it, so the agent gets to
  exit cleanly instead of racing a signal.
- Every trust refusal is a refusal, never a prompt: `BatchMode=yes` is unconditional over ssh,
  and no direct-link failure offers a way past it.

## What is still shallow

- **`watch host` polls; it does not probe.** The events are snapshots of what the shell
  already knows about the host (#219).
- **`trace link` shows the offered providers**, not the multiplexed streams the contract
  promises (#219).
- **`get link` and the `linked` line list several targets twice** (see *Trying it without a
  network*). Count distinct targets if you script against the list.
- **`transport_trust` declares a value no path produces.** `ono.link/1` can spell `newly_pinned`,
  and nothing in this build sets it (#200).
- **The execution context `explain` prints inside a link** is not in the structured
  `ono.execution-plan/1` value (#219).
- **Agentless answers two targets** — `process` and `filesystem`. That is the honest current
  extent of the reduced set, and everything else is refused by name rather than emptied, which
  is the property that matters. It is not the whole of what standard commands could serve.
- The piped forms answer one row per link: `get link | remove link`, `… | detach link`,
  `… | set link --transport local`, `… | rename link preprod`. Commands that take nothing from
  the pipe — `connect host`, `link host`, `test host`, `add link` — refuse a piped record
  before anything runs: `E0201 `connect host` takes nothing from the pipe: name the host —
  `connect host <name>``.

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

# pin a host before you ever link it, and get yourself authorized there
add host-key prod-db --fingerprint sha256:0364c7e7…
ono --print-peer-key                  # send this to prod-db's operator
link host prod-db --transport tcp

# on the agent's host: authorize a client to observe, then to restart services
add client-key sha256:… --label laptop
set client-key sha256:… --allow service.manage

# walk another machine as a place
link host prod-db
jump prod-db
look
near --type listener

# read a box that has no ono on it
link host oldbox --agentless
enter link oldbox
get filesystem | select target size used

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
