# Configuration

Ono's config file is an Ono script. Not TOML, not YAML — the same language you type at the
prompt, which means `explain` works inside it and there is exactly one syntax to learn.

It is also, in v0.2.0, a smaller lever than it looks. Read to the end before you plan your
setup.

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

set config prompt.identity = false
set env EDITOR = hx

let marker = "hello from the config"

fn helper() { echo hi }
```

`let` bindings and `set env` really do reach the session:

```text
local://~ > echo $marker
hello from the config
```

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

## The honest part: settings do nothing yet

`set config <key> = <value>` binds the value into the session, and **nothing in v0.2.0 reads
it**. There is no consumer for `prompt.identity`, `render.table.max_rows` or any other key. An
unknown key is accepted silently. `get config`, which is supposed to show every resolved
setting with the file and line that set it, is declared and unimplemented:

```text
local://~ > get config
ono: Ono-Sendai-E0101 `ono.config.get` is declared but this build implements nothing for it
```

So the useful contents of a config file today are:

- `let` bindings you want in every session
- `set env` for environment variables
- comments explaining what you will add when settings land

Everything else — themes, prompt shape, table limits, confirmation thresholds — is designed,
contracted, and waiting.

## What you can control right now

| Want | How |
|---|---|
| no colour | `NO_COLOR=1` in your environment |
| a different config file | `ONO_CONFIG=/path/to/file.ono` |
| no config at all | `ono --no-config` |
| where plugins are found | `ONO_PLUGIN_PATH=/path/to/plugins` |
| where history goes | `XDG_STATE_HOME=/path` |
| an environment variable everywhere | `set env NAME = value` in the config file |

## The startup sequence, for the curious

```text
1. read argv                 no I/O
2. resolve directories       environment only
3. load config layers        bounded file reads, no network, no plugins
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
