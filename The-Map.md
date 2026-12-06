# The Map

`map` draws the bounded, ranked graph around a place. It is the one command in Ono with four
different renderings, and which one you get depends entirely on what is on the other end of
standard output — which is the point. A map that assumed a terminal would be useless in a
pipeline, and a map that never used one would be a waste of the terminal you have.

| Where the output goes | What you get |
|---|---|
| a pipe or a file | text, with layout collapsed to fit — never semantics |
| `--json` | a bounded `ono.spatial-map/1` graph document, no terminal involved |
| a real PTY | the full-screen navigable view |
| a PTY with `--live` | the same view, redrawn as the machine moves |

## The text map

```text
local://~ > enter compute
local/compute://~ > map
map COMPUTE  L4  30 nodes  partial

  COMPUTE
  ├─ processes
  │  ├─ + 119 more in processes
  │  ├─ cpuhp/0  sleeping
  │  ├─ cpuhp/1  sleeping
  …
  │  ├─ chronyd (pid 4915)  sleeping
  │  └─ chronyd (pid 4925)  sleeping
  ├─ services
  │  ├─ + 120 more in services
  │  ├─ blockdev@dev-loop10.target  inactive
  │  ├─ apport-autoreport.service  inactive
  │  ├─ apt-daily-upgrade.timer  active
  …
  ├─ jobs
  └─ cgroups
     ├─ /
     ├─ /dev-hugepages.mount
…
```

The header line is the contract in five words: what is centred, the zoom level, how many nodes
were drawn, and whether that is the whole story. `partial` means it is not — and the `+ 119
more in processes` rows say exactly where the rest went. A map that only left things out says
`bounded`; `partial` says more — a place it drew holds a refusal (the open files of root's
processes are not this user's to read), and a map with a hole in it is never called complete.

A `◆` marks a landmark, with its reasons spelled out (`◆ high cpu recently changed`). Nothing on
that line is decoration.

## Zoom and clustering

Five canonical levels:

| Level | Shows |
|---|---|
| `0` SYSTEM | the host |
| `1` DOMAIN | the six canonical domains |
| `2` COLLECTION | the collections inside them |
| `3` ENTITY | individual objects |
| `4` DETAIL | an object's own internals |

Without `--zoom` the map folds nothing, and the header names the finest level among what it drew
— `L3` for the map of `SYSTEM`, `L4` for `COMPUTE`, because control groups, like sockets, files,
namespaces and addresses, sit at the detail level.

```text
local://~ > map --zoom 1
map SYSTEM  L1  7 nodes  bounded

  SYSTEM
  ├─ COMPUTE
  ├─ NETWORK
  ├─ STORAGE
  ├─ CONTAINERS
  ├─ IDENTITY
  └─ DEVICES

  233 more not drawn (233 aggregated)
```

A place finer than the level you asked for is drawn as its canonical ancestor at that level —
it is not dropped.

When there is more than the budget allows, the map **clusters, and never truncates
arbitrarily**, and it counts what it did:

```text
local://~ > map --json | from json | select hidden | to json
[{"hidden":{"count":210,"clustered":210,"aggregated":0}}]
```

`spatial.map.node_budget` (100 by default) is the line. Above it the map clusters; where even
clustering would not fit honestly, it refuses with `Ono-Sendai-E1013 spatial.map_too_large`
and draws nothing misleading. Narrow the scope, lower the zoom, or raise the
budget.

A cluster groups by canonical collection unless you ask for another dimension
*(new in v0.6.4)*: `map --cluster user`, `--cluster service` or `--cluster container` groups what
was not drawn by what the objects' own records state. Only the largest groups get a cluster of
their own; the rest, and objects that state nothing, stay counted with their collection
(ADR-0981):

```text
local/compute://~ > map --cluster user
map COMPUTE  L4  30 nodes  partial

  COMPUTE
  ├─ processes
  │  ├─ + 114 more in processes (user root)
  …
  │  ├─ + 1 more in processes (user messagebus)
  …
  359 more not drawn (359 clustered)
```

The map of a directory draws its entries and clusters the rest by kind (ADR-0976), and marks
what changed recently:

```text
local://~ > map /etc
map /etc  L4  30 nodes  partial

  /etc
  ├─ + 116 more in /etc (directories)
  ├─ + 99 more in /etc (files)
  ├─ /etc/bluetooth
  ├─ /etc/apt
  …
```

`map --expand <cluster>` draws a cluster's members instead of the cluster. It is a **view
action**: it never changes where you are standing.

## Narrowing what is drawn

| Option | Effect |
|---|---|
| `--depth <n>` | how many hierarchy hops; 2 by default |
| `--relations a,b` | keep only these relations' edges |
| `--type process,service` | keep only nodes of these spatial types |
| `--all` | the explicit larger bound the default is not — still inside the node budget |
| `--cluster user\|service\|container` | cluster what was not drawn along that dimension |
| `--focus <node>` | centre the view on one node |
| `--plan <plan>` | overlay a change plan: which drawn objects it would touch, and which a recovery asset covers |
| `<selector>` | map *that* place without moving there |

Two rules worth internalising, because they are what make the map safe to reason about:

**Filtering removes edges; it never creates one.** `--relations` cannot make two nodes adjacent
that were not.

**`--type` narrows the bounded map; it never re-selects what fills it.** The answer is
always a subset of the same map you would have got without it, and whatever it removed is
counted in `hidden`. So `map --type process` is not "the process map" — it is "this map, minus
what is not a process", which is a different and more honest thing.

## `map --json`

A bounded graph document that depends on no terminal at all:

```text
local://~ > map --json | from json | select zoom_level completeness | to json
[{"zoom_level":3,"completeness":"bounded"}]
```

The envelope carries `map_id`, `center`, `focus`, `scope`, `zoom_level`, `nodes`, `edges`,
`clusters`, `landmarks`, `hidden`, `generated_at`, `completeness`, `live_capable`, `live`,
`freshness`, `change_source`, `changes`, and — for `map links`, since v0.6.6 — `federation`
and `correlations`. Nodes carry their `id`, `object_ref`, `space`,
`label`, `type`, `state`, `canonical_parent`, `landmark_reasons` and `depth`; edges carry
`source`, `target`, `relation` and confidence.

`freshness` is one of `event_driven`, `polled`, `cached`, `stale` or `partial`, and it is not
optional flavour — a map that was polled says `polled`, every time.

## The full-screen view

At a real PTY, `map` opens the navigable view. `spatial.map.mode` decides: `auto` (the
default), `text` or `fullscreen`. At a dumb terminal `map` draws the text map whatever the
setting says *(new in v0.7)*. Names in the view — process names, file names, labels a package
sent — pass the same sanitiser as every other terminal writer since v0.7, the first frame
included: a control character is drawn as a visible escape and never reaches the terminal.

| Key | Action |
|---|---|
| arrows / `hjkl` | move focus among visible nodes |
| Tab / Shift-Tab | next / previous logical node |
| **Enter** | **enter the focused node** |
| `f` | follow the selected relation, when unambiguous |
| `b` / Backspace | back |
| `u` | up |
| `/` | search the map, then everything beyond it |
| `z` `+` `-` | zoom |
| `r` | refresh |
| `w` | toggle live |
| `i` | inspect the focused object or relation |
| `p` | pin / unpin |
| `Esc` | close the view, keeping the current place |
| `?` | help |

Bindings are configurable through `spatial.map.keys`, as `<action>=<key>` pairs:
`set config spatial.map.keys = "close=q, enter=Enter"`. The semantic actions are fixed; the keys
are not.

**Moving focus never moves the shell.** Only Enter does. This is the rule that makes the view
safe to explore with the arrow keys — you cannot wander your session somewhere by accident, and
`Esc` leaves you exactly where you started.

`/` searches the drawn lines first and moves the cursor to a match. Where nothing drawn matches,
it runs the search `find place <text>` runs and lists what it found over the map — name, kind
and place path, twelve at most and a count for the rest *(new in v0.6.4)*. Searching is a view
action too: nothing moves, and `jump <name>` is how you go there (ADR-0984).

Since v0.8 the full-screen map takes the terminal through the one lease the
[Deck](The-Deck) also uses. At the normal prompt nothing changes; inside the Deck the map
appears in the Deck's result area with its own keys — Esc closes it, Ctrl-G returns to the
command line.

## `map --live`

```text
map --live
```

At an interactive terminal this is the full-screen view, redrawn as things change. Where the
values are consumed instead, it is a **stream**: the first value is the current state, and every
value after it is something that moved.

Two honesty rules apply, the same ones [Live Watching](Live-Watching) describes:

- **Motion always means real change**, never decoration. A frame changes only when the system
  did, and the views draw no transition between frames — so `spatial.reduced_motion`, which is
  there to suppress such animation, has nothing to switch off.
- **Polling is explicit.** Where a source announces its own changes the map subscribes and says
  `event_driven`; where it does not, it re-reads every `spatial.live.interval` (500 ms) and says
  `polled`. It never claims the kernel told it something the kernel did not.

The acceptance suite proves the case that matters: with `--live`, an edge **appears** when a
connection opens and **vanishes** when it closes.

## `map links` — the federated view

This host beside the hosts this session holds links to:

```text
local://~ > link host testbox --transport local
linked testbox (local): 35 targets: job link host host-key client-key peer-key process signal and 27 more
local://~ > map links
map SYSTEM  L0  2 nodes  complete

  SYSTEM

  also here
    testbox  connected  — host.linked_to

  relations
    SYSTEM ──▸ testbox  host.linked_to (exact)
```

`map links --json` gives the same as a document. It draws only links this session actually
holds — it opens nothing to find out, because discovery does not cross a link unless you ask
(`spatial.remote_search = explicit`).

Drawing the map measures the links *(new in v0.6.6)*: every connected agent link is probed side
by side, at most 2 s each, and a measurement is reused for 5 s. The edge carries the result as
evidence (`"latency":"643004ns"`), next to the handshake's `round_trip`, `last_seen` and
`same_host_as`, which name two links whose far sides run the same boot of the same kernel. Such
links stay two scopes: a place is identified through the link it was reached by, and
`same_host_as` is context beside the map (ADR-0985, ADR-1095).

Two options reach further, both through the links already held — neither dials anything:

- **`map links --depth 2`** asks each connected agent link for its own link table (at most 32
  peers, 5 s each) and draws the far links as `inferred` edges, with the far side's claim beside
  them, under `far links`. A cycle, a host reached two ways and a host two peers report are
  drawn once, and `federation` in the JSON says what each link answered. Depth 3 is refused:

  ```text
  local://~ > map links --depth 3
  ono: error: Ono-Sendai-E0201 type.mismatch `map links --depth` is 1 or 2, not 3
    help: a linked host tells about the links it holds; it asks nobody further on your behalf, so a third hop is never drawn (ADR-1097)
  ```

- **`map links --connections`** reads each far side's socket and address tables and draws a
  `connection.reaches_host` edge from a local connection to the linked host it reaches, on
  graded evidence: the far side's socket table holding the mirror is `strong`, the remote
  address being one of the far side's addresses `inferred`, and evidence that fits several
  links is `ambiguous` and draws nothing (ADR-1098). `follow host --resolve` from one connection
  does the same for that connection and moves there; see
  [Spatial Navigation](Spatial-Navigation#other-hosts-are-places).

See [Remote Links](Remote-Links).

## A map of the past

`map` answers at the session's time coordinate like every other spatial command. After
`at -10m`, the map is the topology that was reconstructable ten minutes ago: an exit that only
exists today is absent, a relation added since is not drawn, and a stretch nothing observed is
drawn as a gap. The header carries `[PAST?]` unless the reconstruction's coverage is complete,
which is `[PAST]`; since v0.7 the two are never collapsed. A historical map reads from the
nearest trusted checkpoint up to the present (ADR-1067). In a live map, `Space` pauses the view's cursor and `[` / `]` step through
significant events while the machine keeps running. See [Time and History](Time-and-History).

## Packages can extend the geography

A KUANG/11 package may assert relationship edges, and they stay out of the map until the
package's capability is granted. Once they appear, they carry the contributing package as their
origin — so you can always tell a kernel-asserted edge from one a plugin claimed. Through a
relation, a package asserts edges and never creates a place: the host resolves both ends, and an
end nothing answers to contributes no edge (ADR-0194).

Since v0.6.5 a relation shape may carry a name and a cost —
`<from>-><to>; name=<word>; cost=<cheap|normal|expensive|privileged|remote>`. `follow` takes the
name, and a relation declared beyond `normal` reads `available on request` in a default `look`.
A relation may lead into another package's kind of place; `follow` then loads the package that
contributes it. Edges a package pushes with `relations.contribute` are kept for the session and
drawn in the same registry `look`, `follow` and `map` read. See
[Plugins (KUANG/11)](Plugins-KUANG-11).

## What is rough

- `map --type <t>` labels the header and root node with the raw spatial id
  (`map ono:stable:5b2835170ab375fb99a600fda3d72d1b  L4  10 nodes  partial`), where the
  unfiltered `map` from the same place says `map COMPUTE`. Cosmetic; the graph itself is right.
- `high memory` measures against the host's memory, also inside a container place; a cgroup's
  memory limit as the budget is issue #307. "Unusually high traffic" has no landmark, because no
  provider states a rate (issue #306).
- A machine held by two links is drawn twice, once per link; `same_host_as` says they are one.
- The full-screen view is proven by the PTY acceptance cases rather than described here in
  detail — if you want to know exactly what is asserted, `docker/acceptance/cases/107-spatial-interactive.case`
  and `108-spatial-live.case` are readable.

---

Next: [Live Watching](Live-Watching). Or back to [Spatial Navigation](Spatial-Navigation).
