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
| `get peer-key` | works — *new in v0.6.6*; this shell's own identities by fingerprint |
| `map links --depth 2`, `map links --connections`, `follow host --resolve` | works — *new in v0.6.6*; a second hop, and which linked host a connection reaches |
| `--agentless` | works — *new in v0.4*; a reduced provider set that really reads a machine with no `ono` on it |
| `plan` inside `enter link` | works — *new in v0.6*; a change plan frozen through the link and applied only there |

Every command of the family runs, as of Ono 0.8.0. What is still shallow is listed honestly at
the end of the page.

## Making one

```text
local://~ > link host prod-db
linked prod-db (ssh): 35 targets: job link host host-key client-key peer-key process signal and 27 more
```

That line is the negotiation result: the transport, how many targets the far end offered, and the
first of them; `get link` lists them all. What happened underneath:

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
linked loop (local): 35 targets: job link host host-key client-key peer-key process signal and 27 more
local://~ > get link | select targets | to json
[{"targets":["job","link","host","host-key","client-key","peer-key","process","signal","file","dir","user","group","env","mount","filesystem","device","kernel","cgroup","namespace","package","package-source","package","package-source","container","image","interface","address","route","neighbor","socket","connection","journal","log","dns","port","service","session"]}]
```

The count is of distinct targets. The list in `get link`'s `targets` still names `package` and
`package-source` twice in 0.8.0 — 37 entries for 35 targets. The duplicates are a defect of the
offer's assembly and carry no meaning; each target is offered once in substance.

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
`providers`, the trust fields of the last section — `transport_fingerprint`,
`transport_trust`, `authenticated`, `authorized`, `runtime_user`, `runtime_uid`,
`runtime_elevated` — the clock estimate, and *(new in v0.6.6)* `streams`, the streams the link
carries at that moment (`[]` for an idle agent link). So `get link | where state == "connected" | count` is an ordinary pipeline.

Since v0.7 the prompt says when the far side went away: a link frame whose connection died reads
`loop disconnected://~ >`, and the link segment is never dropped when the prompt runs short of
width. Inside a link frame, Tab offers no value and no path of *this* machine — the command runs on
the far host, and only this machine's providers could be asked — and the second Tab says so
(ADR-1230, ADR-1294). Type the value, or read it with `get <target>` on the far side.

The shell's own records keep answering inside a frame: `get job`, `get link`, `get host`,
`get host-key`, `get client-key` and `get peer-key` are about this session, and answer from it. What
the agent account's shell holds — its plugins, capability grants, permissions, audit, assistants,
models and findings — is not served over a link since v0.7.1: `get plugin` inside a frame is
`Ono-Sendai-E0102 resolve.target_not_found` ("no provider answers `plugin`"). Ask in a shell on
that host.

## Hosts are objects too

`get host` enumerates the hosts the shell knows about, with where each came from:

```text
local://~ > get host
NAME     ADDRESS    SOURCE      LINK  TRANSPORT  REACHABILITY
prod-db  10.4.2.13  ono         null  null       unknown
devbox   10.4.2.11  ssh-config  null  null       unknown
loop     null       link        loop  local      reachable
```

Three sources feed it: your `~/.ssh/config` (`ssh-config`, with `user` and `port` where the
file sets them), the shell's own host file (`ono`, written by `add host` to
`~/.config/ono/hosts.json`), and the links currently held (`link`).

`REACHABILITY` *(new in v0.6.6)* is what the link this session holds to the host says right now:
reading the table probes every held agent link side by side, waits at most 2 s, and reuses a
measurement for 5 s. A frozen peer whose connection stays open is `unreachable`; a host without a
held link is `unknown`, because **nothing is dialled** — `test host` is what dials. `to json` adds
`reachability_reason` and `reachability_since`:

```text
local://~ > get host | where name == "loop" | select reachability reachability_reason | to json
[{"reachability":"reachable","reachability_reason":"a probe of the link `loop` was answered"}]
```

Editing the shell's own list is a mutation with an `ActionResult` row:

```text
local://~ > add host prod-db --address 10.4.2.12
TARGET               OPERATION     STATUS   CHANGED  DURATION
ono.host/1[prod-db]  ono.host.add  success  true        687us
local://~ > set host prod-db --address 10.4.2.13 | select status changed | to json
[{"status":"success","changed":true}]
local://~ > remove host prod-db | select status | to json
[{"status":"success"}]
```

`test host` runs the handshake and reports what it negotiated, without keeping anything:

```text
local://~ > test host loop
HOST  PORT  PROTOCOL  REACHABLE  DURATION  ERROR
loop  null  ono       true            2us  null
local://~ > test host loop | select agent protocol_version | to json
[{"agent":"ono/0.8.0","protocol_version":1}]
```

A host that cannot be reached is a structured refusal, after ssh has said its piece:

```text
local://~ > test host nowhere.invalid --timeout 2s
ssh: Could not resolve hostname nowhere.invalid: Name or service not known
ono: error: Ono-Sendai-E0601 remote.unreachable the remote link is not available: the peer closed the link without answering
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
that actually observed the record, not the last hop. At a terminal, a table whose rows came from
more than one link ends with one `provenance:` line naming where they came from (v0.7).

An unavailable provider on the far side is mounted too, marked unavailable with its reason, so
"the remote has no systemd" stays distinguishable from "there are no services".

## Watching and tracing a link

`watch link` and `watch host --every 1s` stream `ono.link-event/1` / `ono.host-event/1` events.
Since v0.6.6 `watch host` reports **reachability through the held link**: each poll reads the host
table, which probes the link, and a transition — `reachable` to `unreachable` and back — is one
`changed` event. Probing is bounded: at most one probe per link per 5 s, whatever `--every`
says, and a host without a held link stays `unknown`.

```text
local://~ > watch host loop --every 1s | take 1 | select kind host.reachability | to json
[{"kind":"snapshot","reachability":"reachable"}]
```

`trace host` and `trace link` draw what the link offers, and since v0.6.6 `trace link` also draws
the streams the link is carrying, each an `ono.link-stream/1` the link `carries` — here a `watch`
running in the background inside the link:

```text
local://~ > trace link loop
link/loop
+-- carries -> loop #3 subscribe process
+-- carries -> loop #4 query process
+-- offers -> linux.procfs
+-- offers -> linux.fs
+-- offers -> linux.nss
…
```

### Latency, last seen, and the same machine twice

`look` at the local root lists the links the session holds *(new in v0.6.4)*:

```text
local://~ > look
SYSTEM / example   local

 exits
   COMPUTE        4
   …

 links
   loop           connected     343us  same host as loop2
   loop2          connected     429us  same host as loop
```

The figure is a **latency measured when the view is drawn** (v0.6.6): `look` at a root and
`map links` send every connected agent link a probe frame (`ono.link.probe/1`, 16 bytes out,
twelve back), side by side, each within 2 s, and reuse a measurement for 5 s. An idle shell sends
nothing. `same host as` names another link that reaches the same machine. The values behind the
view are `ono.link-place/1`: `round_trip` (the handshake's figure, which `look` prints as
`<n> at handshake` only where no probe answered), `last_seen`, `same_host_as` (an empty list where
no other link reaches that machine), `latency`, `latency_measured_at` and `latency_status`
(`measured`, `timed_out`, `not_offered`, `unavailable`). An agent older than v0.6.6 reads
`not_offered`.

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
   identity     operator

MUTATION
   stage        1. stop process 1
   operation    signal TERM
   targets      null | stream<ono.process/1>
   risk         mutate + remote
   privilege    conditional
```

`risk mutate + remote` is the line to read twice. The same context is part of the structured
plan: `(explain get process) | to json` inside a link carries `context` with `host`, `link`,
`transport`, `mode` and `identity`. Since v0.7.1, `explain` inside a link frame runs nothing on the
far host to find an adapted command's version.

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
ono: error: Ono-Sendai-E1716 change.precondition_failed plan 477f is about host loop, and the session stands on this machine
  help: v0.6 §29.1 and §14.4: provider calls go where the session stands, so `apply` would reach this machine with actions frozen for host loop. `enter link loop` first. Nothing was changed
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
ono: error: Ono-Sendai-E0401 provider.unavailable `env` cannot be answered here — remote.agentless: this link is agentless (spec §21.3): it reads the far side with standard commands, and `env` needs the Ono agent of spec §21.4
  help: the provider exists but the system it reads is not present. This is not the same as there being none of the thing you asked for.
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
   identity     operator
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
sha256:f10bdf88293b78e74253ad50056e1d9fe2ef168a02aca29365b56f46431089d8
ono --agent --listen 127.0.0.1:7734
```

The agent says on start-up what it will do with a connection, and the ceilings it enforces:

```text
ono: listening on 127.0.0.1:7734
ono: host key sha256:f10bdf88293b78e74253ad50056e1d9fe2ef168a02aca29365b56f46431089d8
ono: authorization store /home/operator/.config/ono/authorized_clients
ono: authorized clients 0
ono: no client is authorized yet, so every connection will be refused after the cryptographic handshake (v0.4.1 section 11.2). `add client-key <fingerprint>` authorizes one to observe (section 9.4)
ono: maximum connections 32
ono: maximum connections per client 4
ono: maximum pending handshakes 16
ono: maximum unread answers per connection 1024
ono: write deadline 30s
ono: handshake timeout 10s
```

### The listening agent reads your configuration *(v0.6.6)*

Before it binds, `ono --agent --listen` reads `/etc/ono/config.ono`, your own `config.ono` (or the
file `--config` names) and the `ONO_*` environment, in that order of precedence as the shell
does, and enforces the `limits.remote_*` ceilings they set. The figure in the file, the figure
`inspect limits` reports, the figure the summary prints and the figure the listener enforces are
one number. **Any configuration problem stops it before it opens a socket** — an unknown key, a
file that does not parse, a value out of range, in any layer, a broken `/etc/ono/config.ono`
included:

```text
$ ono --agent --listen 127.0.0.1:7734
ono: error: Ono-Sendai-E0202 type.unknown_field there is no setting `no.such.key`
  help: `get config` lists every setting
ono: not listening: the configuration has 1 problem(s), and an agent does not open a socket on ceilings it could not read (v0.4.1 section 55.2)
ono: /home/operator/.config/ono/config.ono: there is no setting `no.such.key`
ono: fix the setting named above, or start with `ono --no-config --agent --listen` to leave the configuration files out deliberately (the `ONO_LIMITS_REMOTE_*` variables still apply)
```

`--no-config` before `--agent` leaves the files out and still applies `ONO_LIMITS_REMOTE_*`. The
two lines `maximum unread answers per connection` and `write deadline` are fixed protocol bounds,
not settings. `--host-key <path>` points the agent at another key file; since v0.6.6 the summary
says when that key and the link identity differ, or that the link identity could not be read to
compare.

### Pinning, and being authorized

An unpinned host is refused, and **nothing is recorded** as a side effect of the attempt:

```text
local://~ > link host 127.0.0.1:7734 --transport tcp
ono: error: Ono-Sendai-E0702 safety.policy_denied 127.0.0.1 is not in the trust store, and this link only uses pinned hosts
  help: the host presented sha256:f10bdf88293b78e74253ad50056e1d9fe2ef168a02aca29365b56f46431089d8. If that is the right key, trust it deliberately before connecting; nothing was recorded.
local://~ > get host-key | to json
[]
```

Pin it deliberately, having checked the fingerprint by some other means. The handshake now
succeeds — and the agent still refuses, because nobody on its side has authorized this client:

```text
local://~ > add host-key 127.0.0.1 --fingerprint sha256:f10bdf88… | select status changed | to json
[{"status":"success","changed":true}]
local://~ > link host 127.0.0.1:7734 --transport tcp
ono: error: Ono-Sendai-E1202 remote.unauthorized the client sha256:9bb908366fc12411bebe082ed7bc3435c6af19231a2ac8ea7150533a020e2436 is authenticated and is not authorized on this host, where no client is authorized yet
  peer_fingerprint: sha256:9bb908366fc12411bebe082ed7bc3435c6af19231a2ac8ea7150533a020e2436
  store_present: false
  help: holding a private key proves who you are, never that the operator wants you here (v0.4.1 section 9.1). `ono --print-peer-key` prints the fingerprint to send them; on the agent's host, `add client-key <fingerprint>` authorizes it to observe.
```

The refusal carries the **details its census row lets cross the wire** (v0.6.6): `peer_fingerprint`
and `store_present` here — `false` when the agent's store names nobody, so an emptied store reads
as empty — `ceiling` and `limit` for `Ono-Sendai-E1501 remote.connection_limit`, `timeout_ms` for
`Ono-Sendai-E1502` (a late hello), and `denied_because`. Those two are `retryable: true`; every
other refusal is not. A refused peer is never told where the agent keeps its store.

The client's own fingerprint is what `ono --print-peer-key` prints, and `get peer-key` lists this
shell's identities — `link_identity.pem`, and a legacy `host_key.pem` where one is left — without
ever creating one:

```text
local://~ > get peer-key
ROLE           FINGERPRINT                                 SAME_AS_LINK_IDENTITY
link_identity  sha256:9bb908366fc12411bebe082ed7bc3435...  true
```

Hand the fingerprint to the agent's operator over a channel you already trust, and on the agent's
host:

```text
local://~ > add client-key sha256:9bb90836… --label laptop
TARGET                            OPERATION           STATUS   CHANGED  DURATION
{fingerprint: sha256:9bb90836...  ono.client-key.add  success  true          3ms
local://~ > get client-key
FINGERPRINT                                             LABEL   OBSERVE  ACTIONS
sha256:9bb908366fc12411bebe082ed7bc3435c6af19231a2a...  laptop  true     []
```

A label is one word since v0.7.1 — no whitespace, no control character, no `=`, no leading `#` —
and so are a pinned host's name and algorithm; anything else is refused before the store is
touched:

```text
local://~ > set client-key sha256:9bb90836… --label 'my laptop'
ono: error: Ono-Sendai-E0201 type.mismatch the label "my laptop" contains whitespace, so it cannot be stored as one field
  help: a label, a host name and a key algorithm are each one word in the store's line: no whitespace, no control characters, no `=`, and no leading `#`. Nothing was written.
```

Then the link is made over the authenticated transport:

```text
local://~ > link host 127.0.0.1:7734 --transport tcp; get link | select transport mode state authenticated transport_trust | to json
linked 127.0.0.1:7734 (tcp): 34 targets: job link host host-key client-key peer-key process signal and 26 more
[{"transport":"tcp","mode":"agent","state":"connected","authenticated":true,"transport_trust":"pinned"}]
```

`transport_trust` is `pinned` or `unauthenticated` — the second for ssh and local links, where Ono
verified no key itself. (`newly_pinned`, which no released Ono ever produced, left the schema in
v0.6.6.)

### What an authorized client may do

`add client-key` grants **observation** and nothing else, and since v0.7.1 observation excludes
file content and environment values. Over that link, `read file` and `tail file` are refused, and
`env` is not offered at all — 34 targets above, where the local link offered 35:

```text
127.0.0.1:7734://~ > read file /etc/hostname
ono: error: Ono-Sendai-E1203 remote.capability_denied remote client sha256:9bb908366fc12411bebe082ed7bc3435c6af19231a2ac8ea7150533a020e2436 is authenticated but not authorized for `file.read`, so `read file` is refused: observing a machine does not include the content of its files or the values of its environment
  peer_fingerprint: sha256:9bb908366fc12411bebe082ed7bc3435c6af19231a2ac8ea7150533a020e2436
  requested_capability: file.read
  denied_because: read_not_granted
  connection_id: conn-2
  help: on the agent's host, `set client-key <fingerprint> --allow file.read` grants this read (ADR-1416). `--allow` replaces the allowlist, so name every capability the client keeps.
```

Grants are exact capability ids, one per `--allow` (repeatable since v0.6.6; the comma form
`--allow "a,b"` is still accepted, and `--allow ""` clears the list). `--allow` **sets** the list,
so name everything the client keeps in the one command:

```text
local://~ > set client-key sha256:9bb90836… --allow file.read --allow env.read | select status changed | to json
[{"status":"success","changed":true}]
local://~ > get client-key | select label observe actions | to json
[{"label":"laptop","observe":true,"actions":["env.read","file.read"]}]
```

Even then an agent serves a secret-named variable as `<redacted>`, under every grant — a name
containing `PASSWORD`, `TOKEN`, `SECRET`, `API_KEY`, `CREDENTIAL`, `PASSWD`, `PASSPHRASE`,
`PRIVATE_KEY`, `_PWD`, `AUTH`, `DSN` or `COOKIE`, in any case, or a value holding a URL with
credentials. `SSH_AUTH_SOCK` and `XAUTHORITY` are withheld too; `PWD` and `OLDPWD` are served:

```text
127.0.0.1:7734://~ > get env | where name == 'MY_API_TOKEN' or name == 'LANG' | select name value
NAME          VALUE
LANG          de_DE.UTF-8
MY_API_TOKEN  <redacted>
```

Over a link an agent reads at most one frame (1 MiB) into `read file`'s value, refusing a larger
file with `resource.byte_limit`, keeps `tail file`'s window to 1 MiB, and refuses to `read` or
`tail` a FIFO (`provider.unsupported`). An agent older than v0.7.1 still serves file content and
environment values to every observer; only upgrading the agent closes that.

An action is granted the same way — `set client-key sha256:… --allow service.manage`. `remove
client-key` revokes: the client's next connection is refused, and the agent ends its open sessions
and closes their sockets within about a second (it re-reads its store about once a second). A
narrowed grant applies to the client's next connection; to cut an open one off, remove the key and
wait for the agent's audit record of the ended connection (`connection.disconnected …
error_code=remote.unauthorized`) before adding it back — adding it back sooner keeps the open
session with its old grant — or restart the agent.

### The two stores

Pins live in `~/.config/ono/trusted_hosts`, authorizations in `~/.config/ono/authorized_clients`;
this host's own key is `~/.config/ono/link_identity.pem` (it was `host_key.pem` before v0.4.1, and
is copied over once, never deleted). Both stores are plain, strictly parsed files, and a malformed
line refuses the whole file, which is never read as empty. Since v0.6.6 both are written one way:
under a lock on the configuration directory, re-read under it, written to a fresh `0600`
temporary, synced and renamed into place — a leftover temporary, or a link planted at its name, is
removed and never followed. Two shells no longer undo each other's pins or revocations; a store
that cannot be read refuses the update and is left as it was; and a lock another process holds for
more than 3 s refuses the update with `Ono-Sendai-E0305 io.busy`, naming the directory.

A *different machine* answering for the same host is refused with `Ono-Sendai-E0603
remote.host_key_changed`. Re-trusting after a key really changed is `set host-key <host>
--fingerprint sha256:…` — a separate, deliberate command, because a changed key is
indistinguishable from an interception. `remove host-key` forgets one.

### What a listening agent bounds

The ceilings come from configuration; the rest are fixed bounds of the protocol:

- **One handshake deadline** (`limits.remote_handshake_timeout_ms`, 10 s) runs from accept for TLS
  and the hello together. A peer that completed TLS and sent no hello in time receives
  `Ono-Sendai-E1502 remote.handshake_timeout`; one still inside TLS is closed at the deadline.
- **An unknown key is refused at once** (v0.6.6): a key the store does not list — or any key while
  the store cannot be read — gets `E1202` as soon as TLS says who it is, without waiting for its
  hello, and gives its pending slot back. Fresh keys that never say hello lock nobody out.
- **One source may hold at most four pending handshakes** (v0.7.1) — a source is an IPv4 address
  or an IPv6 /64 — and a peer that sends nothing for two seconds is closed. The global ceiling,
  `limits.remote_pending_handshakes` (16), is unchanged.
- **A peer that leaves 1,024 answers unread** loses the connection with
  `Ono-Sendai-E0602 remote.protocol_mismatch` and a `connection.limit_denied` audit line; a client
  that reads what it asks for, or cancels streams, is unaffected.
- **A write that makes no progress for 30 s** ends the session with `remote.unreachable`; at the
  client the link fails, every open stream with it.
- **An opening the agent cannot read** is refused as `E0602` and audited.

The audit lines go to the agent's standard error, one `ono-audit event=… key=value …` line per
event. Since v0.7.1 a value that is not a plain token is quoted —
`requested_capability="get process"` — so a peer's text cannot forge a field; a script that splits
the line on spaces has to honour the quotes.

Over stdio (`ssh host ono --agent`), an agent that refuses a caller which never said hello writes
the `E1502` refusal on standard output and exits 0 since v0.6.6; a caller that hangs up before its
hello still gives status 1.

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

`map links` draws this host beside the ones you hold links to; see [The Map](The-Map). Since
v0.6.6 it reaches further. What it adds is drawn as a report, and nothing is dialled on your
behalf:

- **`map links --depth 2`** asks each connected agent link for *its* link table
  (`ono.link.links/1`, at most 32 peers, 5 s each, 64 entries each) and draws the far links as
  `inferred` edges with the far side's own claim beside them; the map's `federation` says what each
  link answered. An agent authorizes that request as it authorizes `get link`. A third hop is
  refused — an agent never asks its own peers on a caller's behalf:

  ```text
  local://~ > map links --depth 3
  ono: error: Ono-Sendai-E0201 type.mismatch `map links --depth` is 1 or 2, not 3
    help: a linked host tells about the links it holds; it asks nobody further on your behalf, so a third hop is never drawn (ADR-1097)
  ```

- **`map links --connections`** reads each far side's socket and address tables and draws
  `connection.reaches_host` edges, on graded evidence: the far side holding the mirror of a
  connection is `strong`, the remote address being one of the far side's addresses `inferred`, and
  evidence that fits several links is `ambiguous` and draws nothing.
- **`follow host --resolve`** from a connection on this host correlates that one connection the
  same way and, on a unique verdict, crosses to the linked host's root, saying the confidence and
  evidence on the diagnostic stream. Several candidates are `spatial.ambiguous_selector` naming
  them all, no evidence is `spatial.no_relation`; without `--resolve`, `follow host` refuses and
  names it. A connection place's `hosts` exit says the same: "available on request".

A listening agent can hold links of its own for a second hop to report:
`ono --agent --listen <addr> --link <name>=<host:port>` (repeatable, at most 64, TCP only) dials
next hops its own trust store pins and whose agents authorize it, after the configuration has been
validated. A shell keeps at most 2,048 hosts it knows only from such reports, forgetting the oldest
first, never the one it stands on or one a pin or bookmark lies under.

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

- **`get link` lists `package` and `package-source` twice** (see *Trying it without a network*).
  Count distinct targets if you script against the list; the `linked` line's count already is.
- **`map links --connections` has no real two-host proof** (ADR-1098): the grading is proven
  against far sides whose tables a test writes. A far side can supply false evidence like any
  other; the edge keeps its provenance. Two links whose far agents run this machine's boot both fit
  a loopback connection, so `follow host --resolve` from one is refused as ambiguous, by design.
- **Agent-held links (`--link`) are TCP only.**
- **A peer that never completes TLS** holds a pending-handshake slot for the handshake timeout and
  is closed without an Ono code — it has no authenticated channel to be told anything over. The
  levers are `limits.remote_pending_handshakes` and `limits.remote_handshake_timeout_ms`.
- **The write deadline is on progress, with no overall bound**: a peer that accepts a byte every
  29 s holds the writer for as long as it does, within the queue bound.
- **Completion inside a link frame offers no values** (ADR-1230): the link protocol has no
  completion query yet.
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

# which held links still answer, without dialling anything
get host | where reachability != "unknown" | select name reachability reachability_reason

# pin a host before you ever link it, and get yourself authorized there
add host-key prod-db --fingerprint sha256:0364c7e7…
ono --print-peer-key                  # send this to prod-db's operator
link host prod-db --transport tcp

# on the agent's host: authorize a client to observe, then to restart services
# and read files and environment values (--allow sets the whole list)
add client-key sha256:… --label laptop
set client-key sha256:… --allow service.manage --allow file.read --allow env.read

# how fast is each link, and what do the linked hosts link to
look
map links --depth 2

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
