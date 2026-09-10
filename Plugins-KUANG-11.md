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
| `get permission`, `set permission` | works — since v0.4.3, the layer a person decides in |
| `get capability`, `grant capability`, `revoke capability`, `get audit` | works — the raw mechanism underneath |
| `get assistant`, `get model`, `get finding` | works — typed, empty tables until an assistant package exists |
| `ask assistant` | works as far as it can: no assistant is loaded, so it refuses by name |

The whole lifecycle below was run against the example package the workspace builds
(`kuang-example-plugin`), so every output on this page is real.

## Installing is one sentence

Since v0.4.3 the whole ceremony is the name:

```text
local://~ > install plugin kubernetes

Kubernetes 0.2.0
Publisher: io.github.godspeed-you
Signature: valid
Publisher trust: project-trusted
Runtime: native process
  This plugin runs as the Ono user. KUANG/11 mediates brokered host capabilities and applies process confinement, but this execution tier is not complete filesystem or network isolation.

Recommended access:
  - Connect to Kubernetes clusters
  - Read Kubernetes configuration (paths ~/.kube/config, ~/.kube/*.yaml)
  - Use Kubernetes credentials
  - Add Kubernetes relationships to Ono
  - Keep plugin state and read the clock

Asked only when needed:
  - Run an external login helper

Not granted:
  - Change Kubernetes resources

Install with recommended access? [Y/n/details] y
Installed kubernetes 0.2.0. Ready to use.
local://~ > get k8s-pod --context prod --namespace shop | where phase == "Running"
```

A short name resolves through the catalogs the host knows — the built-in bootstrap catalog and
any operator catalog under `~/.config/ono/kuang/catalogs/` — to a canonical id and a release this
host can run; `path:<directory>` and `git:<url>` references keep working, and a name two catalogs
answer differently is refused as ambiguous rather than picked. Resolve, verify, plan, consent,
stage, place, enable, register, report: one transaction, and a failure anywhere leaves no package,
no enabled state and no grant behind. Nothing is spawned; a `lazy` package loads at the first
command that reaches it, in the same session. `details` shows every capability, scope, enforcement
and duration under the plain words; a script writes `--confirm` and gets exactly the recommended
access, or `--access <profile> --confirm` to name a wider one.

**How the package reached the machine is a separate question.** A payload arrives as a catalog
artifact fetched over HTTPS (a `.kuang` archive pinned to the catalog's digest, unpacked and
verified before anything else), a local directory, or a system package your distribution's
package manager placed under `/usr/lib/ono-sendai/plugin-sources/` — and none of that decides
anything: the same verification, the same prompt, the same transaction. A system copy is
preferred over a fetch, an installed package keeps the lineage it came through until you say
`--source system|catalog|local`, the same version with different contents from two places is
refused, and `inspect plugin <name>` shows the origin and whether it is still there.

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
package), `isolation`, `execution_tier`, `source`, `installed_at`, `loaded_at`, `restart_count`, `last_error`.
`MEMORY` is `null` for a package that is installed but not loaded — there is no instance to
measure. Load it and the figure is real, because the host measures what it limits; see
*Confinement is enforced, not declared — and it is not isolation* below.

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
local://~ > verify plugin dev.example.plain
PACKAGE          INTEGRITY  SIGNATURE  TRUST    COMPATIBILITY  RUNTIME
dev.example.plain  unknown  absent     unknown  compatible     trusted-native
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

`inspect plugin <id> | to json` is the whole picture: the manifest, the contributions
(`commands`, `schemas`, `targets`, `relations`), `capability_requests` with their state, the
verification result, the runtime's real figures, quotas and counters. `find plugin echo`
searches the configured sources — today the plugin path itself — and reports
`installed: true/false` per hit.

## Installing from a path, in a script

```text
local://~ > install plugin path:/srv/packages/dev.example.other
ono: Ono-Sendai-E0701 installing `dev.example.other` 0.3.0 from path:/srv/packages/dev.example.other needs the install plan confirmed
  nothing was written. Write `--confirm` to accept the plan non-interactively (spec §17.4, §31.9); `--access <profile>` selects the access it confirms
local://~ > install plugin path:/srv/packages/dev.example.other --confirm
TARGET                            OPERATION           STATUS   CHANGED  DURATION
ono.plugin/1[dev.example.othe...  ono.plugin.install  success  true        686ms
```

The refusal carries the plan as data, so a script can read what it would have accepted.
`--confirm` accepts the recommended profile and the safe defaults; a profile that adds explicit
mutation needs `--access <profile> --confirm`; a destructive permission is never enabled without
a person, and no flag changes that. `remove plugin <ref>` is the same shape in reverse, one
`ActionResult` row, and takes the package's permission decisions with it.

## Loading negotiates first

```text
local://~ > load plugin dev.example.echo
loaded dev.example.echo (degraded): dev.example.echo.command.emit dev.example.echo.command.count-forever … dev.example.echo.command.clock …
```

`load` validates the manifest, negotiates capabilities, and only then starts the runtime. A
denied *required* capability refuses **before the binary ever starts**. An installed package
loads with what its permissions decided: the example package's `clock.read` is class A —
extension-local, automatic — so it is included and the state is `loaded`; a package whose
install-phase permission was denied loads `degraded`, and `load` prints the state and the
contributed command ids, so what the package can and cannot do is visible at the moment it
becomes reachable. `--grant <capability>` on the `load` line is the raw session grant underneath
and still works.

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

Since v0.4 a contribution is a **registry entry before it ever runs**: `get command` and `help`
list it, with the package as its origin, so you can tell a contributed command from a core one
without loading anything.

```text
local://~ > get command | where id == "dev.example.echo.command.emit" | select id origin | to json
[{"id":"dev.example.echo.command.emit","origin":"plugin(dev.example.echo, 0.1.0)"}]
local://~ > get command | where id == "ono.process.get" | select origin | to json
[{"origin":"core"}]
```

A package that declares a contribution which would shadow one core already provides is told so
by name, rather than silently winning or silently losing.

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
- **process confinement** — the process-level restrictions the host installs before the package's
  first instruction: resource ceilings, no-new-privileges, its own session, descriptor and
  environment hygiene, a private working directory.
- **kernel isolation** — kernel policy that prevents the process from reaching the filesystem or
  the network directly. **The `native-process` tier does not provide this.**

> A native KUANG/11 plugin executes as a process of the Ono user. Ono limits its brokered
> capabilities and applies process confinement, but native execution is not a complete filesystem
> or network sandbox. Install native plugins only from sources you are willing to run as your
> user account.

A `native-process` instance is confined **between fork and exec**, so a package cannot escape
what it agreed to — and every one of these is checked as it is installed, so a control the kernel
refuses stops the launch instead of being quietly absent:

| Declared | Enforced as |
|---|---|
| `memory_max: 64MiB` | `RLIMIT_DATA` at the negotiated ceiling |
| `cpu_budget: background` | a nice level — `"cpu_class":"background","nice":10` |
| — | bounded descriptors and file size, no core dumps |
| — | its own session, and `NO_NEW_PRIVS` |
| — | a private working directory: `…/kuang/dev.example.echo/work` |
| — | an environment built from nothing but `PATH`, `HOME`, `LC_ALL` and `TZ` |

That last row is the one to appreciate: **the shell's environment is not a side channel into a
package.** `echo:environment` answers `["HOME","LC_ALL","PATH","TZ"]` and nothing else, whatever
you had exported.

Because the host measures what it limits, the health figures are figures rather than nulls —
`memory_current`, `memory_limit` and `cpu_time` are read from the kernel:

```text
local://~ > inspect plugin dev.example.echo | select memory_limit | to json
[{"memory_limit":67108864}]
```

And reaching a ceiling ends **the instance**, not the shell:

```text
local://~ > echo:hog --mib 512 | count
ono: Ono-Sendai-K11203 runtime.memory_limit …
local://~ > get plugin | select state | to json
[{"state":"enabled"}]
```

Filesystem and network access are `broker` — when the package asks *Ono*, the broker decides, and
a call outside a granted scope is refused and audited. That is a boundary around the **host API**,
not around the process: a `native-process` package runs as your user and can open any file and
reach any network your account can, without asking Ono at all. `inspect plugin` says so in the
record — `"filesystem":"broker"`, never `"kernel"` — because a scope the host cannot enforce must
never be shown as if it were a security boundary.

So a denied capability means **`brokered capability: denied`**. It does not mean **`native direct
OS access: not isolated by this execution tier`**. `help plugin-trust` states the difference; the
stronger tier that would close it (`native-isolated`, with seccomp and Landlock) is named in the
execution-tier model and is not implemented.

## Permissions are what you decide; capabilities are what the broker enforces

> A user grants intentions. KUANG/11 grants capabilities.

A **permission** is a statement in a person's words — *Connect to Kubernetes clusters* — that a
`kuang-package/2` manifest declares and that resolves to one or more exact capabilities with their
scopes. The host owns the vocabulary around it: the *kind*, the *phase* (automatic, install,
just-in-time, explicit) and the *risk* are rendered from the host's own class table, and a package
cannot lower them. `filesystem.write` labelled as harmless is `permission.invalid_mapping` and the
manifest never runs; nothing that mutates can sit in a recommended profile. A package with no
declaration gets derived permissions, one per capability, so every older package installs through
the same flow with plainer wording.

```text
local://~ > get permission kubernetes
PERMISSION          TITLE                                  STATE     WHEN         RISK
cluster-access      Connect to Kubernetes clusters         allowed   always       observe
kubeconfig-read     Read Kubernetes configuration          allowed   always       sensitive-read
credential-use      Use Kubernetes credentials             allowed   always       sensitive-read
spatial-relations   Add Kubernetes relationships to Ono    included  automatic    local
credential-helper   Run an external login helper           ask       when-needed  execute
cluster-mutation    Change Kubernetes resources            denied    explicit     mutate
local://~ > set permission kubernetes --profile operate
Kubernetes will be allowed to change Kubernetes resources.
Individual mutate/destructive commands keep their own confirmations and dry-run rules.
Allow changes? [y/N/details] y
local://~ > set permission kubernetes cluster-mutation --decision deny | select state | to json
[{"state":"denied"}]
```

`--all` adds the support rows and the *legacy* rows — grants made by hand before the layer
existed, which keep working and are never silently widened. Every decision is kept in
`~/.config/ono/kuang/permissions.yaml`, every grant it mints carries the permission and the
profile on the `ono.capability-grant/1` record, and the audit trail correlates the prompt, the
answer and the grant.

**Just-in-time, at the moment of use.** A permission in the `jit` phase is not granted at install
and not refused either: the first call that needs it is the question, for the concrete value the
call names —

```text
local://~ > get k8s-pod --context eks-prod
Kubernetes needs to run an external program to authenticate to the selected context:
  /usr/local/bin/aws
Allow this helper? [o] once  [s] this session  [a] always for this program  [n] deny  [d] details
```

— and `always` is a grant scoped to exactly that program. A script cannot be asked; it gets
`permission.required` (K11304) with the `set permission … --scope programs=…` line that would
allow it, and nothing was assumed. A denial by a person is `permission.denied` (K11305), leading
with the permission and naming the elevation.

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

Since v0.4, `--scope` and `--duration` are real, and an `always` grant **survives the
session**. It is written to a policy store — `~/.config/ono/kuang/policy.yaml` — and the audit
trail to `~/.local/state/ono/kuang/audit.jsonl`:

```text
local://~ > grant capability filesystem.read --plugin dev.example.echo --scope {paths: ["/var/log/**"]} --duration always
policy store written
local://~ > get capability --plugin dev.example.echo | select capability scope decision | to json
[{"capability":"filesystem.read","scope":{"paths":["/var/log/**"]},"decision":"allow"}]
```

A new session reads it back as `{"decision":"allow","source":"user-policy"}`. A scope key the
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
the manifest alone — drop the YAML above into a directory under `ONO_PLUGIN_SOURCES` (default
`~/.local/share/ono/packages` and `/usr/share/ono/packages`) and `install plugin path:<dir>
--confirm` places it, or lay it out under `ONO_PLUGIN_PATH` directly and `get plugin` will list it.

```bash
ONO_PLUGIN_PATH=/tmp/plugins ono -c 'install plugin path:/tmp/sources/dev.example.echo --confirm'
ONO_PLUGIN_PATH=/tmp/plugins ono -c 'get plugin; get permission echo'
ONO_PLUGIN_PATH=/tmp/plugins ono -c 'verify plugin echo | to json'
```

The Kubernetes provider is the reference, released as
[v0.2.3](https://github.com/godspeed-you/ono-sendai-kubernetes/releases/tag/v0.2.3): the built-in
catalog names it, and `install plugin kubernetes` resolves it from a system package your
distribution installed, from the package cache, or from a source directory. Setting it up and
working inside a cluster is documented in the provider's own wiki:
[ono-sendai-kubernetes wiki](https://github.com/godspeed-you/ono-sendai-kubernetes/wiki). Enablement, decisions and grants are kept under `$XDG_CONFIG_HOME/ono`
and `$XDG_STATE_HOME/ono`, so scratch values give you a clean slate.

## What is still shallow

- **The wasm-component tier does not exist.** `RuntimeKind::WasmComponent` is in the manifest
  vocabulary and is never spawned; `native-process` is the only tier that runs.
- **Ten of the sixteen host API domains of §31.12 are absent** — objects, schemas, commands,
  relations as host calls, views, context, history, network, process, secrets and models — and
  streams, filesystem, state and clock are partial.
- **`ono-model-broker` is designed and not written.** `get assistant`, `get model` and
  `get finding` answer empty because there is nothing configured to answer, which is honest, but
  there is no inference path yet.
- On-disk plugin **state migrations** and a binary frame encoding are not built.

The project's own board carries all of it. See
[What Is Not Built Yet](What-Is-Not-Built-Yet).

---

Next: [Configuration](Configuration).
