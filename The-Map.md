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
map COMPUTE  L3  30 nodes  partial

  COMPUTE
  ├─ processes
  │  ├─ systemd  sleeping
  │  ├─ + 115 more in processes
  │  ├─ cpuhp/0  sleeping
  │  ├─ cpuhp/1  sleeping
  …
  │  ├─ chronyd (pid 1275)  sleeping
  │  └─ chronyd (pid 1285)  sleeping
  ├─ services
  │  ├─ + 116 more in services
  │  ├─ blockdev@dev-loop2.target  inactive
  │  ├─ apport-autoreport.timer  inactive
  │  ├─ basic.target  active
…
```

The header line is the contract in five words: what is centred, the zoom level, how many nodes
were drawn, and whether that is the whole story. `partial` means it is not — and the `+ 115
more in processes` rows say exactly where the rest went.

A `◆` marks a landmark, with its reasons spelled out (`◆ high cpu recently changed`). Nothing on
that line is decoration.

## Zoom and clustering

Five canonical levels:

| Level | Shows |
|---|---|
| `0` SYSTEM | the host |
| `1` DOMAIN | the six canonical domains |
| `2` COLLECTION | the collections inside them |
| `3` ENTITY | individual objects — the default |
| `4` DETAIL | an object's own internals |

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

  232 more not drawn (232 aggregated)
```

A place finer than the level you asked for is drawn as its canonical ancestor at that level —
it is not dropped.

When there is more than the budget allows, the map **clusters, and never truncates
arbitrarily**, and it counts what it did:

```text
local://~ > map --json | from json | select hidden | to json
[{"hidden":{"count":209,"clustered":209,"aggregated":0}}]
```

`spatial.map.node_budget` (100 by default) is the line. Above it the map clusters; where even
clustering would not fit honestly, it refuses with `Ono-Sendai-E1013 spatial.map_too_large`
and draws nothing misleading. Narrow the scope, lower the zoom, or raise the
budget.

`map --expand <cluster>` draws a cluster's members instead of the cluster. It is a **view
action**: it never changes where you are standing.

## Narrowing what is drawn

| Option | Effect |
|---|---|
| `--depth <n>` | how many hierarchy hops; 2 by default |
| `--relations a,b` | keep only these relations' edges |
| `--type process,service` | keep only nodes of these spatial types |
| `--all` | the explicit larger bound the default is not — still inside the node budget |
| `--focus <node>` | centre the view on one node |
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
`freshness`, `change_source` and `changes`. Nodes carry their `id`, `object_ref`, `space`,
`label`, `type`, `state`, `canonical_parent`, `landmark_reasons` and `depth`; edges carry
`source`, `target`, `relation` and confidence.

`freshness` is one of `event_driven`, `polled`, `cached`, `stale` or `partial`, and it is not
optional flavour — a map that was polled says `polled`, every time.

## The full-screen view

At a real PTY, `map` opens the navigable view. `spatial.map.mode` decides: `auto` (the
default), `text` or `fullscreen`.

| Key | Action |
|---|---|
| arrows / `hjkl` | move focus among visible nodes |
| Tab / Shift-Tab | next / previous logical node |
| **Enter** | **enter the focused node** |
| `f` | follow the selected relation, when unambiguous |
| `b` / Backspace | back |
| `u` | up |
| `/` | search the map |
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

## `map --live`

```text
map --live
```

At an interactive terminal this is the full-screen view, redrawn as things change. Where the
values are consumed instead, it is a **stream**: the first value is the current state, and every
value after it is something that moved.

Two honesty rules apply, the same ones [Live Watching](Live-Watching) describes:

- **Motion always means real change**, never decoration. The setting `spatial.reduced_motion` is
  meant to suppress the animation between frames; in this build it has no effect yet
  (issue #210).
- **Polling is explicit.** Where a source announces its own changes the map subscribes and says
  `event_driven`; where it does not, it re-reads every `spatial.live.interval` (500 ms) and says
  `polled`. It never claims the kernel told it something the kernel did not.

The acceptance suite proves the case that matters: with `--live`, an edge **appears** when a
connection opens and **vanishes** when it closes.

## `map links` — the federated view

This host beside the hosts this session holds links to:

```text
local://~ > link host testbox --transport local
linked testbox (local): job link host host-key client-key process signal file dir user group env …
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
(`spatial.remote_search = explicit`). See [Remote Links](Remote-Links).

## A map of the past

`map` answers at the session's time coordinate like every other spatial command. After
`at -10m`, the map is the topology that was reconstructable ten minutes ago: an exit that only
exists today is absent, a relation added since is not drawn, and a stretch nothing observed is
drawn as a gap. In a live map, `Space` pauses the view's cursor and `[` / `]` step through
significant events while the machine keeps running. See [Time and History](Time-and-History).

## Packages can extend the geography

A KUANG/11 package may assert relationship edges, and they stay out of the map until the
package's capability is granted. Once they appear, they carry the contributing package as their
origin — so you can always tell a kernel-asserted edge from one a plugin claimed. A package
asserts edges; it never creates a place (ADR-0194). See [Plugins (KUANG/11)](Plugins-KUANG-11).

## What is rough

- `map --type <t>` from inside a domain labels the header and root node with the raw spatial id
  (`map ono:stable:5b2835170ab375fb99a600fda3d72d1b  L3  14 nodes  partial`), where the
  unfiltered `map` from the same place says `map COMPUTE`. Cosmetic; the graph itself is right.
- Landmarks and clustering are thinner than the specification (issue #209): the high-memory
  and restart-loop landmarks cannot fire, the four network landmarks (interface down, route
  change, high traffic, new peer) have no word yet, clusters form only by canonical collection,
  and a redirected `map` honours `COLUMNS` where every other view assumes 80.
- The full-screen view's `/` searches only what is drawn and does not reach `find place`, and
  completion asks no provider, so `enter <TAB>` in an unvisited collection offers no members
  (issue #212).
- `map links` draws one hop, shows no latency and no "last seen", does not recognise a
  connection whose far end is a linked host, and shows a machine held by two links twice
  (issue #213).
- `spatial.reduced_motion` changes nothing yet (issue #210).
- The full-screen view is proven by the PTY acceptance cases rather than described here in
  detail — if you want to know exactly what is asserted, `docker/acceptance/cases/107-spatial-interactive.case`
  and `108-spatial-live.case` are readable.

---

Next: [Live Watching](Live-Watching). Or back to [Spatial Navigation](Spatial-Navigation).
