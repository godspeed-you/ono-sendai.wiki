# Remote Links

A link makes another machine a *place*. `get process` on the far side is the same command, the
same schema and the same code path it was locally — the values just arrive stamped with which
machine observed them.

| Command | Status |
|---|---|
| `link host` | works |
| `get link` | works |
| `enter link` | works |
| `leave` | works |
| `get host`, `test host`, `connect host`, `trace host`, `watch host` | declared |
| `detach link`, `add/remove/set/rename link`, `watch link`, `trace link` | declared |

## Making one

```text
local://~ > link host prod-db
linked prod-db (ssh): process file dir user group env mount filesystem interface route neighbor socket connection service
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
linked loop (local): process file dir user group env mount filesystem …
```

`--transport local` spawns *this very binary* as `ono --agent` over a pipe pair. Everything
below — negotiation, mounted providers, provenance, `enter link` — is real; only the network is
absent. It is how the project tests links offline, and it is the fastest way to see the feature
without touching a server.

## Listing and entering

```text
local://~ > get link
loop  local  connected  process file dir user group env mount filesystem …

local://~ > enter link loop
loop:///tmp/onosbx > get process | take 2 | select pid name
PID  NAME
1    systemd
2    kthreadd
loop:///tmp/onosbx > leave
local:///tmp/onosbx >
```

The prompt's first segment is the link. `ono.link/1` is `name`, `transport` (`ssh` or `local`),
`state` (`connected` or `closed`) and `targets`.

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

## What does not work yet

- **Agentless mode.** `--agentless` is declared. Without `ono` on the far side, `link host`
  fails; there is no reduced provider set over plain ssh yet.
- **Mutations across a link.** The mounted remote provider refuses `act` with
  `provider.unsupported` rather than forwarding an action whose arguments it cannot faithfully
  reconstruct. A silently dropped signal on a remote `stop` would be exactly the kind of lie the
  design exists to prevent, so it refuses instead. Reads, watches and traces cross fine.
- **The rest of the family.** `get host`, `test host`, `detach link`, `rename link` and friends
  are declared only.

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
