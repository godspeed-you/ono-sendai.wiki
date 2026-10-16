# Spatial Navigation

> Bash is a command interpreter. PowerShell is an object shell. Ono-Sendai is a systems
> interface.

That sentence is the v0.4 release in one line. The machine has a **geography**: you stand
somewhere in it, you move through it, and every place tells you who observed it, how fresh
that is, and what it was not allowed to see.

This is not a second shell bolted onto the first. The place and the pipeline are two
projections of one system — `look --json` reads straight back into `from json`, a `find place`
result composes with `where` and `take`, and a pipeline row can be entered as a place.

If you want the graph drawing, that is its own page: [The Map](The-Map).

## The horizon

An interactive session opens by describing where you are, before the first prompt:

```text
$ ono
Ono-Sendai/0.6.3  local  linux/x86_64
SYSTEM / PC12-Ubuntu   local

 exits
   COMPUTE        4
   NETWORK        7
   STORAGE        4
   CONTAINERS     0
   IDENTITY       3
   DEVICES        225

 209 more neighbours not shown — `near` lists them
local://~/git/ono-sendai git:implementation >
```

That block is not a special startup renderer. It is literally `look`, run once through the
ordinary renderer, which is why it cannot drift from what `look` says later (ADR-0175). Turn it
off with `spatial.startup_horizon = false`.

The horizon is printed when `ono` starts with standard input on a terminal. Nothing spatial is
printed for a script or `-c`: their streams carry only what the script asked for.

## The topology

The root of a host is `SYSTEM`, and beneath it are six canonical domains:

| Domain | Holds |
|---|---|
| `COMPUTE` | processes, services, jobs, cgroups |
| `NETWORK` | interfaces, listeners, connections, routes, neighbours, DNS, ports |
| `STORAGE` | filesystems, mounts, block devices, directories |
| `CONTAINERS` | containers, images, and their namespaces |
| `IDENTITY` | users, groups, sessions |
| `DEVICES` | everything under `/dev` a provider can describe |

A domain that no provider on this build can answer for does **not** disappear from the list. It
stays visible and says why — which is the whole design in miniature.

## `look` — where am I

```text
local://~ > enter compute
local/compute://~ > look
COMPUTE / PC12-Ubuntu   local/compute

 exits
   processes      261
   services       585
   jobs           0
   cgroups        unsupported — no provider answers for cgroups

 796 more neighbours not shown — `near` lists them
```

(When something on the machine is busy, a `landmarks` block follows the exits — `high cpu`,
`recently changed` and the rest of the vocabulary below.)

Three things to read here.

**Exits are counted, not listed.** `processes 261` is an exit with 261 things behind it.
`look --all` fills each group's `members` instead of leaving it null — visible through
`look --all --json`; the text rendering still shows the counts, and drops the
"N more neighbours not shown" line.

**`jobs 0` and `cgroups unsupported` are different facts,** and the shell refuses to render
them the same way. See *Permissions are honest* below.

**Landmarks are computed, not decorated.** `high cpu`, `recently changed`, `restarting`,
`connection spike`, `storage pressure`, `privileged` and `user pinned` are the vocabulary, and
each threshold is a setting (`spatial.landmarks.*` — see [Configuration](Configuration)).

`look --changes 2m` adds what moved in that window; without a duration it uses
`spatial.look.change_window` (5m). The section reports what was observed, and it says `empty` —
"nothing changed" — only where something was watching the whole window. With the recorder off,
the session alone cannot prove that nothing happened, so the answer is `unknown`:

```text
local://~ > look --changes 2m
SYSTEM / PC12-Ubuntu   local

 exits
   COMPUTE        4
   NETWORK        7
   STORAGE        4
   CONTAINERS     0
   IDENTITY       3
   DEVICES        214

 changed
   unknown

 198 more neighbours not shown — `near` lists them
```

`start recorder` gives `look --changes` a source that can; see
[Time and History](Time-and-History). `look --json` gives you the whole `ono.place-view/1`
document:

```text
local://~ > look --json | from json | select label | to json
[{"label":"SYSTEM"}]
```

A place that has a filesystem boundary says so, which is the answer to "what am I actually
standing on":

```text
local://~ > enter /etc
local/directory//etc:///etc > look
/etc / PC12-Ubuntu   local/directory//etc

 boundary
   local path     /
   filesystem     ext4
   source         /dev/sda2
   remote         no

 exits
   children       241
   mount          1
   openers        unknown — available on request
   owner          unknown — available on request
```

`available on request` marks an exit that is expensive to count, so `look` leaves it until you
ask with `near`. For `owner` the answer is honest about a gap as well: no provider resolves a
directory's owner as a place yet (issue #206).

## `near` — what is next to me

`look` summarises; `near` streams the neighbourhood as objects, ranked and bounded.

```text
local://~ > near --limit 5
RELATION  DISPLAY_NAME  SPATIAL_TYPE  STATE
COMPUTE   processes     Process       available
COMPUTE   services      Service       available
COMPUTE   jobs          Job           available
COMPUTE   cgroups       Cgroup        available
NETWORK   interfaces    Interface     available
```

It is a stream of `ono.spatial-neighbor/1`, so the rest of the language applies:

```text
local://~ > enter compute
local/compute://~ > near --all --type process | where display_name == "systemd" | count
VALUE
1
```

`near <relation>` looks along one exit only. `--changed 30s` keeps the ones observed to move.
`--all` is the complete one-hop neighbourhood and may be expensive; the default is bounded on
purpose, because §34 budgets it.

## `enter` and `follow` — hierarchy is not the graph

This is the distinction the whole model rests on, and the shell will not let you blur it.

- **`enter`** walks the **canonical hierarchy** — the "where does this belong" tree.
- **`follow`** traverses a **relationship edge** — the "what is this connected to" graph.

An object keeps *every* relationship parent while naming exactly one canonical parent, so the
two questions never get confused. Ask the wrong one and you get told, by name:

```text
local://~ > follow compute
ono: Ono-Sendai-E1004 spatial.no_relation `compute` is a canonical child, not a relationship edge
  `enter COMPUTE` moves into it; `follow` traverses relationships only (spec v0.4 §6.4, §11.1)
```

`follow` is not a fuzzy jump. Where a relation reaches more than one neighbour it refuses and
lists the candidates, with no guess:

```text
local://~ > jump process/1
local/process/systemd://~ > follow children
ono: Ono-Sendai-E1002 spatial.ambiguous_selector `children` reaches 37 places:
  systemd-oomd  ono:lifetime:bc08d95c74a22ee73db55c1e9d9be250
  systemd-udevd  ono:lifetime:75363db5ee86efab93e952492f1c5eca
  …
  name which one — `follow children <selector>` — or list them with `near children` (spec v0.4 §6.4, §29.3)
```

Narrow it with a selector: from a process that listens on a port, `follow socket :8080` reaches
the listener `127.0.0.1:8080` and skips the connections that merely end there — an exact name outranks an alias, an alias outranks
containment, and among equals the shorter name is the more specific.

**A script never gets a picker.** Ambiguity is deterministic and fails. That rule is why a
spatial pipeline in a cron job behaves the same as it did at your terminal.

## Getting back: `up`, `back`, `home`, `trail`

| Command | Moves by |
|---|---|
| `up` | the canonical hierarchy — one step toward `SYSTEM` |
| `back` | your actual navigation history |
| `home` | straight to the root of the active host |
| `trail` | shows the history without moving |

They are genuinely different, and conflating them is the mistake the design exists to prevent:
`follow socket :443` then `up` lands in the socket's canonical parent; `back` lands where you
came from.

```text
local://~ > enter compute; enter processes; trail
MOVEMENT  FROM_NAME  TO_NAME    RELATION
enter     SYSTEM     COMPUTE    null
enter     COMPUTE    processes  null

local/compute/processes://~ > trail --compact
local > compute > processes
```

`trail --json` gives `ono.navigation-step/1` rows. The trail is session state and is **not**
persisted across restarts by default — `spatial.trail.persist` exists and is off, for privacy
and because a stale identity is worse than no identity.

`back` with nothing behind it is `Ono-Sendai-E1006 spatial.history_empty`; `up` at the root is
`E1005 spatial.no_parent`. Neither is a silent no-op:

```text
local://~ > back
ono: Ono-Sendai-E1006 spatial.history_empty this session has not moved yet, so there is nowhere to go back to
  `up` moves to the canonical parent instead, which is a different question (spec v0.4 §6.6, §40)
```

## `jump` and pins — moving without adjacency

`jump` goes straight to a resolved place, across scopes, without walking there:

```text
jump storage:/home          # <domain>:<key>
jump process/1842           # <type>/<key>
jump @edge-proxy            # a pin
```

It also takes a bare name and an exact spatial id. Where a name reaches several places it
refuses and lists them rather than picking one.

Pins are your own landmarks, and unlike the trail they **do** persist:

```text
local://~ > jump process/1
local/process/systemd://~ > pin --name init
NAME     SPATIAL_TYPE  PLACE_PATH               FRESHNESS
systemd  Process       local/compute/processes  fresh
local/process/systemd://~ > home
local://~ > jump @init
local/process/systemd://~ > trail --compact
local > compute > processes > systemd
```

`pin` answers with the place it pinned, as a row.

`unpin <name>` removes one; `unpin` alone removes the pin on the current place. A pinned place
shows up as a `user pinned` landmark in `look`.

## `find place` — discovery before naming

The point of the spatial layer is that you can find the listening web service **without knowing
that it is nginx**, or which pid it has. The two acceptance scenarios that prove this have a
house rule: no case may type the name of the object it discovers.

```text
local://~ > find place --where local.port == 631 --limit 3
NAME           SPATIAL_TYPE  PLACE_PATH               FRESHNESS
127.0.0.1:631  Listener      local/network/listeners  fresh
::1:631        Listener      local/network/listeners  fresh
```

`--where` is a real expression evaluated against each object as its provider described it.
`--type` restricts the spatial type, `--near <place>` anchors the search under one place,
`--limit` bounds it and `--all` says you meant it.

The result is a stream of places, so it composes both ways — into the pipeline, and into a
movement:

```text
local://~ > find place --where local.port == 631 | take 1 | enter
local/listener/127.0.0.1:631://~ > trail --compact
local > network > listeners > 127.0.0.1:631
```

`find place` sits beside `find file`; the bare `find` is still findutils. See *Names that
collide with Unix* below.

## It is all still the object pipeline

The spatial layer is not a separate world. Places go into pipelines and pipeline rows become
places:

```text
local://~ > look --json | from json | select label | to json
[{"label":"SYSTEM"}]

local://~ > enter compute
local/compute://~ > near --all --type process | where display_name == "systemd" | count
VALUE
1

local://~ > find place --where local.port == 631 | take 1 | enter
local/listener/127.0.0.1:631://~ >

local://~ > get user root | enter
local/user/root://~ >
```

What cannot become a place is raw bytes, and the refusal says so and parses nothing:

```text
local://~ > echo hello | enter
ono: Ono-Sendai-E1003 spatial.not_enterable `bytes` is not a place: raw command output has no spatial identity (spec v0.4 §37.2)
  an adapted command answers with typed objects one of which can be entered — `ip link | where name == "lo" | enter` — where `raw` deliberately keeps the bytes (spec v0.3 §1.17)
```

That last line is the v0.3 adapter layer and the v0.4 spatial layer agreeing with each other:
an *adapted* `ip link` produces typed objects that reconcile to the same place the native
provider knows, while `raw ip link` stays bytes and stays out of the index. See
[External Command Adapters](External-Command-Adapters).

## Identity survives pid reuse

A process is identified by a **lifetime descriptor**, not by its pid — that is what
`ono:lifetime:7163d0a8…` is in the `follow children` listing above. The consequence is the
thing you actually want: a process you visited that then exits becomes a **tombstone**, and the
replacement process that inherits its pid is a *different place*.

```text
local://~ > jump process/916969
local/process/tail://~ > kill process 916969 | count
VALUE
1
local/process/tail://~ > look
tail / PC12-Ubuntu   local/process/tail
 tombstone — exited 0s ago

 exits
   user           1
   children       0
   parent         0
   cgroup         0
   namespaces     0
   service        0
   sockets        unknown — /proc/916969/fd: No such file or directory (os error
   endpoints      unsupported — no provider answers for the `endpoints` of a Pro
   container      0
   files          unknown — /proc/916969/fd: No such file or directory (os error
…
```

A tombstone is visibly distinct from a place that never existed, keeps its trail record, and
refuses traversal. Caught in a script, the refusal reads:

```text
local/process/tail://~ > try { follow children } catch e { echo $e }
spatial.destination_gone: destination no longer exists: `tail` ended 78ms ago

local://~ > enter process/4000000
ono: Ono-Sendai-E1001 spatial.not_found no place is called `process/4000000`
  `find place <text>` searches the spatial index (spec v0.4 §6.8)
```

`E1007` means *it is gone*. `E1001` means *there is no such thing*. Those are different
answers, and a shell that gave you one for both would be lying about one of them.

Tombstones last `spatial.tombstone.lifetime` (1m by default) — long enough that `back` onto a
process that just exited arrives, short enough that nothing returns from the dead in the middle
of an investigation.

## Permissions are honest

Every neighbourhood group carries exactly one of six states:

| State | Means |
|---|---|
| `available` | the provider answered and there is something there |
| `empty` | the provider answered and there is nothing there |
| `permission_denied` | you may not see it |
| `unsupported` | nothing in this build can answer for it |
| `unknown` | the provider could not tell |
| `stale` | the index answered and it is older than allowed |

They stay distinct, always. `files — permission denied for 14 process FDs` and `files — 0` are
different facts, and denied is never rendered as an empty collection:

```text
local://~ > jump process/1; look
systemd / PC12-Ubuntu   local/process/systemd

 exits
   children       37
   cgroup         1
   user           1
   parent         0
   namespaces     permission denied — /proc/1/ns/pid: the kernel named no pid na
   service        0
   sockets        permission denied — /proc/1/fd: Permission denied (os error 13
   endpoints      unsupported — no provider answers for the `endpoints` of a Pro
   container      0
   files          permission denied — /proc/1/fd: Permission denied (os error 13

 29 more neighbours not shown — `near` lists them
```

The exit lines are cut at a fixed width; the namespace reason in full is
`/proc/1/ns/pid: the kernel named no pid namespace for this process` — a namespace link is
readable only for a process you may inspect, and pid 1 is not one.

Two more rules that follow from this: a reference field a provider left null is **not** an exit
with zero things behind it, and **navigation never escalates privilege**. Standing somewhere
gets you nothing that running the command as yourself would not.

## Places and the working directory

Entering a directory moves the place *and* `cd`s:

```text
local://~ > enter /etc
local/directory//etc:///etc >
```

Entering a process or a socket moves neither. And `PWD` never carries a non-directory place —
an external program always gets a real directory.

The reverse direction is a setting, `spatial.follow_cwd`, `storage-only` by default: a `cd`
moves the place only while the place is already in the filesystem family. So a `cd` cannot end a
process investigation:

```text
local/compute/processes://~/git/ono-sendai > cd /tmp
local/compute/processes:///tmp >
```

`always` synchronises everywhere, `never` nowhere.

## Other hosts are places

A linked host has a root of its own, distinct from the local one, and crossing to it is
announced in plain text — never implicit:

```text
local://~ > link host testbox --transport local
linked testbox (local): job link host host-key client-key process signal file dir user group env …
local://~ > jump testbox; look
ono: crossed the link `testbox`; this place is remote, on host testbox
testbox / testbox   testbox

 exits
   COMPUTE        4
   NETWORK        7
   …
```

The trail records the crossing. A hostname that is not a link is **refused**, not resolved —
`jump` opens no connection merely because a name resembles a known place
(`spatial.remote_search = explicit`). `map links` draws this host beside the ones you hold
links to; see [The Map](The-Map) and [Remote Links](Remote-Links).

## Names that collide with Unix

Three deliberate decisions (ADR-0124), and they are the ones most likely to surprise you:

| Name | Belongs to | The Unix program |
|---|---|---|
| `look` | the spatial command | still there as `exec:look` |
| `find` | findutils, unchanged | the spatial search is `find place`, beside `find file` |
| `map` | the spatial command | there is no `map(1)` to collide with |

`look` shadowing util-linux `look(1)` is why switching the layer off is a *refusal*, never an
absence — see below.

## Switching it off

`spatial.enabled = false` stops the spatial layer. The verbs do not vanish, because a
disappearing `look` would silently start feeding you a word list from `/usr/bin/look`. They
refuse, by name:

```text
local://~ > set config spatial.enabled = false; look
ono: Ono-Sendai-E1009 spatial.unsupported `look` is a spatial command and `spatial.enabled` is false
  set `spatial.enabled = true` to navigate again (spec v0.4 §47)
```

So a script can branch on the configuration — `try { look } catch e { $e.name }` reads
`spatial.unsupported` — and nothing has to be guessed from a missing command. The setting is read live, so
it takes effect on the very next statement. Everything else keeps working: the whole typed
pipeline, and the external `look` on `$PATH`.

With the layer off, the v0.2 `enter <target>` still pushes its context frame and no longer moves
the place, and `cd` synchronises nothing. A place nothing will answer for is not a place.

## Places in time

The session has a time coordinate beside its place. `at -10m` moves it, and `look`, `near`,
`map`, `find place`, `enter`, `follow`, `jump` and `up` then answer from what was recorded at
that instant — an exit that only exists today does not appear, and a place that did not exist
then says so. `now` returns. The prompt carries the instant and a word for how complete the
reconstruction is:

```text
local://~ > at -2s
@09:03:13 [PAST?]  -2s
coverage partial
```

`[PAST?]` means partial: some of what you are about to read is unknown, and it will say which.
Where nothing recorded the instant, `at` refuses with `temporal.not_recorded` (E1302) and leaves
you in the present. Mutations are refused while you stand in the past.
[Time and History](Time-and-History) has the rest.

## How this relates to the context stack

v0.2's context stack (`enter service nginx`, `leave`) is still here and still does what
[Context and Navigation](Context-and-Navigation) describes: it contributes an implicit selector,
an execution location and an environment overlay.

What changed in v0.4 is that **both spellings of `enter` move the current place** (ADR-0142), so
they are one action reached by two grammars — and therefore they share one refusal. A failed
`enter` is `Ono-Sendai-E1001 spatial.not_found`, whichever grammar you used (ADR-0191). If you
have a v0.3 script catching `resolve.target_not_found` around an `enter`, that is the one
breaking change to know about.

`resolve.target_not_found` keeps every other job it had — an unknown verb/target pair, a `set`
of a target nothing serves, a selector that names nothing for a command that is not navigation.

## The refusals, in one table

| Code | Selector | When |
|---|---|---|
| E1001 | `spatial.not_found` | no place answers to this selector |
| E1002 | `spatial.ambiguous_selector` | more than one does, and none is obvious |
| E1003 | `spatial.not_enterable` | it exists, but it is not a place you can stand in |
| E1004 | `spatial.no_relation` | no relation of that name leaves this place |
| E1005 | `spatial.no_parent` | `up` from the root |
| E1006 | `spatial.history_empty` | `back` with an empty trail |
| E1007 | `spatial.destination_gone` | the place is a tombstone |
| E1008 | `spatial.permission_denied` | you may not see behind this place |
| E1009 | `spatial.unsupported` | no provider answers, or the layer is off |
| E1010 | `spatial.stale` | the index's answer is older than allowed |
| E1011 | `spatial.remote_unavailable` | the host this place belongs to is unreachable |
| E1012 | `spatial.scope_violation` | the movement would cross a boundary this session may not |
| E1013 | `spatial.map_too_large` | the map cannot be drawn honestly at this budget |
| E1014 | `spatial.identity_conflict` | two observations claim to be one object and disagree |

Every one of them is a structured value a script can read. See
[Errors and Exit Codes](Errors-and-Exit-Codes).

## `help spatial`

```text
local://~ > help spatial
spatial  —  Moving through the system as a space (spec v0.4 §6, §38.1).

  look                     see where you are and what is nearby
  map                      see topology
  enter                    move into a visible child or object
  follow                   traverse a relationship
  jump                     move directly to another known place
  back                     return along your trail
  up                       go to the canonical parent
  home                     return to the system root
  near                     query neighbouring objects
  find place               search known places
  trail                    inspect where you moved
  pin / unpin              keep a place as a landmark of your own, across sessions
```

Each command has a generated reference page (`help look`, `help find place`), and those pages
are held against the machine-readable registries on every gate run — so they cannot drift from
what the binary does.

---

Next: [The Map](The-Map). Or back to [Command Index](Command-Index).
