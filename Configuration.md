# Configuration

Ono's config file is an Ono script. Not TOML, not YAML — the same language you type at the
prompt, which means `explain` works inside it and there is exactly one syntax to learn.

Settings are typed, layered, and every value can tell you which file and line set it. As of
Ono 0.6.3 the catalogue holds **70 keys** (`get config | count`): six for the shell and its
rendering, nineteen for the spatial interface (v0.4), fifteen resource limits (v0.4.1), twelve for
time and the recorder (v0.5), and eighteen for planned change and recovery (v0.6). A few are
recorded and not yet read; each table says which.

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
| `ONO_SYSTEM_CONFIG_DIR=<dir>` | the machine's configuration directory, where an administrator places plugin catalogs beside the trust store (default `/etc/ono`) |
| `ONO_PLUGIN_PATH` | where installed KUANG/11 packages live (default `~/.config/ono/plugins`) |
| `ONO_PLUGIN_SOURCES` | the local package source directories `install plugin` searches (default `$XDG_DATA_HOME/ono/packages` and `/usr/share/ono/packages`) |
| `ONO_PLUGIN_SYSTEM_SOURCES` | the system package roots a distribution package fills (default `/usr/lib/ono-sendai/plugin-sources`) |
| `ONO_KUANG_SYSTEM_TRUST` | the machine-wide publisher trust store (default `/etc/ono/kuang/trust.yaml`) |
| `XDG_STATE_HOME` | where history, pins and the KUANG/11 audit trail go |
| `XDG_DATA_HOME` | where the temporal ledger, the plan store and the recovery store go (default `~/.local/share`) |
| `XDG_CACHE_HOME` | where compiled KUANG/11 components and fetched packages go (default `~/.cache`) |
| `NO_COLOR` | plain output, whatever its value |

The session's own environment decides, too: after `set env XDG_CACHE_HOME = …`, `load plugin`
and `install plugin` use the component store it names (ADR-0917).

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
guess from the specification — prints
`Ono-Sendai-E0202 type.unknown_field there is no setting `prompt.identity`` at every startup and
changes nothing.

## Config mode: it sets, it does not run

The file is evaluated in a restricted mode. It may set values and define bindings; it may not
run an external command, reach the network, do provider I/O beyond reading the config tree, or
load a plugin.

```text
ono: Ono-Sendai-E0702 safety.policy_denied a configuration file may not run this command
  configuration is declarative: it sets values with `set`, removes them with `remove`, and defines functions and aliases. It runs nothing else — not an external command, and not one of the shell's own (ADR-0010).
```

This is why startup is quiet and fast: nothing is eager, no plugin loads, no network is
touched, and the shell reaches a prompt in single-digit milliseconds on ordinary hardware.

## A bad config never stops the shell from starting

```text
$ ono
ono: Ono-Sendai-E0001 expected the end of the statement, found `"fine"` (line 2, column 14)
  let ok = "a" "fine"
               ^^^^^^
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
[{"target":{"key":"render.table.max_rows"},"operation":"ono.config.set","status":"success","changed":true,"message":"render.table.max_rows set at the invocation layer","error":null,"duration":"3000ns"}]

local://~ > set config render.table.max_rows = "many"
ono: Ono-Sendai-E0201 type.mismatch `render.table.max_rows` is an int, and a string is not one
  `render.table.max_rows` is declared as int; the setting keeps its current value

local://~ > set config no.such.key = 1
ono: Ono-Sendai-E0202 type.unknown_field there is no setting `no.such.key`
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
| `safety.confirm.remote_destructive` | bool | true | recorded; confirmation is not interactive yet |

Those last two are accepted so that a config file written from the specification is not
refused; their `description` says so in as many words.

`history.result_cache`, spec §30's name for the result-history ceiling, is a **retired name** for
`limits.history_bytes_total` since v0.6.3 (ADR-0933). Setting it sets the real key, range-checked
like any assignment of it — where the old key used to be read by nothing, the figure you wrote now
takes effect — and the first use in a session says so once, on standard error.
`ONO_HISTORY_RESULT_CACHE` is read as `ONO_LIMITS_HISTORY_BYTES_TOTAL`, and the new variable wins
when both are set. `get config` lists only the new key, and `get config --problems` does not count
the notice as a problem:

```text
local://~ > set config history.result_cache = 64MiB; get config limits.history_bytes_total | select key value
ono: `history.result_cache` is a retired name for `limits.history_bytes_total`, which holds its value now; write `limits.history_bytes_total` instead (ADR-0933)
KEY                         VALUE
limits.history_bytes_total  64.00 MiB
```

Rewrite the line to `limits.history_bytes_total` and the notice goes away.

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

### Resource limits *(v0.4.1)*

Fifteen keys bound what one operation, one result history and one listening agent may hold. A
limit reached is a refusal with `resource.item_limit` or `resource.byte_limit`, never a silent
truncation of what flows through the pipe; a materialization budget of zero is refused with
`resource.materialization_limit` (E1103) before the stage reads anything. `inspect limits` shows
each effective value with the range it may take:

```text
local://~ > inspect limits | select key value min max | take 4
KEY                           VALUE       MIN  MAX
limits.materialize_items      100000      0    1000000000
limits.materialize_bytes      128.00 MiB  0 B  1.00 TiB
limits.command_capture_bytes  256.00 MiB  0 B  1.00 TiB
limits.history_results        16          0    4096
```

| Key | Type | Default | What it bounds |
|---|---|---|---|
| `limits.materialize_items` | int | 100000 | values one global operation (`sort`, `group`, `measure --median` …) may hold at once; zero permits none, and such a stage refuses with E1103. `count`, `reduce` and a plain `measure` hold nothing and are not bounded by it |
| `limits.materialize_bytes` | bytesize | 128 MiB | bytes the same operation may hold; the first ceiling reached wins |
| `limits.command_capture_bytes` | bytesize | 256 MiB | bytes all captures inside one command may retain together |
| `limits.history_results` | int | 16 | how many recent results `@-1` … `@-N` can reach |
| `limits.history_items_per_result` | int | 10000 | values of one result retained for reuse; the emitted output is never cut to fit |
| `limits.history_bytes_per_result` | bytesize | 16 MiB | bytes of one result retained |
| `limits.history_bytes_total` | bytesize | 64 MiB | the whole result history, evicted oldest first |
| `limits.completion_soft_ms` | int | 50 | when completion stops waiting for a provider and answers with what it has |
| `limits.completion_hard_ms` | int | 150 | when completion stops asking further providers |
| `limits.orientation_objects` | int | 128 | objects one orientation reads from a target before it counts the rest |
| `limits.orientation_ceiling` | int | 16384 | the ceiling for a target whose count cannot be kept true |
| `limits.remote_connections` | int | 32 | authenticated connections one listening agent accepts |
| `limits.remote_pending_handshakes` | int | 16 | connections mid-negotiation at once |
| `limits.remote_connections_per_client` | int | 4 | connections one client fingerprint may hold |
| `limits.remote_handshake_timeout_ms` | int | 10000 | how long TLS and negotiation may take |

The four `limits.remote_*` keys are read by a listening agent from the environment layer only,
and their descriptions in `get config` are out of date (#190).

### Time and the recorder *(v0.5)*

Twelve keys. The behaviour behind them is [Time and History](Time-and-History).

| Key | Type | Default | What it decides |
|---|---|---|---|
| `temporal.recording.enabled` | bool | false | whether the recorder persists history across sessions. Off by default, by contract: a shell that keeps history without being asked is surveillance |
| `temporal.retention.max_age` | duration | `1d` | the oldest data the ledger keeps |
| `temporal.retention.max_size` | bytesize | 512 MiB | the size ceiling; whichever ceiling removes data first wins |
| `temporal.checkpoint.interval` | duration | `5m` | how often the recorder writes a checkpoint — the trade between store size and how fast `at` answers |
| `temporal.flush.interval` | duration | `2s` | how long an event may sit unflushed; a crash loses at most this, and the loss is drawn as a gap |
| `temporal.session.max_events` | int | 100000 | the bound on the in-memory session ledger, which exists without the recorder and ends with the session |
| `temporal.timeline.default_window` | duration | `30m` | how far back a bare `timeline` reaches |
| `temporal.timeline.default_depth` | int | 3 | how many causal hops `why` follows before it says there is more |
| `temporal.why.max_candidates` | int | 1000 | candidate events one causal query considers before it stops and says so |
| `temporal.remote.clock_uncertainty_warn` | duration | `100ms` | the clock offset above which a remote event's order is shown as uncertain |
| `temporal.record.process_argv` | bool | false | whether full process command lines are persisted. Off, because argv carries secrets |
| `temporal.ui.show_source_tags` | bool | true | whether a rendered event carries its source tag (`[ono]`, `[systemd]`) |

`set config temporal.recording.enabled = true` at the prompt starts nothing persistent for later
sessions: it is a session setting like any other. To record across sessions, put the line in
`config.ono`. `start recorder` starts recording for the session you are in.

### Change and recovery *(v0.6)*

Eighteen keys. The behaviour behind them is [Changing Things](Changing-Things). One rule governs
all of them: **the strictest requirement in force applies**, whichever of configuration, profile
or plan states it. A plan may ask for more protection than the configuration and never for less.

| Key | Type | Default | What it decides |
|---|---|---|---|
| `change.default_protection` | string | `prefer` | the protection mode a plan runs under: `off`, `prefer`, `require` or `maximize` |
| `change.default_strategy` | string | `sequential` | the execution strategy: `sequential`, `batch <n>`, `canary <n>`, `parallel <n>` |
| `change.high_risk_requires_ack` | bool | true | whether a HIGH plan needs `--accept-risk` |
| `change.critical_risk_requires_ack` | bool | true | whether a CRITICAL plan needs `--accept-risk` |
| `change.allow_opaque_actions` | bool | false | whether `plan --opaque` may be used at all on this host |
| `change.bulk.warn_targets` | int | 10 | the target count above which a plan's scope is called out |
| `change.bulk.high_risk_targets` | int | 50 | the target count above which a plan is HIGH risk |
| `change.profile` | string | `none` | a preset that only tightens: `interactive`, `cautious`, `fleet`, `scripted` |
| `recovery.retention` | duration | `1d` | how long a recovery point is kept after its plan verified; a failed plan's points are exempt |
| `recovery.max_auto_snapshot_count` | int | 32 | how many automatic recovery points one plan may propose |
| `recovery.min_filesystem_free` | string | `10%` | the free-space floor protection stays above — a share or a quantity such as `2GiB` |
| `recovery.prefer_read_only_snapshots` | bool | true | whether snapshots are made read-only where the mechanism allows |
| `recovery.zfs.enabled` | bool | true | whether the ZFS recovery provider is registered |
| `recovery.zfs.prefer_selective_restore` | bool | true | whether reading files out of a snapshot is preferred over rolling the dataset back |
| `recovery.zfs.allow_destructive_rollback` | bool | false | whether a rollback that destroys newer snapshots, bookmarks or clones may be planned at all |
| `recovery.btrfs.enabled` | bool | true | whether the Btrfs recovery provider is registered |
| `recovery.btrfs.prefer_read_only_snapshots` | bool | true | whether Btrfs recovery snapshots are read-only |
| `recovery.btrfs.root_recovery` | string | `next-boot` | how a root recovery is carried out: `online-selective`, `offline-replacement`, `next-boot` |

A profile is expanded by `get config --profile`, one row per setting it touches, with what the
configuration wrote, what the profile asks for and what is in force. With
`set config change.profile = cautious` in the config file:

```text
local://~ > get config --profile
KEY                          CONFIGURED  PROFILE     EFFECTIVE  SOURCE
change.default_protection    prefer      require     require    profile cautious
recovery.retention           86400s      259200s     259200s    profile cautious
recovery.min_filesystem_...  10%         15%         15%        profile cautious
change.allow_opaque_actions  false       false       false      configuration
change.high_risk_require...  true        true        true       configuration
change.critical_risk_req...  true        true        true       configuration
risk gate                    null        moderate+   moderate+  profile cautious
prompts                      null        yes         yes        profile cautious
change.default_strategy      sequential  sequential  null       profile cautious
```

A change setting Ono cannot read keeps its default and is reported at start-up and by
`get config --problems`, while every other key keeps the value you gave it (ADR-0826).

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
| history that survives the session | `set config temporal.recording.enabled = true` in the config file |
| a week of history | `set config temporal.retention.max_age = 7d` |
| plans that refuse to run unprotected | `set config change.default_protection = require`, or `change.profile = cautious` |
| recovery points kept longer | `set config recovery.retention = 72h` |
| a sort over more than 100 000 values | `set config limits.materialize_items = 1000000` |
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
