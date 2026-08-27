# Command Index

Every command the registry declares, and whether the binary on the `implementation` branch
actually runs it.

- **works** — implemented. Run it.

That is the whole legend now. 170 commands are declared and **170 run** — every one answers
with a real behaviour: a result, a structured usage error, a not-found, or a `failed` row of an
`ono.action-result/1` stream. At the head of a pipeline none reports "declared but this build
implements nothing for it" any more, and none is marked `planned` in the registry. (The one
survivor: a handful of shell-answered verbs — `remove/detach/set/rename link`, `connect/link
host`, `verify/load plugin`, `ask assistant` — still say it when their target arrives *piped*,
as in `get link | remove link`; the head forms work.) What remains open is *depth*, not
existence — a `trace container` that only knows the image edge, a `tail file` that polls — and
that map lives in [What Is Not Built Yet](What-Is-Not-Built-Yet). The shell's own builtins are
at the bottom of this page.

This page documents the `implementation` branch after the 2026-08-27 run; `ono --version`
still prints `0.2.0`, and the user decides when the branch becomes a release.

You can ask the shell directly:

```text
local://~ > get command | count
VALUE
170
local://~ > get command | where phase == "planned" | count
VALUE
0
local://~ > get command | where verb == "trace" | select spelling summary
local://~ > find command socket
```

`phase` is the spec §37 phase a command belongs to (A–J); `stability` is `stable` or
`experimental` (107 and 63 respectively), and `help <command>` prints both.

## Data and transforms

Details: [Data Transforms](Data-Transforms).

| Command | Status | What it does |
|---|---|---|
| `where` | **works** | Filter a stream by a predicate. |
| `select` | **works** | Project fields and expressions into records. |
| `sort` | **works** | Order a finite input by an expression. |
| `group` | **works** | Group a finite or windowed stream by an expression. |
| `take` | **works** | Take the first N values. |
| `skip` | **works** | Skip the first N values. |
| `each` | **works** | Map each value through an expression or block. |
| `reduce` | **works** | Fold a stream into a single value. |
| `count` | **works** | Count the values of a finite input. |
| `measure` | **works** | Compute statistics over a numeric stream. |
| `to` | **works** | Serialize a value or stream into text or bytes. |
| `from` | **works** | Parse an explicit representation into values. |
| `format` | **works** | Render a value explicitly for a human. |
| `view` | **works** | Browse the stream interactively — a cursor over the rows, a pane over one object. |
| `tail` | **works** | Emit the last N values of a finite stream, or follow an unbounded one. |
| `join` | **works** | Join two record streams on a key. |
| `diff` | **works** | Compare two structured snapshots by identity and schema. |

## Discovery and meta

Details: [Help and Discovery](Help-and-Discovery).

| Command | Status | What it does |
|---|---|---|
| `help` | **works** | Show structured help for a command, target or topic. |
| `type` | **works** | Show the type or schema of a value or a command's output. |
| `inspect` | **works** | Show a detailed field, value and provenance view of any value. |
| `explain` | **works** | Show the resolution, provider, coercions, privilege and planned effects without executing. |
| `get command` | **works** | Discover native and external commands and their metadata. |
| `find command` | **works** | Discover commands by fuzzy search over names, summaries and targets. |
| `resolve command` | **works** | Report what a head word resolves to, without running it. |
| `get config` | **works** | Return resolved configuration settings with the layer and file that set each one. |
| `set config` | **works** | Change a configuration setting in the current scope. |
| `leave context` | **works** | Pop the active context. |
| `get context` | **works** | Show the context stack — the working directory, active object and active link. |

## Processes and jobs

Details: [Processes](Processes).

| Command | Status | What it does |
|---|---|---|
| `get process` | **works** | Enumerate or resolve processes. |
| `inspect process` | **works** | Return detailed process properties and provenance. |
| `watch process` | **works** | Emit process snapshots and updates as a live stream. |
| `stop process` | **works** | Request graceful termination using default TERM semantics. |
| `kill process` | **works** | Send an explicit signal; the forceful semantics must stay visible. |
| `trace process` | **works** | Show known process relationships — parent, children, files, sockets, cgroup, service. |
| `get job` | **works** | Enumerate the session's jobs — backgrounded pipelines and detached live views. |
| `enter process` | **works** | Push a process onto the context stack so later commands need no selector. |
| `set process` | **works** | Adjust mutable process attributes such as scheduling priority. |
| `send signal` | **works** | Deliver a signal to a process or job. |

## Files

Details: [Files](Files).

| Command | Status | What it does |
|---|---|---|
| `get file` | **works** | Return file metadata records for the given paths. |
| `find file` | **works** | Discover files by walking a root, or through a provider index. |
| `read file` | **works** | Return file content as bytes or text, according to an explicit detection policy. |
| `write file` | **works** | Consume pipeline content and write it with an explicit overwrite policy. |
| `copy file` | **works** | Copy file resources. |
| `move file` | **works** | Relocate a file resource. |
| `remove file` | **works** | Delete file resources, with a destructive preview for broad selections. |
| `set file` | **works** | Change file metadata — mode, ownership or timestamps. |
| `trace file` | **works** | Show which processes, services and users hold or use a file. |
| `tail file` | **works** | Follow a file's appended content. |
| `open file` | **works** | Open a file in its associated handler. |
| `watch file` | **works** | Emit filesystem change events for a path or tree. |
| `enter file` | **works** | Push a file onto the context stack as the active object. |
| `get dir` | **works** | List directory entries as File records. |
| `enter dir` | **works** | Change the filesystem context — the shell's working directory. |
| `remove dir` | **works** | Delete a directory. |
| `set dir` | **works** | Change directory metadata — mode, ownership or timestamps. |

## Users, groups, environment

Details: [Users Groups and Environment](Users-Groups-and-Environment).

| Command | Status | What it does |
|---|---|---|
| `get user` | **works** | Enumerate or resolve user accounts. |
| `get group` | **works** | Enumerate or resolve group accounts. |
| `get session` | **works** | Enumerate local, login and seat sessions. |
| `get env` | **works** | Return environment values as records. |
| `set env` | **works** | Set an environment variable in the current scope. |
| `add user` | **works** | Create a user account. |
| `remove user` | **works** | Remove a user account. |
| `set user` | **works** | Modify a user account. |
| `add group` | **works** | Create a group, or add a member to one. |
| `remove group` | **works** | Remove a group, or remove a member from one. |
| `set group` | **works** | Modify a group. |
| `watch user` | **works** | Emit account database changes as a live stream. |
| `trace user` | **works** | Show a user's processes, sessions, groups and owned files. |
| `enter user` | **works** | Push a user onto the context stack. |
| `watch group` | **works** | Emit group database changes as a live stream. |
| `enter group` | **works** | Push a group onto the context stack. |

## Network

Details: [Network](Network).

| Command | Status | What it does |
|---|---|---|
| `get socket` | **works** | Enumerate sockets as structured records. |
| `get connection` | **works** | Enumerate connection-oriented socket views. |
| `get interface` | **works** | Enumerate interfaces, their addresses and their state. |
| `get route` | **works** | Enumerate routing table entries. |
| `get neighbor` | **works** | Enumerate ARP and NDP neighbours. |
| `resolve dns` | **works** | Perform an explicit DNS resolution. |
| `test port` | **works** | Probe a host and port for reachability, with timing and error detail. |
| `trace connection` | **works** | Resolve a connection's process, service and remote endpoint relationships. |
| `trace socket` | **works** | Resolve a socket to its owning process, service and peer. |
| `watch socket` | **works** | Emit socket lifecycle and state changes as a live stream. |
| `watch interface` | **works** | Emit interface and address changes as a live stream. |
| `watch route` | **works** | Emit routing table changes as a live stream. |
| `trace route` | **works** | Show which interface, gateway and neighbour a route depends on. |
| `add route` | **works** | Add a routing table entry. |
| `remove route` | **works** | Remove a routing table entry. |
| `set route` | **works** | Modify an existing routing table entry. |
| `set interface` | **works** | Change an interface's configuration or administrative state. |
| `start interface` | **works** | Bring an interface up. |
| `stop interface` | **works** | Bring an interface down. |
| `add interface` | **works** | Create a virtual interface, or add an address to an existing one. |
| `remove interface` | **works** | Delete a virtual interface, or remove an address from one. |
| `trace interface` | **works** | Show the routes, addresses, neighbours and sockets bound to an interface. |
| `enter interface` | **works** | Push an interface onto the context stack. |
| `stop socket` | **works** | Force a socket closed. |
| `enter socket` | **works** | Push a socket onto the context stack. |

## Services

Details: [Services](Services).

| Command | Status | What it does |
|---|---|---|
| `get service` | **works** | List or resolve service-manager units through the active provider. |
| `start service` | **works** | Start a service. |
| `stop service` | **works** | Stop a service. |
| `restart service` | **works** | Restart a service. |
| `watch service` | **works** | Emit service state transitions as a live stream. |
| `trace service` | **works** | Show a unit's dependency, process, socket and file relationships. |
| `enter service` | **works** | Push a service object onto the context stack. |
| `set service` | **works** | Change a unit's persistent properties, such as whether it starts at boot. |
| `get log` | **works** | Query log records as structured values rather than as parsed text. |
| `get journal` | **works** | Query the structured system journal directly. |
| `tail journal` | **works** | Follow the journal as records are appended. |

## Storage

Details: [Storage](Storage).

| Command | Status | What it does |
|---|---|---|
| `get mount` | **works** | Enumerate mounted filesystems. |
| `get filesystem` | **works** | Enumerate filesystems and their capacity, mounted or not. |
| `get device` | **works** | Enumerate block and character devices. |
| `mount filesystem` | **works** | Mount a filesystem with validated options. |
| `unmount filesystem` | **works** | Unmount or detach a filesystem. |
| `set mount` | **works** | Remount a filesystem with different options. |
| `add mount` | **works** | Add a persistent mount definition. |
| `remove mount` | **works** | Remove a persistent mount definition. |
| `start mount` | **works** | Activate a mount definition. |
| `stop mount` | **works** | Deactivate a mount. |
| `watch mount` | **works** | Emit mount and unmount events as a live stream. |
| `trace mount` | **works** | Show a mount's device, filesystem, propagation peers and the processes using it. |
| `enter mount` | **works** | Push a mount onto the context stack. |

## Remote links

Details: [Remote Links](Remote-Links).

| Command | Status | What it does |
|---|---|---|
| `get host` | **works** | Enumerate known hosts from the configured providers and sources. |
| `link host` | **works** | Create a reusable remote Ono link. |
| `get link` | **works** | List active links. |
| `detach link` | **works** | Detach from an active link without tearing it down. |
| `enter link` | **works** | Switch the active execution context to a link. |
| `test host` | **works** | Check a host's reachability and its advertised capabilities. |
| `connect host` | **works** | Open a protocol connection to a host without persisting a link. |
| `trace host` | **works** | Show a host's links, sessions, addresses and reachable services. |
| `watch link` | **works** | Emit link state and health changes as a live stream. |
| `add link` | **works** | Record a link definition without establishing it. |
| `remove link` | **works** | Remove a link definition, tearing the link down if it is established. |
| `set link` | **works** | Modify a link definition. |
| `rename link` | **works** | Change a link's name. |
| `watch host` | **works** | Emit host reachability changes as a live stream. |
| `add host` | **works** | Record a host in a configured host source. |
| `remove host` | **works** | Remove a host from a configured host source. |
| `set host` | **works** | Modify a recorded host. |
| `trace link` | **works** | Show a link's transport, agent, negotiated providers and multiplexed streams. |

## KUANG/11 plugins

Details: [Plugins KUANG 11](Plugins-KUANG-11).

| Command | Status | What it does |
|---|---|---|
| `get plugin` | **works** | Enumerate installed and loaded KUANG/11 packages and their runtime health. |
| `find plugin` | **works** | Search the configured extension sources without executing any package. |
| `inspect plugin` | **works** | Show a package's manifest, origin, contributions, capabilities, resource use and errors. |
| `install plugin` | **works** | Verify and install a package after an explicit install and capability plan. |
| `remove plugin` | **works** | Remove a package; state and policy retention is explicit. |
| `load plugin` | **works** | Negotiate capabilities and instantiate a package's runtime. |
| `unload plugin` | **works** | Drain or cancel a package's jobs and withdraw its runtime contributions. |
| `set plugin` | **works** | Change a package's management settings — enablement and background policy. |
| `verify plugin` | **works** | Validate a package's integrity, signature and compatibility. |
| `get capability` | **works** | Show capability definitions, requests, grants and leases. |
| `grant capability` | **works** | Create a scoped capability grant or lease, subject to policy. |
| `revoke capability` | **works** | Revoke a capability grant or lease. |
| `get assistant` | **works** | Enumerate loaded assistant extensions. |
| `ask assistant` | **works** | Run one assistant turn under an explicit context and model policy. |
| `get model` | **works** | Enumerate configured model providers and their policy characteristics. |
| `get finding` | **works** | Query the findings emitted by analyses and assistants. |
| `get audit` | **works** | Query the record of capability-sensitive KUANG/11 actions. |

## Containers

Talks to the engine API over its Unix socket (`/var/run/docker.sock`, or `DOCKER_HOST`); with
no engine the answer is `Ono-Sendai-E0401` naming the sockets it tried. Depth gaps:
[What Is Not Built Yet](What-Is-Not-Built-Yet).

| Command | Status | What it does |
|---|---|---|
| `get container` | **works** | Enumerate containers through the installed provider or providers. |
| `start container` | **works** | Start a container. |
| `stop container` | **works** | Stop a container. |
| `restart container` | **works** | Restart a container. |
| `enter container` | **works** | Push a container's execution context onto the context stack. |
| `trace container` | **works** | Show a container's namespaces, cgroups, mounts, processes, sockets and image. |
| `get image` | **works** | Enumerate container images. |
| `watch container` | **works** | Emit container lifecycle events as a live stream. |
| `remove container` | **works** | Remove a container. |
| `set container` | **works** | Change a container's mutable configuration, such as its resource limits. |

## Packages

Answers from dpkg's machine format (`dpkg-query -W -f`) and `apt-cache`/`apt-get`/`apt-mark`;
an rpm system is refused honestly as `Ono-Sendai-E0401`. Depth gaps:
[What Is Not Built Yet](What-Is-Not-Built-Yet).

| Command | Status | What it does |
|---|---|---|
| `get package` | **works** | Enumerate installed and known packages through the active provider. |
| `find package` | **works** | Search the provider's repositories. |
| `add package` | **works** | Install a package. |
| `remove package` | **works** | Remove a package. |
| `set package` | **works** | Request a version transition where the provider supports it. |

## Shell builtins

Not in the command registry — the shell runs these itself, and all of them work.

| Builtin | What it does |
|---|---|
| `cd [path]` | change the working directory; with no argument, go home |
| `exit [status]` | leave the shell |
| `jobs` | list this session's jobs (`get job` is the registry's typed view of the same table) |
| `fg [%N]` / `bg [%N]` | move a job to the foreground or background |
| `kill %N` | signal a job by job spec — the process form, `kill process`, is in the registry |
| `set env NAME = value` | set an environment variable |
| `set config key = value` | change a declared setting for this session — typed, and live for the settings a component reads (`render.table.max_rows`, `safety.confirm.bulk_threshold`); see [Configuration](Configuration) |
| `remove env NAME` | unset an environment variable |
| `true` / `false` | exit 0 / exit 1 |
| `help` / `explain` | the registry-backed help and plan |

Only `set env`, `set config` and `remove env` are answered by the shell itself. `set` and
`remove` with any other target — `set file`, `set service`, `remove user`, `remove mount` —
go through the registry like every other verb, so they resolve, `explain` and answer with
`ono.action-result/1` rows. A target nothing declares is a plain command-not-found:

```text
local://~ > set nonsense x
ono: Ono-Sendai-E0101 set: command not found
```

---

See [What Is Not Built Yet](What-Is-Not-Built-Yet) for what is still shallow or unproven,
organised by what you were probably trying to do.
