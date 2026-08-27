# Command Index

Every command the registry declares, and whether the **v0.2.0 binary actually runs it**.

- **works** — implemented. Run it.
- **declared** — the contract exists and `help` documents it, but running it reports
  `Ono-Sendai-E0101 … is declared but this build implements nothing for it`, or — for a target
  with no provider — `Ono-Sendai-E0102 no provider answers …`.
- **planned** — declared *and* marked `planned` in the registry itself: no phase delivers it,
  and its usefulness is meant to be validated before anyone implements it for symmetry.

170 commands are declared. **56 work**, plus the shell's own builtins at the bottom of this
page.

You can also ask the shell directly:

```text
get command | where verb == "trace" | select spelling summary
get command | where phase == "planned" | count
find command socket
```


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
| `tail` | planned | Emit the last N values of a finite stream, or follow an unbounded one. |
| `join` | planned | Join two record streams on a key. |
| `diff` | planned | Compare two structured snapshots by identity and schema. |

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
| `resolve command` | declared | Report what a head word resolves to, without running it. |
| `get config` | declared | Return resolved configuration settings with the layer and file that set each one. |
| `set config` | declared | Change a configuration setting in the current scope. |
| `leave context` | **works** | Pop the active context. |
| `get context` | **works** | Show the context stack — the working directory, active object and active link. |

## Processes and jobs

Details: [Processes](Processes).

| Command | Status | What it does |
|---|---|---|
| `get process` | **works** | Enumerate or resolve processes. |
| `inspect process` | declared | Return detailed process properties and provenance. |
| `watch process` | **works** | Emit process snapshots and updates as a live stream. |
| `stop process` | **works** | Request graceful termination using default TERM semantics. |
| `kill process` | **works** | Send an explicit signal; the forceful semantics must stay visible. |
| `trace process` | **works** | Show known process relationships — parent, children, files, sockets, cgroup, service. |
| `get job` | declared | Enumerate the session's jobs — backgrounded pipelines and detached live views. |
| `enter process` | declared | Push a process onto the context stack so later commands need no selector. |
| `set process` | planned | Adjust mutable process attributes such as scheduling priority. |
| `send signal` | planned | Deliver a signal to a process or job. |

## Files

Details: [Files](Files).

| Command | Status | What it does |
|---|---|---|
| `get file` | **works** | Return file metadata records for the given paths. |
| `find file` | **works** | Discover files by walking a root, or through a provider index. |
| `read file` | declared | Return file content as bytes or text, according to an explicit detection policy. |
| `write file` | declared | Consume pipeline content and write it with an explicit overwrite policy. |
| `copy file` | declared | Copy file resources. |
| `move file` | declared | Relocate a file resource. |
| `remove file` | declared | Delete file resources, with a destructive preview for broad selections. |
| `set file` | declared | Change file metadata — mode, ownership or timestamps. |
| `trace file` | declared | Show which processes, services and users hold or use a file. |
| `tail file` | declared | Follow a file's appended content. |
| `open file` | planned | Open a file in its associated handler. |
| `watch file` | declared | Emit filesystem change events for a path or tree. |
| `enter file` | declared | Push a file onto the context stack as the active object. |
| `get dir` | **works** | List directory entries as File records. |
| `enter dir` | **works** | Change the filesystem context — the shell's working directory. |
| `remove dir` | declared | Delete a directory. |
| `set dir` | declared | Change directory metadata — mode, ownership or timestamps. |

## Users, groups, environment

Details: [Users Groups and Environment](Users-Groups-and-Environment).

| Command | Status | What it does |
|---|---|---|
| `get user` | **works** | Enumerate or resolve user accounts. |
| `get group` | **works** | Enumerate or resolve group accounts. |
| `get session` | declared | Enumerate local, login and seat sessions. |
| `get env` | **works** | Return environment values as records. |
| `set env` | declared | Set an environment variable in the current scope. |
| `add user` | planned | Create a user account. |
| `remove user` | planned | Remove a user account. |
| `set user` | planned | Modify a user account. |
| `add group` | planned | Create a group, or add a member to one. |
| `remove group` | planned | Remove a group, or remove a member from one. |
| `set group` | planned | Modify a group. |
| `watch user` | declared | Emit account database changes as a live stream. |
| `trace user` | declared | Show a user's processes, sessions, groups and owned files. |
| `enter user` | declared | Push a user onto the context stack. |
| `watch group` | declared | Emit group database changes as a live stream. |
| `enter group` | declared | Push a group onto the context stack. |

## Network

Details: [Network](Network).

| Command | Status | What it does |
|---|---|---|
| `get socket` | **works** | Enumerate sockets as structured records. |
| `get connection` | **works** | Enumerate connection-oriented socket views. |
| `get interface` | **works** | Enumerate interfaces, their addresses and their state. |
| `get route` | **works** | Enumerate routing table entries. |
| `get neighbor` | **works** | Enumerate ARP and NDP neighbours. |
| `resolve dns` | declared | Perform an explicit DNS resolution. |
| `test port` | declared | Probe a host and port for reachability, with timing and error detail. |
| `trace connection` | **works** | Resolve a connection's process, service and remote endpoint relationships. |
| `trace socket` | **works** | Resolve a socket to its owning process, service and peer. |
| `watch socket` | **works** | Emit socket lifecycle and state changes as a live stream. |
| `watch interface` | declared | Emit interface and address changes as a live stream. |
| `watch route` | declared | Emit routing table changes as a live stream. |
| `trace route` | declared | Show which interface, gateway and neighbour a route depends on. |
| `add route` | planned | Add a routing table entry. |
| `remove route` | planned | Remove a routing table entry. |
| `set route` | planned | Modify an existing routing table entry. |
| `set interface` | planned | Change an interface's configuration or administrative state. |
| `start interface` | planned | Bring an interface up. |
| `stop interface` | planned | Bring an interface down. |
| `add interface` | planned | Create a virtual interface, or add an address to an existing one. |
| `remove interface` | planned | Delete a virtual interface, or remove an address from one. |
| `trace interface` | declared | Show the routes, addresses, neighbours and sockets bound to an interface. |
| `enter interface` | declared | Push an interface onto the context stack. |
| `stop socket` | planned | Force a socket closed. |
| `enter socket` | declared | Push a socket onto the context stack. |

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
| `set service` | declared | Change a unit's persistent properties, such as whether it starts at boot. |
| `get log` | planned | Query log records as structured values rather than as parsed text. |
| `get journal` | planned | Query the structured system journal directly. |
| `tail journal` | planned | Follow the journal as records are appended. |

## Storage

Details: [Storage](Storage).

| Command | Status | What it does |
|---|---|---|
| `get mount` | **works** | Enumerate mounted filesystems. |
| `get filesystem` | **works** | Enumerate filesystems and their capacity, mounted or not. |
| `get device` | declared | Enumerate block and character devices. |
| `mount filesystem` | declared | Mount a filesystem with validated options. |
| `unmount filesystem` | declared | Unmount or detach a filesystem. |
| `set mount` | planned | Remount a filesystem with different options. |
| `add mount` | planned | Add a persistent mount definition. |
| `remove mount` | planned | Remove a persistent mount definition. |
| `start mount` | planned | Activate a mount definition. |
| `stop mount` | planned | Deactivate a mount. |
| `watch mount` | declared | Emit mount and unmount events as a live stream. |
| `trace mount` | declared | Show a mount's device, filesystem, propagation peers and the processes using it. |
| `enter mount` | declared | Push a mount onto the context stack. |

## Remote links

Details: [Remote Links](Remote-Links).

| Command | Status | What it does |
|---|---|---|
| `get host` | declared | Enumerate known hosts from the configured providers and sources. |
| `link host` | **works** | Create a reusable remote Ono link. |
| `get link` | **works** | List active links. |
| `detach link` | declared | Detach from an active link without tearing it down. |
| `enter link` | **works** | Switch the active execution context to a link. |
| `test host` | declared | Check a host's reachability and its advertised capabilities. |
| `connect host` | declared | Open a protocol connection to a host without persisting a link. |
| `trace host` | declared | Show a host's links, sessions, addresses and reachable services. |
| `watch link` | declared | Emit link state and health changes as a live stream. |
| `add link` | declared | Record a link definition without establishing it. |
| `remove link` | declared | Remove a link definition, tearing the link down if it is established. |
| `set link` | declared | Modify a link definition. |
| `rename link` | declared | Change a link's name. |
| `watch host` | declared | Emit host reachability changes as a live stream. |
| `add host` | planned | Record a host in a configured host source. |
| `remove host` | planned | Remove a host from a configured host source. |
| `set host` | planned | Modify a recorded host. |
| `trace link` | declared | Show a link's transport, agent, negotiated providers and multiplexed streams. |

## KUANG/11 plugins

Details: [Plugins KUANG 11](Plugins-KUANG-11).

| Command | Status | What it does |
|---|---|---|
| `get plugin` | **works** | Enumerate installed and loaded KUANG/11 packages and their runtime health. |
| `find plugin` | declared | Search the configured extension sources without executing any package. |
| `inspect plugin` | declared | Show a package's manifest, origin, contributions, capabilities, resource use and errors. |
| `install plugin` | declared | Verify and install a package after an explicit install and capability plan. |
| `remove plugin` | declared | Remove a package; state and policy retention is explicit. |
| `load plugin` | **works** | Negotiate capabilities and instantiate a package's runtime. |
| `unload plugin` | declared | Drain or cancel a package's jobs and withdraw its runtime contributions. |
| `set plugin` | declared | Change a package's management settings — enablement and background policy. |
| `verify plugin` | declared | Validate a package's integrity, signature and compatibility. |
| `get capability` | declared | Show capability definitions, requests, grants and leases. |
| `grant capability` | declared | Create a scoped capability grant or lease, subject to policy. |
| `revoke capability` | declared | Revoke a capability grant or lease. |
| `get assistant` | declared | Enumerate loaded assistant extensions. |
| `ask assistant` | declared | Run one assistant turn under an explicit context and model policy. |
| `get model` | declared | Enumerate configured model providers and their policy characteristics. |
| `get finding` | declared | Query the findings emitted by analyses and assistants. |
| `get audit` | declared | Query the record of capability-sensitive KUANG/11 actions. |

## Containers

Details: [What Is Not Built Yet](What-Is-Not-Built-Yet).

| Command | Status | What it does |
|---|---|---|
| `get container` | planned | Enumerate containers through the installed provider or providers. |
| `start container` | planned | Start a container. |
| `stop container` | planned | Stop a container. |
| `restart container` | planned | Restart a container. |
| `enter container` | planned | Push a container's execution context onto the context stack. |
| `trace container` | planned | Show a container's namespaces, cgroups, mounts, processes, sockets and image. |
| `get image` | planned | Enumerate container images. |
| `watch container` | planned | Emit container lifecycle events as a live stream. |
| `remove container` | planned | Remove a container. |
| `set container` | planned | Change a container's mutable configuration, such as its resource limits. |

## Packages

Details: [What Is Not Built Yet](What-Is-Not-Built-Yet).

| Command | Status | What it does |
|---|---|---|
| `get package` | planned | Enumerate installed and known packages through the active provider. |
| `find package` | planned | Search the provider's repositories. |
| `add package` | planned | Install a package. |
| `remove package` | planned | Remove a package. |
| `set package` | planned | Request a version transition where the provider supports it. |

## Shell builtins

Not in the command registry — the shell runs these itself, and all of them work.

| Builtin | What it does |
|---|---|
| `cd [path]` | change the working directory; with no argument, go home |
| `exit [status]` | leave the shell |
| `jobs` | list this session's jobs |
| `fg [%N]` / `bg [%N]` | move a job to the foreground or background |
| `set env NAME = value` | set an environment variable |
| `set config key = value` | record a setting — note that nothing reads settings in v0.2.0 |
| `remove env NAME` | unset an environment variable |
| `true` / `false` | exit 0 / exit 1 |
| `help` / `explain` | the registry-backed help and plan |

`set` and `remove` with any other target report `resolve.target_not_found`: the builtin claims
the name before the registry ever sees it, which is why `set file …` and `remove file …` fail
that way rather than as unimplemented commands.

---

See [What Is Not Built Yet](What-Is-Not-Built-Yet) for the same picture organised by what you
were probably trying to do.

