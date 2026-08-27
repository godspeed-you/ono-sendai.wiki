# Plugins (KUANG/11)

KUANG/11 is Ono's extension runtime, named after the icebreaker Case rides through Straylight's
ICE. The idea: **Ono is the deck, KUANG/11 is the software you load into it.**

A package contributes real commands producing real objects into the same typed pipeline as
native commands — a Postgres plugin gives you `stream<T>` you can `where` and `sort`, not a wall
of text with a nicer banner.

On the `implementation` branch documented here the whole management surface runs.

| Command | Status |
|---|---|
| `get plugin`, `load plugin`, `unload plugin` | works |
| `find plugin`, `inspect plugin`, `verify plugin`, `install plugin`, `remove plugin`, `set plugin` | works |
| `get capability`, `grant capability`, `revoke capability`, `get audit` | works |
| `get assistant`, `get model`, `get finding` | works — typed, empty tables until an assistant package exists |
| `ask assistant` | works as far as it can: no assistant is loaded, so it refuses by name |

The whole lifecycle below was run against the example package the workspace builds
(`kuang-example-plugin`), so every output on this page is real.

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
ID                VERSION  STATE      TRUST  JOBS  MEMORY
dev.example.echo  0.1.0    installed  local     0    null
```

Those are `ono.plugin/1` records — `get plugin | where state == "loaded" | count` is an
ordinary pipeline, and `to json` shows the rest: `enabled`, `integrity` (a sha256 of the
package), `isolation`, `source`, `installed_at`, `loaded_at`, `restart_count`, `last_error`.
`memory` is `null` today: the supervisor does not yet report an instance's memory or cpu.

A directory whose manifest does not validate is reported, never silently skipped — an installed
package that cannot load is a fact about your machine:

```text
local://~ > get plugin
ono: Ono-Sendai-E0403 /home/me/.config/ono/plugins/dev.example.broken holds a package that does not validate: package.invalid: not a valid kuang-package/1 manifest: missing field `package`
  `verify plugin <reference>` reports which rule failed (spec §31.7)
ID                VERSION  STATE      TRUST  JOBS  MEMORY
dev.example.echo  0.1.0    installed  local     0    null
```

Package ids are reverse-DNS and must begin with the publisher; nothing outside the project may
claim `ono.*`, and the check happens before a single byte of the package runs.

## Verify, inspect, find — without running anything

```text
local://~ > verify plugin dev.example.echo
PACKAGE           INTEGRITY  SIGNATURE  TRUST    COMPATIBILITY  RUNTIME
dev.example.echo  unknown    absent     unknown  compatible     trusted-native
```

`to json` adds `manifest: valid`, `blocking_failures: []` and the warnings spelled out
(`signature: absent`, `integrity: unknown, no hash was recorded`). An unsigned local package
is exactly that — unsigned, trust unknown — and `verify` says so rather than inventing a
green tick. An incompatible one fails with its K11 code:

```text
local://~ > verify plugin dev.example.old
PACKAGE          INTEGRITY  SIGNATURE  TRUST    COMPATIBILITY  RUNTIME
dev.example.old  unknown    absent     unknown  incompatible   trusted-native
ono: Ono-Sendai-K11002 the package requires kuang-host `>=99`, this host is `11.1`
```

`inspect plugin <id> | to json` is the whole picture: the manifest, the contributions
(`commands`, `schemas`, `targets`), `capability_requests` with their state, the verification
result, quotas and counters. `find plugin echo` searches the configured sources — today the
plugin path itself — and reports `installed: true/false` per hit.

## Installing needs a confirmed plan

```text
local://~ > install plugin path:/srv/packages/dev.example.other
ono: Ono-Sendai-E0701 installing `dev.example.other` 0.3.0 from path:/srv/packages/dev.example.other needs the install plan confirmed
  nothing was written. Write `--confirm` to accept the plan non-interactively (spec §17.4, §31.9)
local://~ > install plugin path:/srv/packages/dev.example.other --confirm
TARGET                            OPERATION           STATUS   CHANGED  DURATION
ono.plugin/1[dev.example.othe...  ono.plugin.install  success  true        686ms
```

`path:<directory>` is the only source kind today. `remove plugin <id>` is the same shape in
reverse, one `ActionResult` row.

## Loading negotiates first

```text
local://~ > load plugin dev.example.echo
loaded dev.example.echo (degraded): dev.example.echo.command.emit dev.example.echo.command.count-forever … dev.example.echo.command.clock …
```

`load` validates the manifest, negotiates capabilities, and only then starts the runtime. A
denied *required* capability refuses **before the binary ever starts**. The default broker
policy is deny, so the example package loads `degraded` with its optional `clock.read`
denied — and `load` prints the state and the contributed command ids, so what the package can
and cannot do is visible at the moment it becomes reachable. `--grant clock.read` on the
`load` line grants it for the session and the state becomes `loaded`.

If the runtime is missing you get told exactly that, with the K11 code:

```text
local://~ > load plugin dev.example.echo
ono: Ono-Sendai-K11104 cannot start `/home/me/.config/ono/plugins/dev.example.echo/runtime/echo`: No such file or directory (os error 2)
```

`unload plugin <id>` withdraws the runtime and its contributions (one `ActionResult` row;
`get plugin | where state == "loaded"` is empty afterwards). `set plugin <id> --enabled false`
persists across sessions:

```text
local://~ > set plugin dev.example.echo --enabled false | select status | to json
[{"status":"success"}]
local://~ > load plugin dev.example.echo
ono: Ono-Sendai-E0702 `dev.example.echo` is disabled and is not loaded
  `set plugin dev.example.echo --enabled true` makes it eligible again (spec §31.3)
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
  the namespaces are `ono:`, `exec:`, `fn:` and a loaded package's name (ADR-0011, spec §31.22)
```

One gap to know about: a contributed command is callable, but it is not yet in the registry
the discovery tools read. `help echo:emit` answers E0101 and `get command` does not list
`dev.example.echo.command.emit` even while the package is loaded. `inspect plugin <id>` is where
the contributions are listed today.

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

`help capabilities` lists the provider kind; `get capability` is the broker's table — the
KUANG/11 kind — with the default-deny policy visible as rows:

```text
local://~ > get capability | take 3
PLUGIN  CAPABILITY    SCOPE  DURATION  DECISION  EXPIRES_AT
null    object.read   null   always    deny      null
null    schema.read   null   always    deny      null
null    process.read  null   always    deny      null
```

`secret.use` is the one to admire: it grants *use* of a secret without disclosure, because the
value stays redacted.

Grants are made and withdrawn at runtime, and every capability-sensitive action lands in the
audit trail:

```text
local://~ > load plugin dev.example.echo --grant clock.read
local://~ > get capability --plugin dev.example.echo
PLUGIN            CAPABILITY  SCOPE  DURATION  DECISION  EXPIRES_AT
dev.example.echo  clock.read  null   session   allow     null
local://~ > echo:clock | to json
["2026-08-27T16:46:32.787493341Z"]
local://~ > get audit --plugin dev.example.echo | select capability action result
CAPABILITY   ACTION            RESULT
clock.read   capability.grant  success
plugin.load  lifecycle.load    success
clock.read   clock.now         success
```

Revoking is immediate, and the next call is the broker saying no, with its own code family:

```text
local://~ > revoke capability clock.read --plugin dev.example.echo | select status | to json
[{"status":"success"}]
local://~ > echo:clock
ono: Ono-Sendai-K11301 `clock.read` is not granted: no grant covers it; deny by default (spec §31.19)
  `get capability --plugin <id>` shows what the package holds
```

Every grant today has `duration: session`. The `always` grants and leases the specification
keeps on disk, and `--scope`/`--duration` on `grant capability`, are not built yet.

## Assistants and models

The contracts for AI assistants live here too — `get assistant`, `ask assistant`, `get model`,
`get finding`, autonomy levels, action plans, a model broker with data classification, and a
rule that untrusted data can never become an instruction. The tables exist and are typed; no
assistant or model package ships with the shell, so they are empty:

```text
local://~ > get assistant | to json; get model | to json; get finding | to json
[]
[]
[]
local://~ > ask assistant nobody "hello"
ono: Ono-Sendai-E0102 no loaded assistant answers to `nobody`
  `get assistant` lists the loaded assistants (spec §31.42)
```

The design rule worth repeating: **no fake intelligence**. The shell never guesses destructive
intent from vague text, and an assistant is something you address by name, on purpose.

## Trying it today

The example package's runtime binary is built by the workspace as `kuang-example-plugin`, so
exercising a real load means building from source. Discovery, `verify` and `inspect` work with
the manifest alone — drop the YAML above into a directory under `ONO_PLUGIN_PATH` and
`get plugin` will list it.

```bash
ONO_PLUGIN_PATH=/tmp/plugins ono -c 'get plugin'
ONO_PLUGIN_PATH=/tmp/plugins ono -c 'verify plugin dev.example.echo | to json'
```

Enablement and grants are kept under `$XDG_STATE_HOME/ono`, so a scratch `XDG_STATE_HOME` gives
you a clean slate.

## What is still shallow

Contributed commands are not registered with `help`/`get command`; `always` grants and leases
on disk, `--scope`/`--duration`; `capability_grants` inside `inspect plugin` is always empty;
instance `memory`/`cpu` figures are `null`; signing and a real trust store (every local package
verifies as `signature: absent, trust: unknown`); the wasm-component tier; on-disk plugin state
migrations. The project's own board carries all of it. See
[What Is Not Built Yet](What-Is-Not-Built-Yet).

---

Next: [Configuration](Configuration).
