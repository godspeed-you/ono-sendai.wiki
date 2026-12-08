# Plugins (KUANG/11)

KUANG/11 is Ono's extension runtime, named after the icebreaker Case rides through Straylight's
ICE. The idea: **Ono is the deck, KUANG/11 is the software you load into it.**

A package contributes real commands producing real objects into the same typed pipeline as
native commands — a Postgres plugin gives you `stream<T>` you can `where` and `sort`, not a wall
of text with a nicer banner.

As of Ono 0.8.0 the whole management surface runs.

| Command | Status |
|---|---|
| `get plugin`, `load plugin`, `unload plugin` | works |
| `find plugin`, `inspect plugin`, `verify plugin`, `install plugin`, `remove plugin`, `set plugin` | works |
| `get permission`, `set permission` | works — since v0.4.3, the layer a person decides in |
| `get capability`, `grant capability`, `revoke capability`, `get audit` | works — the raw mechanism underneath |
| `get model` | works — reads the model providers you configure in `kuang/models.yaml` |
| `get assistant`, `get finding`, `ask assistant` | typed, and empty: no assistant package exists yet, so `ask assistant` refuses by name |

The outputs on this page come from the example package the workspace builds
(`kuang-example-plugin`, a WebAssembly component installed as `dev.example.echo`). They were first
recorded with the 0.6.2 binary; the record shapes and the error reports are those of 0.8.0, and the
refusals that need no running component were recorded again with 0.8.0. The first real-world
package is the Kubernetes provider, which lives in its own
repository and documents itself in its own wiki:
[ono-sendai-kubernetes wiki](https://github.com/godspeed-you/ono-sendai-kubernetes/wiki).

## Installing is one sentence

Since v0.4.3 the whole ceremony is a reference — a short name a catalog knows, or a directory:

```text
local://~ > install plugin path:/home/operator/src/dev.example.echo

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
ono.plugin/2[dev.example.echo, 0.1.0]  ono.plugin.install  success  true        4.39s
local://~ > get echo-item --count 3 | to json
[1,2,3]
```

A package with more to ask shows more: the recommended access in plain words, what is *asked
only when needed* (a login helper, say, asked about at first use for that one program), and what
is *not granted* at all — changing an external system is a permission you enable deliberately.
`details` shows every capability, scope, enforcement and duration under the plain words.

Everything in that dialogue that the package wrote — its name, its publisher, the titles of its
permissions — is drawn inert *(new in v0.7)*: a control character or an invisible format
character shows as a visible escape, every value is one visible line cut to the terminal's width,
and the package's name is a display name. A package cannot forge a line of the install or consent
dialogue, by a newline or by padding to the width so that it wraps.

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
running, until you install it again. An operator catalog may name `certificate_authorities` —
PEM files, absolute or relative to the catalog file — and that catalog's HTTPS artifacts are then
verified against them in place of the public roots *(new in v0.6.5)*; the built-in catalog, or a
catalog of unknown origin, naming one is refused as `package.invalid`, and a named file that
cannot be read refuses the fetch with `plugin.catalog_unavailable`.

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

Those are `ono.plugin/2` records — `get plugin | where state == "loaded" | count` is an
ordinary pipeline, and `to json` shows the rest:

```text
local://~ > get plugin | to json
[{"id":"dev.example.echo","name":"echo","version":"0.1.0","publisher":"dev.example","state":"installed","trust":"local","execution_tier":"wasm","roles":["provider"],"enabled":true,"readiness":"ready","active_version":true,"source":"path:/home/operator/src/dev.example.echo","integrity":"sha256:95031374139178b7ebd4a1519498e134e835e83172fb2f6b918b234804bccdee","kuang_api":">=11.1 <12","jobs":0,"memory":null,"cpu_time":null,"state_usage":null,"degraded_reason":null,"quarantine_reason":null,"installed_at":"2026-10-05T07:00:48.708418702Z","loaded_at":null,"restart_count":0,"last_error":null}]
```

`execution_tier` is the one field naming what an instance runs in: `native-confined` for an
executable, `wasm` for a component, `core-built-in` for a package of declarations the shell carries out
itself, such as the SDK's adapter example `dev.example.users`.
Since v0.6.5 the record is `ono.plugin/2` (ADR-0996): the older `isolation` field is gone, and the
manifest's own word is `inspect plugin <id> | select manifest` (`runtime.kind`). The same release
filled in the figures: `memory` is the loaded instance's measured allocation, `cpu_time` is new
(null for a component, whose engine keeps no per-instance CPU account, and for a package with no
instance), and `jobs` counts the invocations running in the instance (ADR-0997, ADR-0998).
`inspect plugin` adds the instance's `memory_current` and its `memory_limit`.

A directory whose manifest does not validate is reported, never silently skipped — an installed
package that cannot load is a fact about your machine:

```text
local://~ > get plugin
ono: error: Ono-Sendai-E0403 provider.schema_violation /home/operator/.config/ono/plugins/dev.example.broken holds a package that does not validate: package.invalid: not a valid kuang-package/1 manifest: missing field `package`
  the same error for 1 more value
  help: `verify plugin <reference>` reports which rule failed (spec §31.7)
ID                VERSION  STATE      TRUST  JOBS  MEMORY
dev.example.echo  0.1.0    installed  local     0    null
```

Package ids are reverse-DNS and must begin with the publisher; nothing outside the project may
claim `ono.*`, and the check happens before a single byte of the package runs. The same
registration refuses a command whose declared risk sits below what its capabilities can do
*(new in v0.6.5)*: a command needing a `mutate` capability (`network.connect`, `process.exec`,
`process.signal`, `provider.mutate`, `state.persist`, `secret.use`, `relation.write`,
`history.write`) must say `risk: mutate` or higher, one needing `filesystem.write` must say
`risk: destructive`, and a declaration that does not is `package.invalid` — reported by
`get plugin`, absent from `get command`. The fix is one `risk:` line.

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
local://~ > find plugin echo --source path:/home/operator/src
NAME  ID                VERSION  TRUST  SOURCE_KIND  SOURCE            INSTALLED
echo  dev.example.echo  0.1.0    local  local-path   path:/home/op...  false
```

The first hit comes from the bootstrap catalog compiled into the shell.

## Installing from a path, in a script

```text
local://~ > install plugin path:/home/operator/src/dev.example.echo
ono: error: Ono-Sendai-E0701 safety.confirmation_required installing `dev.example.echo` 0.1.0 from path:/home/operator/src/dev.example.echo needs the install plan confirmed
  help: nothing was written. Write `--confirm` to accept the plan non-interactively (spec §17.4, §31.9); `--access <profile>` selects the access it confirms
local://~ > install plugin path:/home/operator/src/dev.example.echo --confirm
TARGET                            OPERATION           STATUS   CHANGED  DURATION
ono.plugin/2[dev.example.echo...  ono.plugin.install  success  true        498ms
```

The refusal carries the plan as data, so a script can read what it would have accepted.
`--confirm` accepts the recommended profile and the safe defaults; a profile that adds explicit
mutation needs `--access <profile> --confirm`; a destructive permission is never enabled without
a person, and no flag changes that. `remove plugin <ref>` is the same shape in reverse, one
`ActionResult` row, and takes the package's permission decisions with it.

## Components are compiled once, at install *(v0.6.2; again after v0.6.3, v0.6.4, v0.6.6 and v0.7.1)*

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
ono: error: Ono-Sendai-K11105 load.component_not_compiled the component of `dev.example.echo` (/home/operator/.config/ono/plugins/dev.example.echo/runtime/echo.wasm) has not been compiled for this shell (no artifact in `/home/operator/.cache/ono/kuang/compiled` or `/usr/lib/ono-sendai/kuang-compiled`); run `kuang-compile /home/operator/.config/ono/plugins/dev.example.echo/runtime/echo.wasm`
  help: `kuang-compile` compiles a component once, for this engine release and this architecture (ADR-0914, ADR-0916); `install plugin` runs it, and an engine upgrade or a changed component needs it again
```

```bash
$ kuang-compile /home/operator/.config/ono/plugins/dev.example.echo/runtime/echo.wasm
/home/operator/.cache/ono/kuang/compiled/4b9b43e92ff743218fdb91506bd9bbd499afab38bab2512946cda0b57562d01a.cwasm
```

After an engine upgrade the same refusal reads `has a compiled artifact this shell's engine
(…) refuses`, with `reason: incompatible` in its metadata, and names the same command.
`kuang-compile --help` names the engine it compiles for — `wasmtime 48.0.11 on x86_64` in 0.8.0.

Running it twice is harmless. The rules that keep this honest, because what the shell maps is
native code:

- an artifact is keyed on the **exact wasmtime release** and the architecture — every engine
  upgrade, patch releases included, asks for the command once (`reason: incompatible`); an Ono
  upgrade that keeps the engine keeps the artifacts. v0.6.3 moved from wasmtime 47.0.4 to
  48.0.5, v0.6.4 to 48.0.8, v0.6.6 to 48.0.10 and v0.7.1 to 48.0.11, each for security
  advisories, so the upgrade to each of them asks once per component; v0.6.5, v0.7.0 and v0.8.0
  kept the engine, and a component compiled for v0.7.1 loads in v0.8.0 unchanged;
- an artifact, its store, or any directory above them that another user could write is refused
  as `untrusted` and never loaded; a symbolic link from the store down is refused too;
- an artifact you may not read is `unreadable`, and `kuang-compile` does not fix that — the
  message says what does;
- the store follows the session's environment: after `set env XDG_CACHE_HOME = …`, `load`,
  `inspect` and `install` use the store it names.

`docs/MIGRATION.md` §10 in the repository has the full list, and §14, §16 and §18 the three
recompiles since.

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
ono: error: Ono-Sendai-E0702 safety.policy_denied `dev.example.echo` is disabled and is not loaded
  help: `set plugin dev.example.echo --enabled true` makes it eligible again (spec §31.3)
```

A launch the kernel refuses before the first confinement control is in place names why *(new in
v0.6.5)*: `… was not started because the spawn failed before <control> could be installed:
Permission denied (os error 13)`.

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
ono: error: Ono-Sendai-E0101 resolve.command_not_found unknown namespace `echo`
  help: the namespaces are `ono:`, `exec:`, `fn:` and a loaded package's name (ADR-0011, spec §31.22)
```

Commands a package answers only at its handshake, without declaring them, are listed by `load`
(`answerable, not spellable: …`) and reachable through the namespace alone. A package that
declares a contribution which would shadow one core already provides is told so by name.

### A destructive command is confirmed *(new in v0.6.5)*

A contributed command's declared risk is enforced (ADR-1001). One declared `risk: destructive`
needs `--confirm` on every run — at a terminal, in a script and in a background job alike —
exactly as Ono's own `protect` or `stop socket` does. Without it the run is refused with
`safety.confirmation_required` before the package is loaded or sent anything:
`` `<spelling>` is destructive and was not confirmed ``, with the help "nothing was changed.
Write `<spelling> --confirm` to act". Nothing prompts. `--confirm` counts wherever it is
written on the line, and takes the next word only when that word is `true` or `false`, so
`remove echo-record --confirm r1` confirms and binds `r1` to the selector. `help` and completion
offer the flag. A `risk: mutate` command asks for nothing.

The risk a package declares is a floor the host checks: a command cannot declare less than its
capabilities can do (see above), a declaration the package makes only in its handshake is checked
the same way when the command is invoked, and where a command is declared on disk and in the
handshake the stronger declaration decides its confirmation. A host call that needs a
`destructive` capability — `recovery.restore` today — belongs to the command that declared it
(ADR-1022): the broker refuses it with `capability.denied`, `reason: undeclared-by-command`, unless
every invocation open in the instance is a command that declared the capability.

The Kubernetes provider's `remove k8s-resource` is `risk: destructive`, so even its default
server dry run reads `remove k8s-resource --context prod --kind ConfigMap --name stale --confirm`.

### How a package's answer arrives

- **A stream carries the whole answer** *(v0.6.5)*. A contributed command or target whose package
  answers `cancelled` without having been cancelled ends with `stream.cancelled` and status 1,
  after the values it sent.
- **A bounded contributed target streams** *(v0.6.5)*: `get <target> | take N` returns on the Nth
  value and stops the package; a failure after some values fails the command, with the values that
  arrived standing beside the error.
- **`watch <contributed target>` refuses** with `provider.unsupported` and names `get <target>`
  of an unbounded target as the live read a package has (ADR-1013).
- **A package's waits are bounded** *(v0.7.1)*: `streams.next` waits at most the call deadline
  (5 s by default), and `unload plugin` returns within two seconds, a busy instance ending after
  its current call.

## Packages in jobs, and a busy instance *(v0.6.5)*

A background job runs a package in the session's own instance, the one `get plugin` lists
(ADR-0995). The audit trail holds one `lifecycle.load` and one `lifecycle.unload` per instance,
and `unload`, `disable`, `remove`, a reload and the session's end all record the unload. A job and
the shell that reach a package at the same moment share one instance, loaded once (ADR-1026). A
package's `context.get` inside a job answers where the session stands now, which can differ from
the job's start directory.

- **`kill %N` and Ctrl-C cancel an invocation.** A job blocked on a contributed command or target
  ends on `kill %N`, and Ctrl-C ends a contributed command read in the foreground; the line ends
  as interrupted (130) and the instance stays loaded (ADR-0998).
- **An invocation beyond the package's concurrency ceiling waits for a slot** (ADR-1027). It runs
  when an invocation of the instance ends; after ten seconds without a free slot it is refused
  with `runtime.concurrency_limit` (K11207), naming the invocations that hold the slots, and
  Ctrl-C ends the wait. The bound is no setting; `take`, `let xs = (get …)` or a higher
  `max_concurrent_invocations` in the manifest avoid the wait.
- **A just-in-time permission is asked of the evaluator that invoked** (ADR-1023). A background
  job asks nobody and gets `permission.required` with the remedy; the foreground at a terminal is
  asked, also in an instance a job loaded.
- **A view belongs to its invocation** (ADR-0991, ADR-1028). A package built with
  `ono-kuang-sdk` 0.6.5 or later names the invocation when it opens a view. One built with an
  earlier SDK is accepted while one invocation is open in the instance and refused with
  `view.protocol_error` while several are; the refusal names both remedies — rebuild with the
  SDK, or declare `runtime.max_concurrent_invocations: 1` in the manifest.

## A package's views

A package's lens — the constrained view tree of the KUANG/11 view contract — is drawn through the
host's own renderer *(new in v0.7)*, the one ordinary output uses, and its text is inert like any
other value from outside. A horizontal `Split` stacks its panes; under `--plain` a lens mounts and
reads keys and appends each frame as plain lines; a package's table at a narrow terminal keeps its
first column and names the columns it leaves out. The view contract itself is unchanged. In
[The Deck](The-Deck) *(new in v0.8)* a package's view opens in the result area with its own keys,
and hears `focus` and `blur` when the keyboard moves to it and away — event kinds the protocol
always named, so a package that ignores unknown events needs no change.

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
| — | a private working directory: `~/.local/state/ono/kuang/dev.example.echo/work` |
| — | an environment built from nothing but `PATH`, `HOME`, `LC_ALL` and `TZ` |

That last row is the one to appreciate: **the shell's environment is not a side channel into a
package.** A component goes further and receives no environment at all — the example's
`echo:environment` answers `[]`.

The working directory is the package's own *(v0.7.1, ADR-1410)*. A program a package runs through
`process.exec` runs there too, with `HOME` pointing at it (it used to be
`$TMPDIR/ono-kuang-exec/<id>`), so `process.exec` needs a state directory (`XDG_STATE_HOME` or
`HOME`). The directory is refused when it is a symbolic link, belongs to another user, or others
may write it — group write is allowed only for the user's own private group — with
`plugin.confinement_failed` (`control=working_directory`) or `io.permission_denied`; inspect it,
then remove it or `chmod 700` it.

Reaching a ceiling ends **the instance**, not the shell:

```text
local://~ > echo:hog --mib 512 | count
ono: error: Ono-Sendai-K11203 runtime.memory_limit the component reached its memory ceiling of 67108864 bytes and ended
  help: `runtime.memory_max` in the package's manifest declares the ceiling; the host caps it and never raises it
local://~ > get plugin | select state | to json
[{"state":"enabled"}]
```

`inspect plugin` shows the ceiling and what the instance holds now:

```text
local://~ > inspect plugin echo | select memory_limit memory_current cpu_time | to json
[{"memory_limit":67108864,"memory_current":1703936,"cpu_time":null}]
```

Since v0.7.1 a component's memory ceiling bounds all its memories and its tables together
(16 bytes per table element), and a component may create at most 256 core instances, 16 memories
and 64 tables (ADR-1435).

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

**An answer grants exactly the values it showed** *(v0.7.1, ADR-1411)*. A path is stored as a
literal, never as a pattern, and a request whose name — a host, a secret, a program — carries one
of `*?[]{}` is refused with `permission.required` without a prompt. Grants an earlier release
stored with `always` keep their values as they were: review `get capability --plugin <id>` for
entries with pattern characters and revoke what is wider than you meant.

**A permission the package derives at run time is decided at its use** *(v0.9.1, ADR-1483 …
ADR-1486)*. When a manifest declares a scope `runtime-derived` — a cluster endpoint read from a
kubeconfig — an install or a profile grants nothing for it: the first call asks for the exact host
and port (or program), a script is refused with the exact `set permission … --scope` line, and
`set permission … --decision allow` without a concrete `--scope` is refused (K11308). A scoped
`network.connect` grant reaches only the hosts *and* ports it names, and the broker resolves a
granted name once and connects only to an address it decided: a name reaches every address but
loopback, unspecified, link-local, multicast and broadcast ones, which a grant reaches by naming
them (`localhost` for loopback). `get audit` names the address a connection went to.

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
ono: error: Ono-Sendai-K11301 capability.denied `clock.read` is not granted: denied by operator policy
  help: `get capability --plugin <id>` shows what the package holds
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
enforced is never offered** — which is what keeps the vocabulary from becoming decoration. A
brokered `filesystem.read` reads regular files only, and refuses a FIFO or a device with
`provider.unsupported` *(v0.7.1)*.

The trail itself is bounded *(v0.7.1, ADR-1437)*. One instance may add 1,000 records with
`audit.log` and 1,000 with `audit.event`, each at most 16 KiB, and the next is refused with
`resource.item_limit` or `resource.byte_limit`. In a broker record, a part the package chose — a
scope, a target, error metadata — larger than 1 KiB is stored as
`{"truncated":true,"bytes":N,"head":…}`; one instance's trail keeps its newest 10,000 records in
memory, and an `audit.dropped` record says how many it let go. `audit.jsonl` is moved aside at
16 MiB, and three earlier generations are kept, `audit.jsonl.1` to `audit.jsonl.3`.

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

v0.6.5 filled in the rest of the geography a package can declare:

- **A relation shape may carry a name and a cost** (ADR-1006):
  `<from>-><to>[; name=<word>][; cost=<cheap|normal|expensive|privileged|remote>]`. A package
  that uses either needs v0.6.5 or later; an older host refuses it at load.
- **A relation may lead into another package's kind of place.** A shape naming another package's
  schema loads and waits for that kind, and `follow` loads the installed package that contributes
  it (ADR-1008). Unloading a package withdraws its relations, and a reload declares them anew.
- **A schema may declare its `scope`** (ADR-1009): `scope: [<field>, …]` in a package's own
  schema document makes its places report a `plugin:` scope —
  `plugin:cluster=kind-ono/namespace=shop` — and movement between two such scopes records
  `scope_crossing`.
- **Spatial words load an installed package** (ADR-1005, ADR-1021): `find place --role`,
  `find place --type`, `jump <kind>/<key>` and `jump @<pin>` load the package whose on-disk
  declarations name that role or kind, so a `lifecycle.load` can appear in the trail without a
  contributed command. A pin whose kind no installed package contributes is reported by
  `jump @<pin>` and removed by `unpin <name>`, and the rest of the pin store keeps working.
- **`find place` says when it stopped at its bound**, on the diagnostic stream, after reading
  1024 objects from one contributed target (ADR-1007).
- **The host keeps a package's edges** through `relations.contribute` (#203): for the session,
  along the package's own declared relations, at most 1024 per package and 4096 bytes per edge;
  a larger edge is `resource.item_limit` and nothing of that call is kept (ADR-1031).
  `relations.query` reads them back as `inferred`.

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
    command: [/home/operator/bin/echo-model]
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
ono: error: Ono-Sendai-E0102 resolve.target_not_found no loaded assistant answers to `nobody`
  help: `get assistant` lists the loaded assistants (spec §31.42)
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
ono -c 'install plugin path:/home/operator/src/dev.example.echo --confirm'
ono -c 'get plugin; get permission echo --all'
ono -c 'verify plugin echo | to json'
```

The first real package is the Kubernetes provider. The bootstrap catalog compiled into Ono 0.8.0
still names its v0.2.0 release; newer releases — v0.2.3 is current — are on the
[provider's release page](https://github.com/godspeed-you/ono-sendai-kubernetes/releases), and
`install plugin kubernetes` resolves it from a system package your distribution installed
(`ono-plugin-kubernetes`), from the package cache, or from a source directory. Setting it up and
working inside a cluster is documented in the provider's own wiki:
[ono-sendai-kubernetes wiki](https://github.com/godspeed-you/ono-sendai-kubernetes/wiki). Since
Ono 0.6.5 its `remove k8s-resource` needs `--confirm`, for the default server dry run as well as
for the real deletion (`--dry_run false --confirm`).

## What is still shallow

- **No secret store.** `secrets.request` answers `provider.unavailable` and issues no handle:
  the shell keeps no secret store, the environment is never read for one, and no host call this
  build serves would consume a handle (ADR-1016). The other two services that refused until
  v0.6.5 answer (#203): `relations.contribute` (above), and `history.append`, which keeps a
  package's entry in `~/.local/state/ono/history-packages/<package-id>.jsonl`, apart from the
  operator's history — the prompt never recalls it, and `history.query` returns every entry with
  its `package` (ADR-1015). The other host API domains — objects, schemas, context, views,
  streams, network, process, models — answer.
- **`native-isolated` is not built**: no kernel isolation for a native package (see above).
- **No CPU figure for a component.** `cpu_time` stays null for a `wasm` instance, because the
  engine keeps no per-instance CPU account, and a component has no CPU ceiling (ADR-0997).
- **Two restrictions fail closed until a host call names its invocation**: a `recovery.restore`
  beside an invocation that did not declare it, and a foreground permission question while a
  job's invocation is open in the same instance (ADR-1022, ADR-1023).
- **`watch` of a contributed target refuses** until an event vocabulary for contributed targets
  is decided (ADR-1013).
- On-disk plugin **state migrations** and a binary frame encoding are not built.

The project's own board carries all of it. See
[What Is Not Built Yet](What-Is-Not-Built-Yet).

---

Next: [Configuration](Configuration).
