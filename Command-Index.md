# Command Index

Every command the registry declares, as of Ono 0.8.0. The tables below are generated from
`get command` on the release binary, so the summary column is the one `help` prints.

229 commands are declared and **229 run** — every one answers with a real behaviour: a result, a
structured usage error, a not-found, a plan, or a `failed` row of an `ono.action-result/1`
stream. None is a placeholder. What remains open is *depth* — a selector miss that still takes longer than its target on a
busy host, a component plugin whose CPU time nothing measures — and that map lives in
[What Is Not Built Yet](What-Is-Not-Built-Yet). The shell's own builtins are at the bottom of this
page.

You can ask the shell directly:

```text
local://~ > get command | count
VALUE
229
local://~ > get command | where stability == "experimental" | count
VALUE
72
local://~ > get command | where phase == "T" | select spelling summary
SPELLING                 SUMMARY
at                       Resolve a time selector and evaluate everything that...
now                      Return the session to the present, keeping the place...
present                  Run one external command in the real present without...
timeline                 The ordered event view over a scope and a window.
changes                  What is different between two instants, classified a...
why                      Explain a state, an event or a field from registered...
find event               Search across events when the time something happene...
inspect event            One event with its times, its subject and the eviden...
get recorder             The recorder's state, what it is collecting and what...
start recorder           Start persistent temporal recording for this user.
stop recorder            Flush the temporal ledger and stop recording cleanly.
remove temporal-history  Destroy the local retained temporal history.
```

`find command <word>` searches names, summaries and targets when you know what you want and not
what it is called.

`phase` is the tranche a command belongs to: **A–J** are the v0.2 phases of the base shell,
**S** the v0.4 spatial commands, **T** the v0.5 temporal ones and **P** the v0.6 change and
recovery ones. `stability` is `stable` (157 commands) or `experimental` (72). `help <command>`
prints both. The registry holds 80 verbs and 76 targets; `help verbs` and `help targets` list
them.

Two words are not in the registry and are worth knowing from the first day: `raw <program>` runs
a program with nothing between it and the terminal, and `adapt <program>` forces its output into
values. Both belong to the adapter layer — see
[External Command Adapters](External-Command-Adapters).

## Data and transforms

Details: [Data Transforms](Data-Transforms).

| Command | Phase | Stability | What it does |
|---|---|---|---|
| `where` | B | stable | Filter a stream by a predicate. |
| `select` | B | stable | Project fields and expressions into records. |
| `sort` | B | stable | Order a finite input by an expression. |
| `group` | B | stable | Group a finite or windowed stream by an expression. |
| `take` | B | stable | Take the first N values. |
| `skip` | B | stable | Skip the first N values. |
| `each` | B | stable | Map each value through an expression or block. |
| `reduce` | B | stable | Fold a stream into a single value. |
| `count` | B | stable | Count the values of a finite input. |
| `measure` | B | stable | Compute statistics over a numeric stream. |
| `to` | B | stable | Serialize a value or stream into text or bytes. |
| `from` | B | stable | Parse an explicit representation into values. |
| `format` | B | experimental | Render a value explicitly for a human. |
| `view` | J | stable | Browse the stream interactively — a cursor over the rows, a pane over one object. |
| `tail` | B | experimental | Emit the last N values of a finite stream, or follow an unbounded one. |
| `join` | B | experimental | Join two record streams on a key. |
| `diff` | B | experimental | Compare two structured snapshots by identity and schema. |

## Discovery, configuration and context

Details: [Help and Discovery](Help-and-Discovery) and [Configuration](Configuration).

| Command | Phase | Stability | What it does |
|---|---|---|---|
| `help` | D | stable | Show structured help for a command, target or topic. |
| `type` | D | stable | Show the type or schema of a value or a command's output. |
| `inspect` | D | stable | Show a detailed field, value and provenance view of any value. |
| `explain` | D | stable | Show the resolution, provider, coercions, privilege and planned effects without executing. |
| `get command` | D | stable | Discover native and external commands and their metadata. |
| `find command` | D | experimental | Discover commands by fuzzy search over names, summaries and targets. |
| `resolve command` | D | experimental | Report what a head word resolves to, without running it. |
| `get config` | A | stable | Return resolved configuration settings with the layer and file that set each one. |
| `set config` | A | stable | Change a configuration setting in the current scope. |
| `inspect limits` | A | stable | Show the effective non-secret runtime resource limits and the range each may take. *(new in v0.4.1)* |
| `inspect presentation` | D | stable | Show the session's presentation profile and, for values piped in, how they are drawn and which source decided. *(new in v0.7)* |
| `set terminal` | H | stable | Put the terminal back into the modes the shell knows after a program left it corrupted. *(new in v0.7)* |
| `get context` | E | experimental | Show the context stack — the working directory, active object and active link. |
| `leave context` | E | stable | Pop the active context. |

## Processes and jobs

Details: [Processes](Processes).

| Command | Phase | Stability | What it does |
|---|---|---|---|
| `get process` | C | stable | Enumerate or resolve processes. |
| `inspect process` | D | stable | Return detailed process properties and provenance. |
| `watch process` | F | stable | Emit process snapshots and updates as a live stream. |
| `stop process` | C | stable | Request graceful termination using default TERM semantics. |
| `kill process` | C | stable | Send an explicit signal; the forceful semantics must stay visible. |
| `trace process` | G | stable | Show known process relationships — parent, children, files, sockets, cgroup, service. |
| `get job` | F | stable | Enumerate the session's jobs — backgrounded pipelines and detached live views. |
| `enter process` | E | stable | Push a process onto the context stack so later commands need no selector. |
| `set process` | C | stable | Adjust mutable process attributes such as scheduling priority. |
| `send signal` | C | stable | Deliver a signal to the processes arriving through the pipeline. |
| `get cgroup` | C | stable | Enumerate the control groups of the unified hierarchy. *(new in v0.6.4)* |
| `get namespace` | C | stable | Enumerate the kernel namespaces the caller's view of the process table reaches. *(new in v0.6.4)* |
| `get kernel` | C | stable | The running kernel, the operating system it boots, and how long it has been up. *(new in v0.6.4)* |

## Files

Details: [Files](Files).

| Command | Phase | Stability | What it does |
|---|---|---|---|
| `get file` | C | stable | Return file metadata records for the given paths. |
| `find file` | C | stable | Discover files by walking a root, or through a provider index. |
| `read file` | C | stable | Return file content as bytes or text, according to an explicit detection policy. |
| `write file` | C | stable | Consume pipeline content and write it with an explicit overwrite policy. |
| `copy file` | C | stable | Copy file resources. |
| `move file` | C | stable | Relocate a file resource. |
| `remove file` | C | stable | Delete file resources, with a destructive preview for broad selections. |
| `set file` | C | experimental | Change file metadata — mode, ownership or timestamps. |
| `trace file` | G | experimental | Show which processes, services and users hold or use a file. |
| `tail file` | F | experimental | Follow a file's appended content. |
| `open file` | C | experimental | Open a file in its associated handler. |
| `watch file` | F | experimental | Emit filesystem change events for a path or tree. |
| `enter file` | E | stable | Push a file onto the context stack as the active object. |
| `get dir` | C | stable | List directory entries as File records. |
| `enter dir` | A | stable | Change the filesystem context — the shell's working directory. |
| `remove dir` | C | experimental | Delete a directory. |
| `set dir` | C | experimental | Change directory metadata — mode, ownership or timestamps. |

## Users, groups, environment

Details: [Users, Groups and Environment](Users-Groups-and-Environment).

| Command | Phase | Stability | What it does |
|---|---|---|---|
| `get user` | C | stable | Enumerate or resolve user accounts. |
| `get group` | C | stable | Enumerate or resolve group accounts. |
| `get session` | C | stable | Enumerate local, login and seat sessions. |
| `get env` | C | stable | Return environment values as records. |
| `set env` | C | stable | Set an environment variable in the current scope. |
| `add user` | C | experimental | Create a user account. |
| `remove user` | C | experimental | Remove a user account. |
| `set user` | C | experimental | Modify a user account. |
| `add group` | C | experimental | Create a group, or add a member to one. |
| `remove group` | C | experimental | Remove a group, or remove a member from one. |
| `set group` | C | experimental | Modify a group. |
| `watch user` | F | experimental | Emit account database changes as a live stream. |
| `trace user` | G | experimental | Show a user's processes, sessions, groups and owned files. |
| `enter user` | E | stable | Push a user onto the context stack. |
| `watch group` | F | experimental | Emit group database changes as a live stream. |
| `enter group` | E | stable | Push a group onto the context stack. |

## Network

Details: [Network](Network).

| Command | Phase | Stability | What it does |
|---|---|---|---|
| `get socket` | C | stable | Enumerate sockets as structured records. |
| `get connection` | C | stable | Enumerate connection-oriented socket views. |
| `get interface` | C | stable | Enumerate interfaces, their addresses and their state. |
| `get address` | C | stable | Enumerate the addresses configured on network interfaces, one record each. *(new in v0.6.4)* |
| `get route` | C | stable | Enumerate routing table entries. |
| `get neighbor` | C | stable | Enumerate ARP and NDP neighbours. |
| `resolve dns` | C | stable | Perform an explicit DNS resolution. |
| `test port` | C | stable | Probe a host and port for reachability, with timing and error detail. |
| `trace connection` | G | stable | Resolve a connection's process, service and remote endpoint relationships. |
| `trace socket` | G | stable | Resolve a socket to its owning process, service and peer. |
| `watch socket` | F | experimental | Emit socket lifecycle and state changes as a live stream. |
| `watch interface` | F | experimental | Emit interface and address changes as a live stream. |
| `watch route` | F | experimental | Emit routing table changes as a live stream. |
| `trace route` | G | experimental | Show which interface, gateway and neighbour a route depends on. |
| `add route` | C | experimental | Add a routing table entry. |
| `remove route` | C | experimental | Remove a routing table entry. |
| `set route` | C | experimental | Modify an existing routing table entry. |
| `set interface` | C | experimental | Change an interface's configuration or administrative state. |
| `start interface` | C | experimental | Bring an interface up. |
| `stop interface` | C | experimental | Bring an interface down. |
| `add interface` | C | experimental | Create a virtual interface, or add an address to an existing one. |
| `remove interface` | C | experimental | Delete a virtual interface, or remove an address from one. |
| `trace interface` | G | experimental | Show the routes, addresses, neighbours and sockets bound to an interface. |
| `enter interface` | E | stable | Push an interface onto the context stack. |
| `stop socket` | C | experimental | Force a socket closed. |
| `enter socket` | E | stable | Push a socket onto the context stack. |

## Services and logs

Details: [Services](Services).

| Command | Phase | Stability | What it does |
|---|---|---|---|
| `get service` | C | stable | List or resolve service-manager units through the active provider. |
| `start service` | C | stable | Start a service. |
| `stop service` | C | stable | Stop a service. |
| `restart service` | C | stable | Restart a service. |
| `watch service` | F | stable | Emit service state transitions as a live stream. |
| `trace service` | G | stable | Show a unit's dependency, process, socket and file relationships. |
| `enter service` | E | stable | Push a service object onto the context stack. |
| `set service` | C | experimental | Change a unit's persistent properties, such as whether it starts at boot. |
| `get log` | C | experimental | Query log records as structured values rather than as parsed text. |
| `get journal` | C | experimental | Query the structured system journal directly. |
| `tail journal` | C | experimental | Follow the journal as records are appended. |

## Storage

Details: [Storage](Storage).

| Command | Phase | Stability | What it does |
|---|---|---|---|
| `get mount` | C | stable | Enumerate mounted filesystems. |
| `get filesystem` | C | stable | Enumerate filesystems and their capacity, mounted or not. |
| `get device` | C | stable | Enumerate block and character devices. |
| `mount filesystem` | C | stable | Mount a filesystem with validated options. |
| `unmount filesystem` | C | stable | Unmount or detach a filesystem. |
| `set mount` | C | experimental | Remount a filesystem with different options. |
| `add mount` | C | experimental | Add a persistent mount definition. |
| `remove mount` | C | experimental | Remove a persistent mount definition. |
| `start mount` | C | experimental | Activate a mount definition. |
| `stop mount` | C | experimental | Deactivate a mount. |
| `watch mount` | F | experimental | Emit mount and unmount events as a live stream. |
| `trace mount` | G | experimental | Show a mount's device, filesystem, propagation peers and the processes using it. |
| `enter mount` | E | stable | Push a mount onto the context stack. |

## Packages

Answers from dpkg's machine format and `apt-cache`/`apt-get`/`apt-mark` on a Debian-family host,
and from the RPM database through `dnf`, `yum` or `zypper` on an RPM-family one (ADR-0422). A host
with neither answers `Ono-Sendai-E0401 provider.unavailable`. `get package-source` lists the
repositories the package manager reads, and `refresh package-source` brings their index up to date
(ADR-0565). Depth gaps: [What Is Not Built Yet](What-Is-Not-Built-Yet).

| Command | Phase | Stability | What it does |
|---|---|---|---|
| `get package` | C | stable | Enumerate installed and known packages through the active provider. |
| `find package` | C | stable | Search the provider's repositories. |
| `add package` | C | stable | Install a package. |
| `remove package` | C | stable | Remove a package. |
| `set package` | C | stable | Request a version transition where the provider supports it. |
| `get package-source` | C | stable | Enumerate the repositories the package manager reads its index from. |
| `refresh package-source` | C | stable | Bring the local package index up to date from a repository. |

## Containers

Talks to the engine API over its Unix socket (`/var/run/docker.sock`, or `DOCKER_HOST`); with
no engine the answer is `Ono-Sendai-E0401` naming the sockets it tried. Depth gaps:
[What Is Not Built Yet](What-Is-Not-Built-Yet).

| Command | Phase | Stability | What it does |
|---|---|---|---|
| `get container` | C | stable | Enumerate containers through the installed provider or providers. |
| `start container` | C | stable | Start a container. |
| `stop container` | C | stable | Stop a container. |
| `restart container` | C | stable | Restart a container. |
| `enter container` | C | stable | Push a container's context onto the context stack. |
| `trace container` | C | stable | Show a container's namespaces, cgroups, mounts, processes, sockets and image. |
| `get image` | C | stable | Enumerate container images. |
| `watch container` | C | experimental | Emit container lifecycle events as a live stream. |
| `remove container` | C | experimental | Remove a container. |
| `set container` | C | experimental | Change a container's mutable configuration, such as its resource limits. |

## Space — where you are

Details: [Spatial Navigation](Spatial-Navigation) and [The Map](The-Map). `help spatial` is the
overview. All fourteen refuse with `Ono-Sendai-E1009 spatial.unsupported` while `spatial.enabled`
is false. `look` shadows util-linux `look(1)`; the program stays reachable as `exec:look`. `find`
is unchanged and still findutils — the spatial search is `find place` (ADR-0124).

| Command | Phase | Stability | What it does |
|---|---|---|---|
| `find place` | S | stable | Search the spatial index for places, by name, type, predicate or anchor. |
| `look` | S | stable | Describe the current place, its exits, its landmarks and what changed around it. |
| `near` | S | stable | Stream the ranked, bounded neighbourhood of the current place. |
| `enter` | S | stable | Move into a hierarchical child or an explicitly selected place. |
| `follow` | S | stable | Traverse a relationship edge of the current place — never a hierarchy edge. |
| `map` | S | stable | Project the bounded, ranked graph around a place — as text, or as a `SpatialMap`. |
| `map links` | S | stable | Draw the federated map — this host beside the hosts this session holds links to. |
| `home` | S | stable | Return to the root system place of the active host. |
| `back` | S | stable | Return to the previous place in the actual navigation history. |
| `up` | S | stable | Move to the canonical hierarchical parent of the current place. |
| `jump` | S | stable | Move directly to a resolved place, without adjacency and across scopes. |
| `trail` | S | stable | Show the navigation trail of this session, movement by movement. |
| `pin` | S | stable | Mark the current place as a persistent user landmark. |
| `unpin` | S | stable | Remove a user landmark. |

## Time — when you are *(new in v0.5)*

Details: [Time and History](Time-and-History). The 23 read-only commands that declare it also
take `--at <selector>` for a single question about the past.

| Command | Phase | Stability | What it does |
|---|---|---|---|
| `at` | T | stable | Resolve a time selector and evaluate everything that follows at that instant. |
| `now` | T | stable | Return the session to the present, keeping the place where it still exists. |
| `present` | T | stable | Run one external command in the real present without leaving historical context. |
| `timeline` | T | stable | The ordered event view over a scope and a window. |
| `changes` | T | stable | What is different between two instants, classified and with per-field certainty. |
| `why` | T | stable | Explain a state, an event or a field from registered causal rules and their evidence. |
| `find event` | T | stable | Search across events when the time something happened is not known. |
| `inspect event` | T | stable | One event with its times, its subject and the evidence it rests on. |
| `get recorder` | T | stable | The recorder's state, what it is collecting and what it has retained. |
| `start recorder` | T | stable | Start persistent temporal recording for this user. |
| `stop recorder` | T | stable | Flush the temporal ledger and stop recording cleanly. |
| `remove temporal-history` | T | stable | Destroy the local retained temporal history. |

## Changing things — plan, protect, apply, recover *(new in v0.6)*

Details: [Changing Things](Changing-Things). `impact`, `protect`, `apply`, `verify` and `recover`
accept the plan they are handed through the pipe as well as by reference.

| Command | Phase | Stability | What it does |
|---|---|---|---|
| `plan` | P | stable | Describe a proposed change as an inspectable object, and change nothing. |
| `get plan` | P | stable | The plans this shell holds, with their state, protection and risk. |
| `inspect plan` | P | stable | Everything one plan knows — its actions, impact, coverage, resolution and verification. |
| `rebase plan` | P | stable | Resolve a sealed plan again against the world as it is now, as a new revision. |
| `resume plan` | P | stable | Continue an interrupted plan, for the actions whose recorded state permits it. |
| `impact` | P | stable | What a plan could touch, directly and indirectly, and where Ono stops knowing. |
| `protect` | P | stable | Create the recovery points a plan describes, before the change window. |
| `apply` | P | stable | Carry out a sealed plan, with its protection created first. |
| `verify` | P | stable | Whether a plan achieved what it intended, asked of the world rather than of an exit status. |
| `recover` | P | stable | Plan the way back from a change. Nothing is restored until the recovery plan is applied. |
| `get recovery` | P | stable | The recovery assets this shell knows about, with their scope, cost and retention. |
| `inspect recovery` | P | stable | What one recovery asset holds, what it excludes, and what restoring from it would need. |
| `remove recovery` | P | stable | Delete a recovery asset, once nothing still depends on it. |

## Remote links

Details: [Remote Links](Remote-Links). The `host-key` commands decide which machines this shell
links to; the `client-key` commands decide which clients a listening agent on this machine accepts;
`get peer-key` shows the identities this shell presents to the other side.

| Command | Phase | Stability | What it does |
|---|---|---|---|
| `get host` | H | stable | Enumerate known hosts from the configured providers and sources. |
| `link host` | H | stable | Create a reusable remote Ono link. |
| `get link` | H | stable | List active links. |
| `detach link` | H | stable | Detach from an active link without tearing it down. |
| `enter link` | H | stable | Switch the active execution context to a link. |
| `test host` | H | stable | Check a host's reachability and its advertised capabilities. |
| `connect host` | H | experimental | Open a protocol connection to a host without persisting a link. |
| `trace host` | H | experimental | Show a host's links, sessions, addresses and reachable services. |
| `watch link` | H | experimental | Emit link state and health changes as a live stream. |
| `add link` | H | experimental | Record a link definition without establishing it. |
| `remove link` | H | experimental | Remove a link definition, tearing the link down if it is established. |
| `set link` | H | experimental | Modify a link definition. |
| `rename link` | H | experimental | Change a link's name. |
| `watch host` | H | experimental | Emit host reachability changes as a live stream. |
| `add host` | H | experimental | Record a host in a configured host source. |
| `remove host` | H | experimental | Remove a host from a configured host source. |
| `set host` | H | experimental | Modify a recorded host. |
| `trace link` | H | experimental | Show a link's transport, agent, negotiated providers and multiplexed streams. |
| `get host-key` | H | experimental | List the host keys this shell has pinned. |
| `add host-key` | H | experimental | Pin a host key, having checked its fingerprint by some other means. |
| `set host-key` | H | experimental | Replace a pinned host key — the deliberate re-trust after a key really changed. |
| `remove host-key` | H | experimental | Forget a pinned host key, so the host must be trusted again deliberately. |
| `get client-key` | H | experimental | List the client keys this machine authorizes, and what each may do. *(new in v0.4.1)* |
| `add client-key` | H | experimental | Authorize a client key to observe this machine, and nothing else. *(new in v0.4.1)* |
| `set client-key` | H | experimental | Change what an authorized client key may do, by exact capability id. *(new in v0.4.1)* |
| `remove client-key` | H | experimental | Revoke a client key, so its next connection is refused. *(new in v0.4.1)* |
| `get peer-key` | H | experimental | List this shell's own identities by fingerprint, and whether each is the link identity. *(new in v0.6.6)* |

## KUANG/11 plugins

Details: [Plugins (KUANG/11)](Plugins-KUANG-11). A loaded package's own commands join the registry
under its namespace (`echo:emit`) and do not appear in this table.

| Command | Phase | Stability | What it does |
|---|---|---|---|
| `get plugin` | I | stable | Enumerate installed and loaded KUANG/11 packages and their runtime health. |
| `find plugin` | I | stable | Search the configured extension sources without executing any package. |
| `inspect plugin` | I | stable | Show a package's manifest, origin, contributions, permissions, capabilities, resource use and errors. |
| `install plugin` | I | stable | Resolve, verify and install a package with its recommended access, so it is ready to use. |
| `remove plugin` | I | stable | Remove a package with its permissions; state and policy retention is explicit. |
| `load plugin` | I | stable | Negotiate capabilities and instantiate a package's runtime — explicitly; an installed package's contributions load it on first use. |
| `unload plugin` | I | stable | Drain or cancel a package's jobs and withdraw its runtime contributions. |
| `set plugin` | I | stable | Change a package's management settings — enablement and background policy. |
| `verify plugin` | I | stable | Validate a package's integrity, signature and compatibility. |
| `get permission` | I | stable | Show what a package is permitted to do, in human terms, with the capabilities underneath. *(new in v0.4.3)* |
| `set permission` | I | stable | Apply an access profile, or decide one permission of a package. *(new in v0.4.3)* |
| `get capability` | I | stable | Show capability definitions, requests, grants and leases. |
| `grant capability` | I | stable | Create a scoped capability grant or lease, subject to policy — the exact administrative form of a permission decision. |
| `revoke capability` | I | stable | Revoke a capability grant or lease. |
| `get assistant` | I | stable | Enumerate loaded assistant extensions. |
| `ask assistant` | I | stable | Run one assistant turn under an explicit context and model policy. |
| `get model` | I | stable | Enumerate configured model providers and their policy characteristics. |
| `get finding` | I | stable | Query the findings emitted by analyses and assistants. |
| `get audit` | I | stable | Query the record of capability-sensitive KUANG/11 actions. |

## Shell builtins

Not in the command registry — the shell runs these itself. `resolve command cd` answers *a command
the shell runs itself*.

| Builtin | What it does |
|---|---|
| `cd [path]` | change the working directory; with no argument, go home. Under `spatial.follow_cwd` it also moves the current place while that place is already in the filesystem family |
| `exit [status]` | leave the shell |
| `jobs` | list this session's jobs (`get job` is the registry's typed view of the same table) |
| `fg [%N]` / `bg [%N]` | move a job to the foreground or background |
| `kill %N` | signal a job by job spec — the process form, `kill process`, is in the registry |
| `raw <program>` | run a program as typed: no adapter, no decoder, its own bytes and exit status |
| `adapt <program>` | run a program through its adapter and yield values, or refuse with `adapter.required_for_structured_pipeline` |
| `set env NAME = value` | set an environment variable |
| `set config key = value` | change one of the 84 declared settings for this session — typed, and live; see [Configuration](Configuration) |
| `remove env NAME` | unset an environment variable |
| `true` / `false` | exit 0 / exit 1 |

`set` and `remove` with any other target — `set file`, `set service`, `remove user`,
`remove recovery` — go through the registry like every other verb, so they resolve, `explain` and
answer with `ono.action-result/1` rows. A target nothing declares is a plain command-not-found:

```text
local://~ > set nonsense x
ono: error: Ono-Sendai-E0101 resolve.command_not_found set: command not found
```

---

See [What Is Not Built Yet](What-Is-Not-Built-Yet) for what is still shallow or unproven,
organised by what you were probably trying to do.
