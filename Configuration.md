# Configuration

Ono's config file is an Ono script. Not TOML, not YAML — the same language you type at the
prompt, which means `explain` works inside it and there is exactly one syntax to learn.

Settings are typed, layered, and every value can tell you which file and line set it. The
catalogue is **26 keys** in v0.4.0, up from five: the spatial interface brought nineteen of its
own, and themes and the prompt's source-control segment brought two more. Three of the
original five are still recorded rather than read; the table at the end says which.

## Where it lives

Layers, later overriding earlier:

```text
1. built-in defaults                        provenance: default
2. /etc/ono/config.ono                      provenance: system
3. $XDG_CONFIG_HOME/ono/config.ono          provenance: user   (default ~/.config/ono)
4. ONO_* environment variables              provenance: environment
5. command-line options to `ono`            provenance: invocation
```

| Variable / flag | Effect |
|---|---|
| `ONO_CONFIG=<file>` | use exactly this file, replacing layers 2 and 3 |
| `ONO_CONFIG_DIR=<dir>` | relocate the whole user config tree |
| `--config <path>` | same as `ONO_CONFIG`, for one invocation |
| `--no-config` | skip layers 2–4 entirely — your escape hatch |
| `ONO_PLUGIN_PATH` | where KUANG/11 packages live |
| `ONO_KUANG_SYSTEM_TRUST` | the machine-wide publisher trust store (default `/etc/ono/kuang/trust.yaml`) |
| `XDG_STATE_HOME` | where history, pins and the KUANG/11 audit trail go |
| `NO_COLOR` | plain output, whatever its value |

## What you can write in it

```ono
# ~/.config/ono/config.ono

set config render.table.max_rows = 50
set config theme.name = neon
set config spatial.landmarks.high_cpu = 90
set env EDITOR = hx

let marker = "hello from the config"

fn helper() { echo hi }
alias ll = get dir --all
```

All of it reaches the session — the setting, the variable, the binding, the function and the
alias:

```text
local://~ > echo $marker
hello from the config
local://~ > helper
hi
local://~ > get config render.table.max_rows | select value layer line
VALUE  LAYER  LINE
50     user   3
```

A key that is not in the catalogue is refused with the nearest real key as a hint, so write
`get config` first and pick from the list. `set config prompt.identity = false` — a plausible
guess from the specification — prints `Ono-Sendai-E0202 there is no setting prompt.identity`
at every startup and changes nothing.

## Config mode: it sets, it does not run

The file is evaluated in a restricted mode. It may set values and define bindings; it may not
run an external command, reach the network, do provider I/O beyond reading the config tree, or
load a plugin.

```text
ono: Ono-Sendai-E0702 a configuration file may not run this command
  configuration is declarative: it sets values with `set`, removes them with `remove`, and
  defines functions and aliases. It runs nothing else — not an external command, and not one
  of the shell's own.
```

This is why startup is quiet and fast: nothing is eager, no plugin loads, no network is
touched, and the shell reaches a prompt in single-digit milliseconds on ordinary hardware.

## A bad config never stops the shell from starting

```text
local://~ > ono
ono: Ono-Sendai-E0001 expected the end of the statement, found `fine` (line 2, column 11)
  let ok = "fine"
            ^^^^
```

You get a diagnostic pointing at the span, the file is skipped from that point, and you get a
prompt. A shell that refuses to start because one line of its config is wrong has taken away
the only tool that could fix it.

`--no-config` gets you a guaranteed-clean session if you ever manage something more creative.

## The settings, and where each one came from

`get config` is the catalogue with provenance. Every row says which layer won and, for the two
file layers, which file and line:

```text
local://~ > get config prompt.
KEY          VALUE  LAYER    SOURCE
prompt.path  smart  default  null
prompt.vcs   true   default  null
```

`get config render.` narrows to a prefix, `get config --overridden` shows every layer's value
for each key (effective last), and `get config --problems` returns the diagnostics from loading
the layers as values. Through `to json` each row also carries `type`, `default_value` and a
`description` that says whether anything reads the setting yet:

```text
local://~ > get config theme.name | to json
[{"key":"theme.name","value":"ono","type":"string","layer":"default","source":null,"line":null,
  "default_value":"ono","description":"Which theme paints the semantic tokens of spec §44: a theme
  this build ships (`ono`, `neon`), or the name of a `themes/<name>.toml` beside the
  configuration (spec §30, ADR-0332)."}]
```

Settings are typed. `set config` alone is quiet, like `set env`; pipe it to see the result:

```text
local://~ > set config render.table.max_rows = 2 | to json
[{"changed":true,"duration":"9600ns","error":null,"message":"render.table.max_rows set at the invocation layer","operation":"ono.config.set","status":"success","target":{"key":"render.table.max_rows"}}]

local://~ > set config render.table.max_rows = "many"
ono: Ono-Sendai-E0201 `render.table.max_rows` is an int, and a string is not one
  `render.table.max_rows` is declared as int; the setting keeps its current value

local://~ > set config no.such.key = 1
ono: Ono-Sendai-E0202 there is no setting `no.such.key`
  `get config` lists every setting
```

A rejected assignment changes nothing — the earlier layer's value stays in force. A bad line in
a file is reported at startup and kept in `get config --problems`; the shell starts regardless.

`ONO_*` variables map onto the same keys, dots becoming underscores:

```text
$ ONO_RENDER_TABLE_MAX_ROWS=3 ono -c 'get config render.table.max_rows | select value layer'
VALUE  LAYER
3      environment
```

### Shell and rendering

| Key | Type | Default | Read by |
|---|---|---|---|
| `render.table.max_rows` | int | 1000 | every rendered table; `0` shows every row, otherwise a visible `... N more` line |
| `theme.name` | string | `ono` | the semantic tokens of spec §44 — `ono` and `neon` ship with the build, or the name of a `themes/<name>.toml` beside your config |
| `prompt.vcs` | bool | true | the prompt's `git:<branch>` segment, read from the checkout's own files |
| `safety.confirm.bulk_threshold` | int | 100 | mutations: more targets than this and the command refuses with E0701 until you write `--confirm` |
| `prompt.path` | string | `smart` | recorded; no prompt style reads it yet |
| `history.result_cache` | bytesize | 64 MiB | recorded; retention is counted in results today |
| `safety.confirm.remote_destructive` | bool | true | recorded; confirmation is not interactive yet |

Those last three are accepted so that a config file written from the specification is not
refused; their `description` says so in as many words.

### The spatial interface

Nineteen keys, all read. The behaviour behind them is [Spatial Navigation](Spatial-Navigation)
and [The Map](The-Map).

| Key | Type | Default | What it decides |
|---|---|---|---|
| `spatial.enabled` | bool | true | whether the spatial layer is active at all. False makes every spatial verb refuse **by name** (`spatial.unsupported`) rather than vanish — see below |
| `spatial.startup_horizon` | bool | true | whether an interactive session opens with the compact `look` |
| `spatial.follow_cwd` | string | `storage-only` | how `cd` and the current place stay related: `storage-only`, `always`, `never` |
| `spatial.remote_search` | string | `explicit` | whether discovery reaches across links. `explicit` means never until asked, and `jump` opens no connection because a name resembles a known place |
| `spatial.trail.persist` | bool | false | whether the navigation trail survives a restart. Off for privacy and stale identity; **pins persist regardless** |
| `spatial.tombstone.lifetime` | duration | `1m` | how long a place that went away stays reachable as a tombstone |
| `spatial.look.change_window` | duration | `5m` | how far back `look --changes` and the change landmarks reach |
| `spatial.map.mode` | string | `auto` | how `map` renders: `auto`, `text`, `fullscreen` |
| `spatial.map.node_budget` | int | 100 | how many nodes a map may draw before it clusters, and above which it refuses with `spatial.map_too_large` |
| `spatial.map.live` | bool | false | whether a map subscribes to change by default |
| `spatial.map.keys` | string | *(empty)* | full-screen key bindings, `<action>=<key>` separated by commas — `close=q, enter=Enter`. Empty leaves the default table in force |
| `spatial.live.interval` | duration | `500ms` | how often a live view re-reads a source that does not announce its own changes |
| `spatial.reduced_motion` | bool | false | suppresses animation in live views. What is shown is unchanged; only the movement between frames is |
| `spatial.landmarks.enabled` | bool | true | whether the landmark engine runs |
| `spatial.landmarks.high_cpu` | int | 80 | CPU percent at or above which an object is a `high_cpu` landmark |
| `spatial.landmarks.high_memory` | int | 25 | share of the host or cgroup memory budget, in percent, for `high_memory` |
| `spatial.landmarks.restart_loop` | int | 3 | restarts within the change window that make a `restarting` landmark |
| `spatial.landmarks.connection_spike` | int | 100 | new connections within the change window that make a `connection_spike` |
| `spatial.landmarks.storage_pressure` | int | 90 | used share of a filesystem, in percent, for `storage_pressure` |

`spatial.enabled` is the one key read from the session's live settings on every command rather
than snapshotted at startup, so it takes effect on the very next statement:

```text
local://~ > set config spatial.enabled = false; look
ono: Ono-Sendai-E1009 spatial.unsupported `look` is a spatial command and `spatial.enabled` is false
  set `spatial.enabled = true` to navigate again (spec v0.4 §47)
```

That is deliberate, and it is worth understanding why. `look` shadows util-linux `look(1)`. If
switching the layer off *removed* the command, a session would silently change what `look`
means and start feeding scripts a word list. A refusal is also something a script can branch on
— `try { look } catch e { $e.name }` reads `spatial.unsupported` — where a missing command is
indistinguishable from a misconfigured shell.

## What you can control right now

| Want | How |
|---|---|
| shorter tables | `set config render.table.max_rows = 50`, or `ONO_RENDER_TABLE_MAX_ROWS=50` |
| a different palette | `set config theme.name = neon`, or drop a `themes/mine.toml` beside your config and name it |
| no git branch in the prompt | `set config prompt.vcs = false` |
| a quiet start, with no horizon | `set config spatial.startup_horizon = false` |
| no spatial layer at all | `set config spatial.enabled = false` |
| `cd` to move the place everywhere | `set config spatial.follow_cwd = always` |
| a bigger map | `set config spatial.map.node_budget = 500` |
| a trail that survives a restart | `set config spatial.trail.persist = true` |
| fewer landmarks | raise `spatial.landmarks.high_cpu`, or `spatial.landmarks.enabled = false` |
| no animation in live views | `set config spatial.reduced_motion = true` |
| a lower (or higher) bulk-confirmation threshold | `set config safety.confirm.bulk_threshold = 10` |
| no colour | `NO_COLOR=1` in your environment |
| a different config file | `ONO_CONFIG=/path/to/file.ono` |
| no config at all | `ono --no-config` |
| where plugins are found | `ONO_PLUGIN_PATH=/path/to/plugins` |
| where history and pins go | `XDG_STATE_HOME=/path` |
| an environment variable everywhere | `set env NAME = value` in the config file |
| a function or alias everywhere | `fn name() { … }` / `alias name = …` in the config file |

## The startup sequence, for the curious

```text
1. read argv                 no I/O
2. resolve directories       environment only
3. load config layers        bounded file reads, no network, no plugins; a bad line is a diagnostic, not a refusal
4. build the context         cwd, environment, link = local
5. open history lazily       not read until the first recall
6. print the identity line   only when stdin and stdout are both terminals
7. draw the horizon          one `look`, only at a terminal, only if `spatial.startup_horizon`
8. prompt
```

Providers are constructed on first use. The command registry is a static table built at compile
time. Completion is answered from the providers without ever blocking the prompt. That is the
whole reason `ono -c true` returns before you notice.

Step 7 is the one addition v0.4 made to startup, and it costs exactly one `look` — bounded by
`look`'s own budget, not by a second one. It never runs in a script, because nothing spatial is
printed where there is no terminal.

---

Next: [Scripting](Scripting).
