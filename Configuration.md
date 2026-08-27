# Configuration

Ono's config file is an Ono script. Not TOML, not YAML — the same language you type at the
prompt, which means `explain` works inside it and there is exactly one syntax to learn.

Settings are real now: they are typed, layered, and every value can tell you which file and
line set it. The catalogue is small — five keys — and only two of them are read by a component
yet. Read to the end so you know which two.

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
| `XDG_STATE_HOME` | where history goes (`…/ono/history.jsonl`) |
| `NO_COLOR` | plain output, whatever its value |

## What you can write in it

```ono
# ~/.config/ono/config.ono

set config render.table.max_rows = 50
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
local://~ > get config
KEY                                VALUE      LAYER    SOURCE
prompt.path                        smart      default  null
render.table.max_rows              50         user     /home/you/.config/ono/config.ono
history.result_cache               64.00 MiB  default  null
safety.confirm.remote_destructive  true       default  null
safety.confirm.bulk_threshold      100        default  null
```

`get config render.` narrows to a prefix, `get config --overridden` shows every layer's value
for each key (effective last), and `get config --problems` returns the diagnostics from loading
the layers as values. Through `to json` each row also carries `type`, `default_value` and a
`description` that says whether anything reads the setting yet.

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

### Which settings are actually read

| Key | Type | Default | Read by |
|---|---|---|---|
| `render.table.max_rows` | int | 1000 | every rendered table; `0` shows every row, otherwise a visible `... N more` line |
| `safety.confirm.bulk_threshold` | int | 100 | mutations: more targets than this and the command refuses with E0701 until you write `--confirm` |
| `prompt.path` | string | `smart` | recorded; no prompt style reads it yet |
| `history.result_cache` | bytesize | 64 MiB | recorded; retention is counted in results today |
| `safety.confirm.remote_destructive` | bool | true | recorded; confirmation is not interactive yet |

The last three are accepted so that a config file written from the specification is not
refused; their `description` in `get config | to json` says so in as many words. Themes and
prompt shape have no key yet.

## What you can control right now

| Want | How |
|---|---|
| shorter tables | `set config render.table.max_rows = 50` in the config file, or `ONO_RENDER_TABLE_MAX_ROWS=50` |
| a lower (or higher) bulk-confirmation threshold | `set config safety.confirm.bulk_threshold = 10` |
| no colour | `NO_COLOR=1` in your environment |
| a different config file | `ONO_CONFIG=/path/to/file.ono` |
| no config at all | `ono --no-config` |
| where plugins are found | `ONO_PLUGIN_PATH=/path/to/plugins` |
| where history goes | `XDG_STATE_HOME=/path` |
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
7. prompt
```

Providers are constructed on first use. The command registry is a static table built at compile
time. Completion metadata comes from the registry already in memory. That is the whole reason
`ono -c true` returns before you notice.

---

Next: [Scripting](Scripting).
