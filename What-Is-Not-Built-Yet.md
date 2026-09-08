# What Is Not Built Yet

The title is kept because links point at it; the content changes shape with every release. In
v0.2.0 this page listed 114 declared commands that refused to run. In v0.3.0 it listed depth
gaps. **In v0.4.3 the list is shorter than it has ever been** — v0.4.0 closed most of what
stood here, including four things this page previously called out as missing outright: agentless
links, package signatures, plugin process confinement and fuzzing in the gate. Kernel isolation
of a native plugin — a filesystem and network boundary the kernel enforces — is **still not
built**: the native tier is not a complete filesystem or network sandbox, and it says so rather
than borrowing the word; see [Plugins / KUANG-11](Plugins-KUANG-11).

All 188 declared commands run — `get command | count` is 188, `get command | where phase ==
"planned" | count` is 0 — so what remains is **depth, proof, and one measured performance
defect**. Every claim below was run against the v0.4.0 binary and re-checked on the v0.4.3
implementation branch; the KUANG/11 items — installation by name, permissions, catalogs, system
packages — are built there, and the list below says what still is not.

The per-command view is in the [Command Index](Command-Index). The project's own list is
`docs/STATE.md` → *Next up* in the repository; this page is the user-facing reading of it.

## The one thing that ships red

**`get socket | take 1` pays for the whole table on a host with thousands of sockets.**

This release ships with one failing acceptance case, deliberately, and says so in its own
release notes. Case `152` opens 5 000 listening unix sockets and measures against spec §34's
50 ms per-row budget:

| Measurement | Result |
|---|---|
| first socket row | **61 ms** (budget 50 ms) |
| first connection row | **61 ms** (budget 50 ms) |
| the *whole* socket table | 68 ms |
| the same on an ordinary host (2 sockets) | 47 ms — within budget |
| cold start under load, whole table | within budget |

The shape is the diagnosis: the first row costs almost as much as all of them, because the
provider reads the complete `sock_diag` dump before it yields row one, where §34's per-row
budget assumes it streams.

**It is a performance defect, not a correctness one.** The rows are right; they arrive later
than the specification allows. The case stays red rather than relaxed, and making the socket
provider stream is the next thing on the project's board. If you are querying sockets on a host
with thousands of them, expect `take 1` to cost what the full listing costs.

## Closed since v0.3.0

Worth listing, because this page told you about most of them and you may have written around
them:

| Was | Now |
|---|---|
| `--agentless` recorded but served by the agent | a real reduced provider set over standard commands; a target it cannot answer is refused **by name** |
| no signing, `signature: absent` always | Ed25519 signatures over every file; `verify plugin` answers integrity, signature, trust and compatibility separately; K11004/K11005 refuse |
| plugin `memory`/`cpu` figures `null` | the host measures what it limits: `memory_current`, `memory_limit`, `cpu_time` are real |
| plugins ran as a bare `Command` | confined between fork and exec: `RLIMIT_DATA`, nice level, bounded fds, `NO_NEW_PRIVS`, private cwd, an environment of `PATH`/`HOME`/`LC_ALL`/`TZ` only |
| contributed commands absent from `get command` and `help` | a contribution is a registry entry before it ever runs, with the package as its `origin` |
| grants last the session; no `--scope`/`--duration` | scopes and leases are real, and an `always` grant survives in `kuang/policy.yaml` |
| no fuzz targets in the gate | the five targets of spec §35.6, with a corpus and a bounded run on every gate |
| JSON keys alphabetical | JSON is written in schema order |
| `select error.code` projected the whole error | dotted paths reach into an error; `$err.code` works too |
| `diff` of two fresh snapshots reported `changed` for every object | `get user \| diff (get user)` is `[]`; only degenerate identities still collide (below) |
| `to bytes --field body` refused a record | writes the one field verbatim |
| `read file` of a large file streamed several `bytes` values | one value |
| `tail file` / `watch file` polled every 100 ms | inotify subscription, with a 1 s sweep fallback |
| `watch interface` / `watch route` polled | rtnetlink subscription |
| `resolve dns --server <ip>` refused | a real DNS client answers |
| `explain` inside a frame printed the unnarrowed spelling | it prints `narrowed  get process 1` |
| `--name=value` refused in expression mode | `reduce $acc + @ --initial=10` works |
| `get process` `cpu` was always null | `cpu` is a figure, with `cpu_window` naming the window it is a share over |
| `unmount filesystem /` and the piped form rendered two different labels | both render `ono.mount/1[/]` |
| `get interface lo \| stop interface` refused a piped record | answers an `ActionResult` row |
| five config settings, two of them read | 26 settings, all but three read |
| no themes, no branch in the prompt | `theme.name` (`ono`, `neon`, or your own TOML) and `prompt.vcs` |
| `get config --problems \| select code message` was refused | it projects, because the stream is typed as errors |
| `copy file --recursive --preserve` skipped directory timestamps | a copied tree keeps them |
| `unmount filesystem <not-a-mount-point>` used the seam's wording | the provider's: `nothing is mounted at /tmp/notamount` |

## Still open, by family

Each item says what the binary does today.

### Spatial

The v0.4 headline is deep rather than shallow — the fourteen commands, the six permission
states, tombstones, the map's four renderings and the remote places all behave as
[Spatial Navigation](Spatial-Navigation) describes. Four rough edges:

- **`enter dir <path>` moves the working directory but not the place.** `enter dir /etc;
  trail --compact` still answers `local > SYSTEM`, where the spatial `enter /etc` moves both and
  `enter file /etc/hostname` moves the place as expected. ADR-0142 says both grammars move the
  place; `dir` is the one target where that is not yet true.
- **`map --type <t>` labels its header and root node with a raw spatial id** — `map
  ono:stable:5b2835…  L3  13 nodes` — where the unfiltered `map` from the same place says
  `map COMPUTE`. Cosmetic; the graph itself is correct.
- **`trail --compact` renders some breadcrumbs badly.** A canonical domain is named twice —
  `local > compute > COMPUTE`, once from the path and once as the display name — and a directory
  place emits empty segments: `jump storage:/home; trail --compact` gives
  `local > storage > mounts >  >  >  >  > /home`. Cosmetic; `trail` without `--compact` and
  `look`'s own heading are both correct.
- **`look --changes` answers `unknown` the first time you ask.** That is honest rather than
  broken — there is no earlier observation to compare against — and the second `look` in the same
  session answers properly (`empty (snapshot_comparison)` when nothing moved). Worth knowing
  before you build a one-shot script around it.

### Language

- `wait` is not a builtin (`command not found: wait`).
- `explain` of a `NAME=value cmd` stage, and functions and aliases as completion candidates, are
  left open on the board.

### Data and transforms

- `join` rows are `ono.join/1` (`key`, `left`, `right`), not a flat merge, so `select name` after
  a join is `type.unknown_field`; write `select key left.name`.
- The pipeline's skipped-unknown and skipped-null counters are not surfaced.
- `diff` still reports a spurious `changed` where several objects share a **degenerate
  identity** — two `none`-source filesystems with no uuid, two mounts on the same target. The
  systemic v0.3 problem is gone; this is what is left of it.

### Files

- `explain remove file *.txt` lists the resolved paths (`1. remove file onog/a.txt onog/b.txt`)
  but no count of them.

### Processes and jobs

- `get process --tree` streams the roots with nested `children` (visible through `to json`); at
  the terminal it renders as an ordinary table of the roots, not as a tree.
- The `config.*` settings of the session do not reach a job started with `&`.

### Network

- `trace connection --remote 127.0.0.1` without a selector answers ``nothing to trace: no
  connection answers to ` ` `` — the message is empty where the option should be named.
- `watch socket` polls; there is no `sock_diag` subscription. (`watch interface` and `watch
  route` do subscribe.)

### Storage

- `trace mount` shows `backed-by`, `filesystem` and the processes rooted on the mount. The
  propagation-peer edges have a case behind them but nothing to show on a host whose mounts have
  no peers — do not assume they will appear.

### Remote links

- **Agentless answers two targets**, `process` and `filesystem`. That is the honest current
  extent of the reduced set; everything else is refused by name rather than emptied, which is
  the property that matters, but it is not the whole of what standard commands could serve.
- `watch host` polls the host table; it does not probe reachability.
- `trace link` shows the negotiated providers (`offers -> linux.procfs …`), not the multiplexed
  streams.
- The `EXECUTION CONTEXT` block `explain` prints inside a link is not in the structured
  `ono.execution-plan/1` value.

### KUANG/11 plugins

- **The wasm-component tier does not exist.** `RuntimeKind::WasmComponent` is in the manifest
  vocabulary and is never spawned; `native-process` is the only tier that runs.
- **Ten of the sixteen host API domains of §31.12 are absent** — objects, schemas, commands,
  relations as host calls, views, context, history, network, process, secrets, models — and
  streams, filesystem, state and clock are partial.
- **`ono-model-broker` is designed and not written.** `get assistant`, `get model` and
  `get finding` answer `[]` because nothing is configured to answer, which is honest, but there
  is no inference path yet.
- On-disk plugin state migrations and a binary frame encoding are not built.

### Containers

- `trace container` is thin. A stopped container draws the node alone; the image edge is the one
  relationship it knows. Namespaces, cgroups, mounts, processes and sockets are not joined yet.
- `enter container` is a context frame, not an execution context: later commands still run on
  this machine.
- `watch container` polls the engine listing rather than reading `/events`.

### Packages

- The provider speaks dpkg and apt (`dpkg-query -W -f`, `apt-cache search`, `apt-get`,
  `apt-mark`). On an rpm system the refusal is `E0401` naming `dpkg` and `rpm`; there is no
  rpm/dnf provider. `ono.package/1` has `name`, `version`, `installed`, `provider`,
  `description`.

## Privileged paths are unproven

Every mutation is attempted for real, and the acceptance suite runs as an unprivileged user with
networking disabled. So what is *proven* for these commands is the refusal — one `failed` row,
`changed: false`, `Ono-Sendai-E0302 io.permission_denied` with a `help` that names the
capability or the tool, and exit status 1 — and the request layout is not proven against a
kernel that would accept it:

| Family | Commands whose success path no automated case runs as root |
|---|---|
| accounts | `add/remove/set user`, `add/remove/set group` (shadow-utils, read by exit status) |
| storage | `mount/unmount filesystem`, `set/add/remove/start/stop mount` (mount(2), fstab, mount units) |
| network | `add/remove/set route`, `set/start/stop/add/remove interface`, `stop socket` (rtnetlink, sock_diag) |
| services | `set service --enabled` (systemd over D-Bus, polkit) |
| packages | `add/remove/set package` (`apt-get`, `apt-mark`) |
| processes | `set process --priority` *raising* priority; signalling another user's process |

```text
local://~ > add route 10.99.0.0/24 --gateway 127.0.0.1 --interface lo | select status error | to json
[{"error":{"code":"Ono-Sendai-E0302","help":"NETLINK_ROUTE needs CAP_NET_ADMIN for this; `explain` reports the privilege a command needs before it runs", …},"status":"failed"}]
```

Cases for privileged network writes and root package operations are in the suite; until they run
as root everywhere, run `explain` first, then the command as root, and read the row.

## Behaviour that differs from the contract

The v0.3.0 table had five rows. Four of them are gone.

| Contract says | v0.4.0 does |
|---|---|
| spec §34: a per-row latency budget of 50 ms | the first socket row costs 61 ms on a host with 5 000 sockets, because the provider does not stream |
| ADR-0142: both `enter` grammars move the place | `enter dir <path>` moves the working directory only |

## The good news

None of this is hidden. `help` describes the whole surface, `explain` shows the plan, a refusal
names its capability and its fix, and the project's own board — `docs/STATE.md` in the
repository — lists every item above with the test that will close it. The failing acceptance
case is named in the release notes rather than quietly relaxed, which is the habit worth
trusting. See [Under the Hood](Under-the-Hood) if you want to read along.

---

Back to [Command Index](Command-Index) or [Home](Home).
