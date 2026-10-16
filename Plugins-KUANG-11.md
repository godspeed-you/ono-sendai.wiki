# Plugins (KUANG/11)

KUANG/11 is Ono's extension runtime, named after the icebreaker Case rides through Straylight's
ICE. The idea: **Ono is the deck, KUANG/11 is the software you load into it.**

A package contributes real commands producing real objects into the same typed pipeline as
native commands — a Postgres plugin gives you `stream<T>` you can `where` and `sort`, not a wall
of text with a nicer banner.

As of Ono 0.6.3 the whole management surface runs.

| Command | Status |
|---|---|
| `get plugin`, `load plugin`, `unload plugin` | works |
| `find plugin`, `inspect plugin`, `verify plugin`, `install plugin`, `remove plugin`, `set plugin` | works |
| `get permission`, `set permission` | works — since v0.4.3, the layer a person decides in |
| `get capability`, `grant capability`, `revoke capability`, `get audit` | works — the raw mechanism underneath |
| `get model` | works — reads the model providers you configure in `kuang/models.yaml` |
| `get assistant`, `get finding`, `ask assistant` | typed, and empty: no assistant package exists yet, so `ask assistant` refuses by name |

The outputs on this page come from the example package the workspace builds
(`kuang-example-plugin`, a WebAssembly component installed as `dev.example.echo`), run against the
0.6.2 binary. The first real-world package is the Kubernetes provider, which lives in its own
repository and documents itself in its own wiki:
[ono-sendai-kubernetes wiki](https://github.com/godspeed-you/ono-sendai-kubernetes/wiki).

## Installing is one sentence

Since v0.4.3 the whole ceremony is a reference — a short name a catalog knows, or a directory:

```text
local://~ > install plugin path:/home/william/.cache/wiki-work/a1/src/dev.example.echo

Echo 0.1.0
Publisher: dev.example
Signature: absent
Publisher trust: unknown (unsigned local package)
Runtime: isolated component
Source: local path

Recommended access:
  - Read the clock

Install with recommended access? [Y/n/details] y
Installed echo 0.1.0
Ready to use.
TARGET                                 OPERATION           STATUS   CHANGED  DURATION
ono.plugin/1[dev.example.echo, 0.1.0]  ono.plugin.install  success  true        4.39s
local://~ > get echo-item --count 3 | to json
[1,2,3]
```

A package with more to ask shows more: the recommended access in plain words, what is *asked
only when needed* (a login helper, say, asked about at first use for that one program), and what
is *not granted* at all — changing an external system is a permission you enable deliberately.
`details` shows every capability, scope, enforcement and duration under the plain words.

A short name resolves through the catalogs the host knows — the built-in bootstrap catalog and
any operator catalog under `~/.config/ono/kuang/catalogs/` or `/etc/ono/kuang/catalogs/` — to a
canonical id and a release this host can run; `path:<directory>` and `git:<url>` references keep
working, and a name two catalogs answer differently is refused as ambiguous, never picked. Resolve,
verify, plan, consent, stage, compile, place, enable, register, report: one transaction, and a
failure anywhere leaves no package, no enabled state and no grant behind. Nothing is spawned; a
`lazy` package loads at the first command that reaches it, in the same session — `get echo-item`
above did exactly that. A script writes `--confirm` and gets exactly the recommended access, or
`--access <profile> --confirm` to name a wider one.

**How the package reached the machine is a separate question.** A payload arrives as a catalog
artifact fetched over HTTPS (a `.kuang` archive pinned to the catalog's digest, unpacked and
verified before anything else), a local directory, or a system package your distribution's
package manager placed under `/usr/lib/ono-sendai/plugin-sources/` — and none of that decides
anything: the same verification, the same prompt, the same transaction. A system copy is
preferred over a fetch, an installed package keeps the lineage it came through until you say
`--source system|catalog|local`, the same version with different contents from two places is
refused (`plugin.source_conflict`), and `inspect plugin <name>` shows the origin and whether it is
still there. `apt upgrade` of a system copy changes a candidate and never the package you are
running, until you install it again.

The design is ADR-0600 through ADR-0607 in the core repository, and the specifications are
`docs/specs/kuang11/kuang11-plugin-installation-permissions-spec.md` and its acquisition addendum
beside it. The rest of this page is what sits underneath.

## Installed means a directory

A package is installed when a directory under `$ONO_PLUGIN_PATH` (default
`~/.config/ono/plugins`) holds a `manifest.yaml` and its runtime — which is what `install plugin`
places there, and what you can also lay out by hand:

```text
~/.config/ono/plugins/
└── dev.example.echo/
    ├── manifest.yaml
    └── runtime/echo.wasm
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
  kind: wasm-component
  entry: runtime/echo.wasm
  memory_max: 64MiB
  cpu_budget: interactive
  startup: lazy
roles: [provider]
capabilities:
  optional:
    - clock.read
network:
  outbound: none
contributions:
  commands: [contributions/commands.yaml]
```

`runtime.kind` is `wasm-component` for a WebAssembly component and `native-process` for an
executable. `contributions` points at the files that declare what the package adds — here one
command, `get echo-item`, with its options, output type and examples.

```text
local://~ > get plugin
ID                VERSION  STATE      TRUST  JOBS  MEMORY
dev.example.echo  0.1.0    installed  local     0    null
```

Those are `ono.plugin/1` records — `get plugin | where state == "loaded" | count` is an
ordinary pipeline, and `to json` shows the rest:

```text
local://~ > get plugin | to json
[{"id":"dev.example.echo","name":"echo","version":"0.1.0","publisher":"dev.example","state":"installed","trust":"local","isolation":"isolated-component","execution_tier":"wasm","roles":["provider"],"enabled":true,"readiness":"ready","active_version":true,"source":"path:/home/william/.cache/wiki-work/a1/src/dev.example.echo","integrity":"sha256:95031374139178b7ebd4a1519498e134e835e83172fb2f6b918b234804bccdee","kuang_api":">=11.1 <12","jobs":0,"memory":null,"state_usage":null,"degraded_reason":null,"quarantine_reason":null,"installed_at":"2026-10-05T07:00:48.708418702Z","loaded_at":null,"restart_count":0,"last_error":null}]
```

`isolation` is what kind of thing the artifact is — `trusted-native`, `isolated-component`,
`remote-service` — and `execution_tier` is the named tier a loaded instance runs in:
`native-confined` for an executable, `wasm` for a component. `MEMORY` stays `null` in this table,
loaded or not; `inspect plugin` carries the instance's `memory_current` and its `memory_limit`,
and has no CPU figure yet (#222).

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

`verify plugin` answers **four separate questions** — integrity, signature, publisher trust and
compatibility — and can refuse on either of the first two:

```text
local://~ > verify plugin echo
PACKAGE           INTEGRITY  SIGNATURE  TRUST    COMPATIBILITY  RUNTIME
dev.example.echo  valid      absent     unknown  compatible     isolated-comp...
```

An unsigned local development package installs and loads, **visibly untrusted** —
`{"signature":"absent","trust":"unknown"}`, and `get plugin` reports `trust: local`. That is a
supported state, not a broken one; the shell says so rather than inventing a green tick.

### Signatures are real since v0.4

A package carries an Ed25519 signature over **every file it is made of**. The author's side is
`kuang-sign`, the tool the SDK ships:

```bash
key=$(kuang-sign keygen --out signing.key | tail -1)
kuang-sign sign ./dev.example.signed --key signing.key   # writes signature.yaml
kuang-sign verify ./dev.example.signed
```

The install plan names the signature and its publisher *before anything is written*. Once
installed, the four answers separate cleanly:

```text
local://~ > verify plugin dev.example.signed | select integrity signature trust transparency | to json
[{"integrity":"valid","signature":"valid","trust":"unknown","transparency":"unknown"}]
```

`trust: unknown` because a valid signature is not the same fact as a trusted publisher. Enrol
the key and it changes — `~/.config/ono/kuang/trust.yaml` for you, `/etc/ono/kuang/trust.yaml`
for the machine:

```text
[{"signature":"valid","trust":"user-trusted","publisher":"dev.example"}]   # you enrolled it
[{"trust":"system-trusted"}]                                              # the machine did
```

Three refusals, each with its own code:

| What happened | Answer |
|---|---|
| the publisher's key is marked `revoked` | the signature still verifies; `load` refuses with **K11005** |
| a file changed after installing | `{"integrity":"invalid","signature":"invalid"}`; `load` refuses with **K11004** |
| a package signed and then edited | never installed at all — nothing is written |

### Signed by nobody's key *(v0.4.4)*

A package may also carry `signature.sigstore.json` beside its manifest: a keyless Sigstore bundle
over exactly the bytes the Ed25519 signature covers, made by a CI workflow that holds no secret —
the way Ono signs its own releases. A package may carry either form or both, and where both are
present both must verify. Verification is **offline**, against the certificate authorities and
transparency-log keys the build carries.

Trusting such a package means enrolling an *identity*: the CI workflow that signs it. `trust.yaml` gains a list
beside `keys:`:

```yaml
format: kuang-trust/1
identities:
  - publisher: io.github.godspeed-you
    issuer: https://token.actions.githubusercontent.com
    identity: https://github.com/godspeed-you/ono-sendai-kubernetes/.github/workflows/release.yml@refs/tags/*
    trust: trusted
```

The subject may end in one `*`, so a repository's releases are enrolled once. `revoked` works
there as it does for a key, and a revocation wins. A bundle that verifies under an identity
nobody enrolled is `signature: valid`, `trust: unknown` — exactly as an unenrolled key is. A
publisher signs with `kuang-sign describe`, which writes the bytes a signature covers, and
`cosign sign-blob --bundle signature.sigstore.json` over them in a workflow with
`id-token: write`. A package signed *only* keylessly needs Ono 0.4.4 or newer.

`inspect plugin <id> | to json` is the whole picture: the manifest, the contributions
(`commands`, `schemas`, `targets`, `relations`), `capability_requests` with their state, the
verification result, the runtime's real figures, quotas and counters.

`find plugin` searches the installed set, every catalog and every system source root, and reports
where each hit came from; `--source system|catalog|local` narrows to one kind, and
`--source path:<dir>` searches one directory:

```text
local://~ > find plugin kubernetes
NAME        ID           VERSION  TRUST    SOURCE_KIND   SOURCE        INSTALLED
kubernetes  io.githu...  0.2.0    unknown  catalog-n...  git:https...  false
local://~ > find plugin echo --source path:/home/william/.cache/wiki-work/a1/src
NAME  ID                VERSION  TRUST  SOURCE_KIND  SOURCE            INSTALLED
echo  dev.example.echo  0.1.0    local  local-path   path:/home/wi...  false
```

The first hit comes from the bootstrap catalog compiled into the shell.

## Installing from a path, in a script

```text
local://~ > install plugin path:/home/william/.cache/wiki-work/a1/src/dev.example.echo
ono: Ono-Sendai-E0701 safety.confirmation_required installing `dev.example.echo` 0.1.0 from path:/home/william/.cache/wiki-work/a1/src/dev.example.echo needs the install plan confirmed
  nothing was written. Write `--confirm` to accept the plan non-interactively (spec §17.4, §31.9); `--access <profile>` selects the access it confirms
local://~ > install plugin path:/home/william/.cache/wiki-work/a1/src/dev.example.echo --confirm
TARGET                            OPERATION           STATUS   CHANGED  DURATION
ono.plugin/1[dev.example.echo...  ono.plugin.install  success  true        498ms
```

The refusal carries the plan as data, so a script can read what it would have accepted.
`--confirm` accepts the recommended profile and the safe defaults; a profile that adds explicit
mutation needs `--access <profile> --confirm`; a destructive permission is never enabled without
a person, and no flag changes that. `remove plugin <ref>` is the same shape in reverse, one
`ActionResult` row, and takes the package's permission decisions with it.

## Components are compiled once, at install *(v0.6.2; again after v0.6.3)*

A `wasm-component` package ships `runtime/component.wasm` — WebAssembly, portable. What the shell
runs is the engine's native form of it, and since v0.6.2 `ono` carries the WebAssembly runtime and
no compiler. `install plugin` runs the SDK's `kuang-compile` once, which writes the compiled
artifact into a store only its owner can write:

| Store | Who writes it |
|---|---|
| `~/.cache/ono/kuang/compiled/` (or `$XDG_CACHE_HOME/ono/kuang/compiled/`) | you, through `install plugin` or `kuang-compile` |
| `/usr/lib/ono-sendai/kuang-compiled/` | an administrator, with `kuang-compile --store` |

The `.deb` and `.rpm` install the tool as `/usr/bin/kuang-compile`, beside `/usr/bin/ono`; a shell
built from source needs it built too (see [Install](Install)). A component you place by hand, or
any component after a shell upgrade that changes the engine, is refused before it runs — and the
refusal names the exact command:

```text
local://~ > load plugin dev.example.echo
ono: Ono-Sendai-K11105 load.component_not_compiled the component of `dev.example.echo` (/home/william/.cache/wiki-work/a1/cfg/ono/plugins/dev.example.echo/runtime/echo.wasm) has not been compiled for this shell (no artifact in `/home/william/.cache/wiki-work/a1/cache/ono/kuang/compiled` or `/usr/lib/ono-sendai/kuang-compiled`); run `kuang-compile /home/william/.cache/wiki-work/a1/cfg/ono/plugins/dev.example.echo/runtime/echo.wasm`
  `kuang-compile` compiles a component once, for this engine release and this architecture (ADR-0914, ADR-0916); `install plugin` runs it, and an engine upgrade or a changed component needs it again
```

```bash
$ kuang-compile /home/william/.cache/wiki-work/a1/cfg/ono/plugins/dev.example.echo/runtime/echo.wasm
/home/william/.cache/wiki-work/a1/cache/ono/kuang/compiled/4b9b43e92ff743218fdb91506bd9bbd499afab38bab2512946cda0b57562d01a.cwasm
```

Running it twice is harmless. The rules that keep this honest, because what the shell maps is
native code:

- an artifact is keyed on the **exact wasmtime release** and the architecture — every engine
  upgrade, patch releases included, asks for the command once (`reason: incompatible`); an Ono
  upgrade that keeps the engine keeps the artifacts. v0.6.3 moved from wasmtime 47.0.4 to
  48.0.5, so the upgrade to it asks once per component;
- an artifact, its store, or any directory above them that another user could write is refused
  as `untrusted` and never loaded; a symbolic link from the store down is refused too;
- an artifact you may not read is `unreadable`, and `kuang-compile` does not fix that — the
  message says what does;
- the store follows the session's environment: after `set env XDG_CACHE_HOME = …`, `load`,
  `inspect` and `install` use the store it names.

`docs/MIGRATION.md` §10 in the repository has the full list.

## Loading negotiates first

```text
local://~ > load plugin dev.example.echo
loaded dev.example.echo (loaded): dev.example.echo.command.emit dev.example.echo.command.count-forever dev.example.echo.command.read-file dev.example.echo.command.clock …
```

`load` validates the manifest, negotiates capabilities, and only then starts the runtime. A
denied *required* capability refuses **before the package ever starts**. An installed package
loads with what its permissions decided: the example package's `clock.read` is extension-local
and automatic, so it is included and the state is `loaded`; a package whose install-phase
permission was denied loads `degraded`, and `load` prints the state and the contributed command
ids, so what the package can and cannot do is visible at the moment it becomes reachable.
`--grant <capability>` on the `load` line is the raw session grant underneath and still works.

A missing runtime is `K11104 load.runtime_unavailable` for an executable package and `K11105` for
a component, as above. `unload plugin <id>` withdraws the runtime and its contributions (one
`ActionResult` row). `set plugin <id> --enabled false` persists across sessions:

```text
local://~ > set plugin dev.example.echo --enabled false | select status | to json
[{"status":"success"}]
local://~ > load plugin dev.example.echo
ono: Ono-Sendai-E0702 safety.policy_denied `dev.example.echo` is disabled and is not loaded
  `set plugin dev.example.echo --enabled true` makes it eligible again (spec §31.3)
```

## Contributed commands are in the registry

A command a package declares under `contributions` is a **registry entry before it ever runs**:
`get command` and `help` list it, with the package as its origin, so you can tell a contributed
command from a core one without loading anything.

```text
local://~ > get command | where origin != "core" | select spelling id origin
SPELLING       ID                             ORIGIN
get echo-item  dev.example.echo.command.emit  plugin(dev.example.echo, 0.1.0)
local://~ > help get echo-item
get echo-item  —  Emit a counted stream of integers.

SYNOPSIS
  get echo-item [--count <int>]

OPTIONS
  --count       int (default 2)
                  How many integers to emit.
…
CONTRACT
  id            dev.example.echo.command.emit
  origin        plugin(dev.example.echo, 0.1.0)
  stability     experimental
  phase         I
```

Typing it loads a `lazy` package on first use, from the prompt, an alias or a function body
alike. The same command is also reachable by its namespace, `echo:emit`, once the package is
loaded; a head whose namespace is not `ono:`, `exec:` or `fn:` resolves against the loaded
packages, by full id or last segment, and the values it streams seed the rest of the pipeline
exactly as a native producer's would:

```text
local://~ > get echo-item --count 3 | to json
[1,2,3]
local://~ > echo:emit --count 3 | to json
[1,2,3]
```

A namespace nothing has loaded is a structured refusal:

```text
local://~ > echo:emit --count 3
ono: Ono-Sendai-E0101 resolve.command_not_found unknown namespace `echo`
  the namespaces are `ono:`, `exec:`, `fn:` and a loaded package's name (ADR-0011, spec §31.22)
```

Commands a package answers only at its handshake, without declaring them, are listed by `load`
(`answerable, not spellable: …`) and reachable through the namespace alone. A package that
declares a contribution which would shadow one core already provides is told so by name.

## The lifecycle, and why it has four words

```text
ABSENT --install--> INSTALLED --enable--> ENABLED --load--> LOADED --invoke--> ACTIVE
```

Plus `degraded` (loaded, some optional capability denied) and `quarantined` (installed but
barred by trust or policy). Presence and execution are deliberately different states: startup
loads **no** package eagerly, queries no network-backed configuration, and that is checked by
the project's acceptance suite rather than merely intended.

## Confinement is enforced, not declared — and it is not isolation

Three words that are easy to run together, and Ono keeps them apart:

- **capability mediation** — Ono decides which operations the plugin protocol may ask *Ono* to
  perform. Default-deny, scoped, audited, revocable.
- **process confinement** — the restrictions the host installs before the package's first
  instruction: resource ceilings, no-new-privileges, its own session, descriptor and environment
  hygiene, a private working directory.
- **kernel isolation** — kernel policy that prevents the process from reaching the filesystem or
  the network directly. **The native tier does not provide this.**

A package runs in one of two tiers this build has, and `get plugin` names it:

| `execution_tier` | What it is | What holds it in |
|---|---|---|
| `wasm` | a WebAssembly component, run inside the runtime Ono embeds (ADR-0569) | by construction: no descriptors, no filesystem, no network, no environment; a memory ceiling the runtime enforces on every growth. No CPU ceiling, and the boundary says so |
| `native-confined` | an executable, run as a process of your user | process confinement, installed between fork and exec — and no kernel isolation |

A third name, `native-isolated` (seccomp and Landlock around a native process), is in the
execution-tier model and is not built.

> A native KUANG/11 plugin executes as a process of the Ono user. Ono limits its brokered
> capabilities and applies process confinement, but native execution is not a complete filesystem
> or network sandbox. Install native plugins only from sources you are willing to run as your
> user account.

A `native-confined` instance is confined **between fork and exec**, so a package cannot escape
what it agreed to — and every control is checked as it is installed, so a control the kernel
refuses stops the launch with `plugin.confinement_failed` (K11801) and never goes quietly missing:

| Declared | Enforced as |
|---|---|
| `memory_max: 64MiB` | `RLIMIT_DATA` at the negotiated ceiling |
| `cpu_budget: background` | a nice level — `"cpu_class":"background","nice":10` |
| — | bounded descriptors and file size, no core dumps |
| — | its own session, and `NO_NEW_PRIVS` |
| — | a private working directory: `…/kuang/dev.example.echo/work` |
| — | an environment built from nothing but `PATH`, `HOME`, `LC_ALL` and `TZ` |

That last row is the one to appreciate: **the shell's environment is not a side channel into a
package.** A component goes further and receives no environment at all — the example's
`echo:environment` answers `[]`.

Reaching a ceiling ends **the instance**, not the shell:

```text
local://~ > echo:hog --mib 512 | count
ono: Ono-Sendai-K11203 runtime.memory_limit the component reached its memory ceiling of 67108864 bytes and ended
  `runtime.memory_max` in the package's manifest declares the ceiling; the host caps it and never raises it
local://~ > get plugin | select state | to json
[{"state":"enabled"}]
```

`inspect plugin` shows the ceiling and what the instance holds now:

```text
local://~ > inspect plugin echo | select memory_limit memory_current cpu_time | to json
[{"memory_limit":67108864,"memory_current":1703936,"cpu_time":null}]
```

Filesystem and network access are `broker` — when the package asks *Ono*, the broker decides, and
a call outside a granted scope is refused and audited. For a native package that is a boundary
around the **host API**, not around the process: it runs as your user and can open any file and
reach any network your account can, without asking Ono at all. `inspect plugin` says so in the
record — `"filesystem":"broker"`, never `"kernel"` — because a scope the host cannot enforce must
never be shown as if it were a security boundary.

So for a native package a denied capability means **`brokered capability: denied`**. It does not
mean **`native direct OS access: not isolated by this execution tier`**. `help plugin-trust`
states the difference.

## Permissions are what you decide; capabilities are what the broker enforces

> A user grants intentions. KUANG/11 grants capabilities.

A **permission** is a statement in a person's words — *Read the clock*, *Connect to the
service's API*, *Change resources in it* — that a `kuang-package/2` manifest declares and that
resolves to one or more exact capabilities with their scopes. The host owns the vocabulary around
it: the *kind*, the *phase* (automatic, install, just-in-time, explicit) and the *risk* are
rendered from the host's own class table, and a package cannot lower them. `filesystem.write`
labelled as harmless is `permission.invalid_mapping` and the manifest never runs; nothing that
mutates can sit in a recommended profile. A package with no declaration — like the example, a
`kuang-package/1` manifest — gets derived permissions, one per capability, so every older package
installs through the same flow with plainer wording.

```text
local://~ > get permission echo --all
TITLE           STATE     WHEN       SCOPE
Read the clock  included  automatic  null
```

The example asks for one extension-local capability, so its only permission is an *automatic*
support row, which `get permission` shows with `--all`. A package that talks to an external
system has more: one row per permission with its state (`allowed`, `included`, `ask`, `denied`,
`custom`), when it is decided and its risk, and access profiles — `minimal`, `recommended`,
`operate` — that `set permission <name> --profile <profile>` applies. A profile that adds
mutation shows what it would allow and asks; `set permission <name> <permission> --decision deny`
withdraws one. The Kubernetes provider's wiki walks through a real one.

`--all` adds the support rows and the *legacy* rows — grants made by hand before the layer
existed, which keep working and are never silently widened. `--scope paths=…` replaces the
declared paths of a permission, says so on the line, and `get permission` then shows the
permission `custom` with the scope the broker enforces (v0.6.1). Every decision is kept in
`~/.config/ono/kuang/permissions.yaml`, every grant it mints carries the permission and the
profile on the `ono.capability-grant/1` record, and the audit trail correlates the prompt, the
answer and the grant.

**Just-in-time, at the moment of use.** A permission in the `jit` phase is not granted at install
and not refused either: the first call that needs it is the question, for the concrete value the
call names — *this* login helper, at *this* path — with the choices once, this session, always
for this program, deny, and details. `always` is a grant scoped to exactly that program. A script
cannot be asked; it gets `permission.required` (K11304) with the `set permission … --scope
programs=…` line that would allow it, and nothing was assumed. A denial by a person is
`permission.denied` (K11305), leading with the permission and naming the elevation.

**Upgrades re-consent only for the delta.** A new version that asks for the same permissions is
an update; one that adds a permission or widens a scope shows exactly that, and a script that did
not name the widening is refused with it in the message.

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
local://~ > load plugin dev.example.echo
local://~ > get capability --plugin dev.example.echo
PLUGIN            CAPABILITY  SCOPE  DURATION  DECISION  EXPIRES_AT
dev.example.echo  clock.read  null   always    allow     null
local://~ > echo:clock | to json
["2026-10-05T07:01:56.469495598Z"]
local://~ > get audit --plugin dev.example.echo | select capability action result | take 4
CAPABILITY     ACTION            RESULT
plugin.load    lifecycle.load    success
plugin.load    lifecycle.load    success
relation.read  command.invoke    denied
clock.read     capability.grant  success
```

Revoking is immediate, and the next call is the broker saying no, with its own code family:

```text
local://~ > revoke capability clock.read --plugin dev.example.echo | select status | to json
[{"status":"success"}]
local://~ > echo:clock
ono: Ono-Sendai-K11301 capability.denied `clock.read` is not granted: denied by operator policy
  `get capability --plugin <id>` shows what the package holds
```

Revoking a grant that a permission minted records the permission as denied, so it does not come
back at the next load; `set permission <plugin> <permission> --decision ask` clears that.

`--scope` and `--duration` are real, and an `always` grant **survives the session**. It is
written to a policy store — `~/.config/ono/kuang/policy.yaml` — and the audit trail to
`~/.local/state/ono/kuang/audit.jsonl`. A scope is written `key=value[,value]`:

```text
local://~ > grant capability filesystem.read --plugin dev.example.echo --scope "paths=/var/log/**" --duration always
PLUGIN          CAPABILITY       SCOPE            DURATION  DECISION  EXPIRES_AT
dev.example...  filesystem.read  {paths: [/va...  always    allow     null
local://~ > get capability --plugin dev.example.echo | select capability scope decision source | to json
[{"capability":"clock.read","scope":null,"decision":"deny","source":"default"},{"capability":"filesystem.read","scope":{"paths":["/var/log/**"]},"decision":"allow","source":"user-policy"}]
```

A new session reads it back with `"source":"user-policy"`. A scope key the
capability does not support is `E0202`; a malformed one is `E0201`. **A scope that cannot be
enforced is never offered** — which is what keeps the vocabulary from becoming decoration.

## Packages can extend the geography

A package may contribute **relationship edges** to the spatial model — and only under its
capability. The rules the acceptance suite pins:

- A package's `relation.write` is bounded to the relation ids its own declared shapes derive to
  (the `relations` scope), which is what lets the install include it automatically. A package
  whose relation permission is **denied** — `set permission <name> spatial-relations --decision
  deny` — contributes none of its edges to the map, and says which permission it lacks rather than
  failing silently. Contributions are filtered by capability *before* the merge, not after.
- A package that contributed nothing **removes** nothing: the map is still the same map.
- With the permission held, the edge appears and **names the contributing package as its
  provider**. You can always tell a kernel-asserted edge from one a plugin claimed.
- The edge carries a confidence and never claims to have been observed exactly.
- **Both ends must be places the host can already resolve.** A package asserts an edge; it never
  creates a place, and it cannot create untraceable truth.

The v0.3 external command adapters compose with this the same way: the loopback interface seen
natively and through `ip link` is **one place**, keeping both sources on the record.
`ps … | enter process` reconciles to the canonical identity of the same process, and entering
the raw bytes of `raw ip link` is `spatial.not_enterable` rather than a parsed table — raw
command output never becomes a place.

## Assistants and models

The contracts for AI assistants live here too — `get assistant`, `ask assistant`, `get model`,
`get finding`, autonomy levels, action plans, a model broker with data classification, and a rule
that untrusted data can never become an instruction.

**The model broker is built** (ADR-0566). `get model` answers from the providers you configure in
`~/.config/ono/kuang/models.yaml` — a local program or a remote endpoint that speaks
`ono-model/1`, each with a data policy:

```yaml
providers:
  - id: local-echo
    name: Local echo
    kind: local
    location: workstation
    command: [/home/william/.cache/wiki-work/a1/tree/bin/echo-model]
    context_window: 4096
    data_policy: local-only
  - id: absent
    name: Not installed
    kind: local
    location: workstation
    command: [/nonexistent/model]
    data_policy: local-only
```

```text
local://~ > get model
NAME           KIND   LOCATION     CONTEXT_WINDOW  TOOLS  DATA_POLICY
Local echo     local  workstation            4096  false  local-only
Not installed  local  workstation            null  false  local-only
local://~ > get model absent | select unavailable_reason | to json
[{"unavailable_reason":"`/nonexistent/model` is not an executable the shell can find"}]
```

A package granted `model.infer`, scoped to named providers, asks a model through the broker; the
data policy is applied before anything leaves the machine (a `credentials` class never reaches an
`external-ok` provider, `logs` leave redacted), and every request and its disclosure land in the
audit trail. With no `models.yaml`, `get model` is `[]`.

**No assistant ships.** `get assistant` and `get finding` are typed and empty, and `ask assistant`
refuses by name:

```text
local://~ > get assistant | to json; get finding | to json
[]
[]
local://~ > ask assistant nobody "hello"
ono: Ono-Sendai-E0102 resolve.target_not_found no loaded assistant answers to `nobody`
  `get assistant` lists the loaded assistants (spec §31.42)
```

Native assistance is the v0.10 specification, written and not built. The design rule worth
repeating: **no fake intelligence**. The shell never guesses destructive intent from vague text,
and an assistant is something you address by name, on purpose.

## Trying it today

The example package is built by the workspace from source — `kuang-example-plugin`, as an
executable and as a `wasm32-wasip2` component. Discovery, `verify` and `inspect` work with the
manifest alone: drop the YAML above into a directory under `ONO_PLUGIN_SOURCES` (default
`~/.local/share/ono/packages` and `/usr/share/ono/packages`) and `install plugin path:<dir>
--confirm` places it, compiling the component with `kuang-compile` on the way. Enablement,
decisions and grants are kept under `$XDG_CONFIG_HOME/ono` and `$XDG_STATE_HOME/ono`, and the
installed packages under `$ONO_PLUGIN_PATH`, so scratch values give you a clean slate:

```bash
export ONO_PLUGIN_PATH=~/scratch/plugins XDG_CONFIG_HOME=~/scratch/cfg XDG_STATE_HOME=~/scratch/state XDG_CACHE_HOME=~/scratch/cache
ono -c 'install plugin path:/home/me/src/dev.example.echo --confirm'
ono -c 'get plugin; get permission echo --all'
ono -c 'verify plugin echo | to json'
```

The first real package is the Kubernetes provider. The bootstrap catalog compiled into Ono 0.6.3
still names its v0.2.0 release; newer releases — v0.2.3 is current — are on the
[provider's release page](https://github.com/godspeed-you/ono-sendai-kubernetes/releases), and
`install plugin kubernetes` resolves it from a system package your distribution installed
(`ono-plugin-kubernetes`), from the package cache, or from a source directory. Setting it up and
working inside a cluster is documented in the provider's own wiki:
[ono-sendai-kubernetes wiki](https://github.com/godspeed-you/ono-sendai-kubernetes/wiki).

## What is still shallow

- **Three host services refuse.** A package asking the host to contribute relations through the
  host API, to append an attributed history entry, or to request a secret gets
  `provider.unavailable`: there is no store behind them yet (#203). The other host API domains —
  objects, schemas, context, views, streams, network, process, models — answer.
- **`native-isolated` is not built**: no kernel isolation for a native package (see above).
- **No CPU figure for an instance**, and `get plugin`'s `MEMORY` column stays `null`;
  `inspect plugin` has `memory_current` (#222).
- **A contributed command's declared risk is not enforced** — a mutating capability brings no
  risk class, and `destructive` brings no confirmation (#156).
- **`ono.plugin/1` carries both `isolation` and `execution_tier`** for overlapping questions
  (#199).
- On-disk plugin **state migrations** and a binary frame encoding are not built.

The project's own board carries all of it. See
[What Is Not Built Yet](What-Is-Not-Built-Yet).

---

Next: [Configuration](Configuration).
