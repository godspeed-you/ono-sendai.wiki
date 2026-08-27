# Plugins (KUANG/11)

KUANG/11 is Ono's extension runtime, named after the icebreaker Case rides through Straylight's
ICE. The idea: **Ono is the deck, KUANG/11 is the software you load into it.**

A package contributes real commands producing real objects into the same typed pipeline as
native commands — a Postgres plugin gives you `stream<T>` you can `where` and `sort`, not a wall
of text with a nicer banner.

In v0.2.0, two of its commands work.

| Command | Status |
|---|---|
| `get plugin` | works |
| `load plugin` | works |
| `find plugin`, `inspect plugin`, `install plugin`, `remove plugin`, `unload plugin`, `set plugin`, `verify plugin` | declared |
| `get capability`, `grant capability`, `revoke capability` | declared |
| `get assistant`, `ask assistant`, `get model`, `get finding`, `get audit` | declared |

## Installed means a directory

There is no package manager yet. A package is installed when a directory under
`$ONO_PLUGIN_PATH` (default `~/.config/ono/plugins`) holds a `manifest.yaml` and its runtime:

```text
~/.config/ono/plugins/
└── dev.example.echo/
    ├── manifest.yaml
    └── runtime/echo
```

```yaml
format: kuang-package/1
package:
  id: dev.example.echo
  name: echo
  version: 0.1.0
  description: Emits what it is asked to emit.
  publisher: dev.example
  license: MIT
compatibility:
  kuang_api: ">=11.1 <12"
  ono_language: ">=0.2"
  platforms: [linux-amd64, linux-arm64]
runtime:
  kind: native-process
  entry: runtime/echo
  memory_max: 64MiB
  cpu_budget: interactive
  startup: lazy
roles: [provider]
capabilities:
  optional:
    - clock.read
network:
  outbound: none
```

```text
local://~ > get plugin
dev.example.echo  0.1.0  installed
```

A directory whose manifest does not validate is reported as a failure entry, never silently
skipped — an installed package that cannot load is a fact about your machine. Package ids are
reverse-DNS and must begin with the publisher; nothing outside the project may claim `ono.*`,
and the check happens before a single byte of the package runs.

## Loading negotiates first

```text
local://~ > load plugin dev.example.echo
```

`load` validates the manifest, negotiates capabilities, and only then starts the runtime. A
denied *required* capability refuses **before the binary ever starts**. The default broker
policy is deny, so the example package above loads `degraded` with its optional `clock.read`
denied — and `load` prints the state and the contributed command ids, so what the package can
and cannot do is visible at the moment it becomes reachable.

If the runtime is missing you get told exactly that:

```text
local://~ > load plugin dev.example.echo
ono: Ono-Sendai-E0402 load.runtime_unavailable: cannot start
  `/…/dev.example.echo/runtime/echo`: No such file or directory
```

## Contributed commands are namespaced

```text
local://~ > load plugin dev.example.echo
local://~ > echo:emit --count 3 | to json
[1,2,3]
```

A head whose namespace is not `ono:`, `exec:` or `fn:` resolves against the loaded packages, by
full id or last segment. The values it streams seed the rest of the pipeline exactly as a native
producer's would.

An unloaded package's namespace is a structured refusal, not a mystery:

```text
local://~ > echo:emit --count 3
ono: Ono-Sendai-E0101 unknown namespace `echo`
  the namespaces are `ono:`, `exec:`, `fn:` and a loaded package's name
```

## The lifecycle, and why it has four words

```text
ABSENT --install--> INSTALLED --enable--> ENABLED --load--> LOADED --invoke--> ACTIVE
```

Plus `degraded` (loaded, some optional capability denied) and `quarantined` (installed but
barred by trust or policy). Presence and execution are deliberately different states: startup
loads **no** package eagerly, queries no network-backed configuration, and that is checked by
the project's acceptance suite rather than merely intended.

## Capabilities are the security boundary

Two vocabularies that are easy to confuse:

- a **provider capability** is what a provider must be able to do for a command to work
  (`process.list`, `service.manage`) — visible in `help <command>` and `explain`;
- a **KUANG/11 capability** is what an extension may ask Ono to do (`object.read`,
  `filesystem.write`, `network.connect`, `model.infer`, `secret.use`) — granted, scoped,
  audited and revocable.

`help capabilities` lists both. `secret.use` is the one to admire: it grants *use* of a secret
without disclosure, because the value stays redacted.

`grant capability`, `revoke capability` and `get audit` are declared and unimplemented, so in
v0.2.0 you get the broker's default-deny and nothing to tune it with.

## Assistants and models

The contracts for AI assistants live here too — `get assistant`, `ask assistant`, `get model`,
`get finding`, autonomy levels, action plans, a model broker with data classification, and a
rule that untrusted data can never become an instruction. None of it is implemented in v0.2.0.

The design rule worth repeating even while it is unbuilt: **no fake intelligence**. The shell
never guesses destructive intent from vague text, and an assistant is something you address by
name, on purpose.

## Trying it today

The example package's runtime binary is built by the workspace as `kuang-example-plugin`, so
exercising a real load means building from source. Discovery works with the manifest alone —
drop the YAML above into a directory under `ONO_PLUGIN_PATH` and `get plugin` will list it.

```bash
ONO_PLUGIN_PATH=/tmp/plugins ono -c 'get plugin'
```

## What is missing

Install and verification pipelines, signing, `get plugin` as proper `ono.plugin/1` records you
can filter, `inspect plugin`, the audit trail, the wasm-component tier, on-disk state and
migrations, hot reload. The project's own board carries all of it. See
[What Is Not Built Yet](What-Is-Not-Built-Yet).

---

Next: [Configuration](Configuration).
