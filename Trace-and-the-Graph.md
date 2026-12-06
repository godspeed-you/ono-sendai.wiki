# Trace and the Graph

`trace` is the command that looks most like science fiction and is the least willing to make
anything up. Every edge came from a real observation, and an edge that was only inferred says
so.

**`trace` versus `follow` and `map`.** They read the same relationships and answer different
questions. `trace` produces a *graph value* rooted at one object, for a pipeline to consume.
`follow` *moves you* along one edge. `map` draws the bounded neighbourhood of wherever you are
standing. If you want a document, `trace`; if you want to go there, `follow`; if you want to see
the shape of it, `map`. See [Spatial Navigation](Spatial-Navigation) and [The Map](The-Map).

| Command | Status | Options |
|---|---|---|
| `trace process` | works | `--depth`, `--relations` |
| `trace service` | works | `--depth`, `--relations` |
| `trace socket` | works | `--port` |
| `trace connection` | works | `--remote` |
| `trace file` | works | `--users` |
| `trace user`, `trace mount`, `trace interface`, `trace route` | works | none |
| `trace host`, `trace link` | works | none — see [Remote Links](Remote-Links) |
| `trace container` | works | `--depth`; processes, cgroup, namespaces, mounts and image |

`trace process <pid>` asks for the one process it names *(new in v0.6.4)*: it reads the tree
from the kernel's children lists and asks the provider for those pids only. With 2,330 processes,
`trace process <pid> --depth 1` went from 0.47 s to 0.11 s (ADR-0986).

## Using it

```text
local://~ > trace process 1
process/1 systemd
+-- child -> process/412 systemd-journal
|   +-- parent -> process/1 systemd (already shown)
+-- child -> process/464 systemd-oomd
|   +-- parent -> process/1 systemd (already shown)
…

local://~ > trace process 1 --depth 1
process/1 systemd
+-- child -> process/412 systemd-journal
+-- child -> process/464 systemd-oomd
…
local://~ > get process | where name == "sshd" | trace process
local://~ > trace service ssh.service
local://~ > get socket 22 | trace socket
local://~ > trace file /dev/null
/dev/null
+-- holder -> process/5504 dbus-daemon
|   +-- parent -> process/5482 systemd
…

local://~ > trace user root
root
+-- runs -> process/1 systemd
…

local://~ > trace mount /
/
+-- backed-by -> /dev/sda2
+-- filesystem -> filesystem/5d6c1406-0b18-4cb7-8f0b-2a6aec04847e
+-- root -> process/5504 dbus-daemon
…

local://~ > trace interface lo
lo
+-- route -> route/local
|   +-- via -> lo (already shown)
…
+-- neighbor -> neighbor/0.0.0.0
…
```

`--depth <int>` limits the hops on `trace process`, `trace service` and `trace container`; the
other targets take no depth and stop at the graph's own limits. `--relations <list>` restricts the edge kinds.
Cycles are marked `(already shown)` and never loop. A file nobody you can see holds open
(`trace file /etc/hostname`) is a graph of one node and no edges — which is the answer, not a
failure. The graph does add a `failures` entry, because the processes you may not inspect could
hold it:

```text
local://~ > trace file /etc/hostname | to json
… "ono.graph.failures":[{"code":"Ono-Sendai-E0302","name":"io.permission_denied","kind":"permission","message":"197 process(es) did not let their open files be read","target":null,"source":null,"help":"holders of this file may be among them; running with more privilege would show them",…}] …
```

A target that does not resolve is a refusal before any graph is drawn:

```text
local://~ > trace container nonesuch
ono: error: Ono-Sendai-E0102 resolve.target_not_found nothing to trace: no container answers to `id nonesuch`
  help: `get container` shows what exists
```

`trace process 1 | view tree` gives you the same graph with arrow keys, and the node you leave
on becomes `@`.

## What is actually in a graph

```text
trace process 1 | to json --pretty
```

| Key | What it holds |
|---|---|
| `root` | the node the trace started from |
| `nodes` | every node, with its identity, schema and a summary of the object |
| `edges` | `from`, `to`, `relation`, `direction`, `confidence`, `provider`, `metadata` |
| `ono.graph.truncation` | why the graph stopped growing |
| `ono.graph.failures` | what could not be read, with the error |

The relations you will actually meet:

| Relation | Provider | From |
|---|---|---|
| `child` / `parent` | `linux.process-tree` | `trace process`, and every graph that reaches a process |
| `connects` / `listens` | `linux.process-sockets` | a process's sockets |
| `opens` / `reads` / `writes` | `linux.open-files` | a process's open files |
| `owner` | `linux.socket-owners` | `trace socket`, `trace connection` |
| `owns` / `contains` / `depends-on` | `linux.service-processes`, `linux.service-dependencies` | `trace service` |
| `holder` | `linux.file-holders` | `trace file` |
| `runs` / `primary-group` / `member-of` | `linux.user-processes`, `linux.user-groups` | `trace user` |
| `backed-by` / `filesystem` / `peer` / `root` / `cwd` | `linux.mount-devices`, `linux.mount-filesystems`, `linux.mount-peers`, `linux.mount-users` | `trace mount` |
| `route` / `neighbor` / `bound` / `via` | `linux.interface-routes`, `linux.interface-sockets`, `linux.route-interfaces` | `trace interface`, `trace route` |
| `process` / `cgroup` / `namespace` / `mount` / `image` | `linux.container-processes`, `linux.container-placement`, `container.mounts`, `container.image` | `trace container` |
| `offers` / `carries` / `link` | `ono.link-providers`, `ono.link-streams`, `ono.host-links` | `trace link`, `trace host` |

Every one of them is `confidence: exact`. A mount's `peer` edge joins the other mounts of its
`shared:N` propagation group; a private mount has no peer and draws no edge.

`trace container` reaches the whole container since v0.6.4 (ADR-0968, ADR-0974): `process`
leads to the processes whose control group path names the container, `cgroup` and `namespace`
to where it is placed, and `mount` to the host paths the engine mounted into it — a bind's
source, a volume's data directory — from the engine's own record (`ono.container/1` gained
`mounts`); a `tmpfs` has no host path and draws no edge. Since v0.6.6 `trace link` draws each stream a link multiplexes as an
`ono.link-stream/1` node the link `carries` — by the id both ends route it by, with what opened
it, about which target and when (ADR-1099).

## Exact versus inferred

Every edge carries a `confidence`. `exact` means the provider observed the relationship at
query time — a process's open sockets came from `/proc/<pid>/fd` and the socket inode table, and
no heuristic was involved. `inferred` would mean something like "these two services probably talk,
based on traffic", and the renderer is required not to draw it as though it were certain.

Everything in this build is `exact`, because everything in this build comes from the kernel.
That is a deliberately small set of relationships, honestly labelled; a large one that
occasionally lies would be worth less.

## Truncation and failure are values, not silence

```text
local://~ > trace process 1 | to json
[{"ono.graph.truncation":{"depth_limit":3,"node_limit":256,"unexpanded":582,"message":"truncated at depth limit 3 and node limit 256: 582 object(s) not expanded"}, …
```

The graph tells you it stopped and how much it did not look at. Likewise, what it could not
read:

```text
"ono.graph.failures":[{"code":"Ono-Sendai-E0302","name":"io.permission_denied","kind":"permission","message":"/proc/1/fd: Permission denied (os error 13)","target":"/proc/1/fd","source":null,"help":null,"retryable":false,"span":null,"metadata":{}}, …]
```

Each entry is the error value itself, flat — the same shape a failed field or a `catch`
binding has, so `code`, `name` and `kind` read the same everywhere.

Run `trace process 1` as an ordinary user and you get the process tree but not the socket
edges, because `/proc/1/fd` is not yours to read. The graph does not quietly shrink and pretend
it is complete — it hands you the holes. Run it as root and the sockets appear.

## What it replaces

```text
lsof -p 1                     →  trace process 1
pstree -p                     →  trace process 1
ss -ltnp + guesswork          →  get socket 22 | trace socket
systemctl status + ps         →  trace service nginx
lsof /var/log/syslog          →  trace file /var/log/syslog
findmnt + fuser -m            →  trace mount /
ip route get + ip neigh       →  trace interface eth0
```

The difference is that the output is a graph value. You can serialise it, render it as a tree,
walk it in `view tree`, or hand it to something else — none of which is true of `pstree`
output. For the whole process forest, `get process --tree` nests each root's descendants under
`children`; since v0.7.1 it nests at most 256 levels, and a deeper chain continues as a root of
its own, marked `cut_at_depth` (ADR-1429).

## Recipes

```text
# what does this process have open
trace process 4419

# one hop only, for something with a thousand children
trace process 1 --depth 1

# who owns port 22
get socket 22 | trace socket

# what does this unit actually run
trace service nginx

# walk it instead of reading it
trace process 1 | view tree

# hand the graph to something else
trace service nginx | to json > nginx-graph.json

# who has this file open
trace file /var/log/syslog --users

# what is on this mount, and what backs it
trace mount /home

# what a container runs, where it is placed, and which host paths it sees
trace container <id>

# which streams a link is carrying right now
trace link prod-db
```

---

Next: [Remote Links](Remote-Links), or [The Map](The-Map) for the same relationships drawn
around where you are standing.
