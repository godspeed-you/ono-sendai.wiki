# What Is Not Built Yet

The title is kept because links point at it; the content has changed shape. In v0.2.0 this page
listed 114 declared commands that refused to run. On the `implementation` branch after the
2026-08-27 run, **every one of the 170 declared commands runs** — `get command | count` is 170,
`get command | where phase == "planned" | count` is 0, and any spelling you try answers with a
real behaviour: a result, a structured usage error, a not-found, or a `failed` row of an
`ono.action-result/1` stream with exit status 1. What remains is **depth and proof**, not
existence, and that is what this page maps now. Every claim below was run against the binary.
A build from the branch answers `ono --version` with `ono 0.3.0`; the `v0.3.0` tag is the
user's to set when the branch is promoted.

The per-command view is in the [Command Index](Command-Index). The project's own list is
`docs/STATE.md` → *Next up* in the repository; this page is the user-facing reading of it.

## What changed since v0.2.0

The run added 329 outcome tests, one family at a time, each asserting the behaviour the contract
promises rather than the mere presence of a command: files (read/write/copy/move/remove/set/
tail/watch/trace/enter, globs for native selectors), the language (pipeline capture, callable
functions, `alias`, `now()`, timestamp literals, prefix assignment, `each { }` blocks, keyless
`sort`, `kill %N`), `tail`/`join`/`diff`, stacked records on narrow terminals, field completion
after `where`, `enter` and implicit selectors for every object target, `watch`/`trace` for every
target, `set service` and the journal, DNS, port probes and the network mutations, `inspect
process`, `get job`, `set process`, `send signal`, `--tree`, `get config`/`set config`/`resolve
command`, devices and the mount verbs, sessions and account mutations, links and hosts as
objects, the whole KUANG/11 lifecycle, containers and packages. `scripts/release-check.sh` is
green and the containerised acceptance suite passes 67 of 67 cases. The decisions are
ADR-0068 … ADR-0117 in `docs/decisions/`. A follow-up (`implementation` at cc6f4ce,
ADR-0118 … ADR-0120) fixed four defects the first verification pass of this wiki reported —
piped forms of shell-answered commands, `get env` after `set env`, `watch` over an empty
listing, `let` inside a block — and the `--follow-symlinks` walk; those are marked below.

## Language: the old table is empty

Every row of the v0.2.0 "language gaps" table now works. Verified:

```text
local://~ > let n = get process | count; echo $n
379
local://~ > echo $(printf hello)
hello
local://~ > fn twice(n: Int = 1) { ($n * 2) }; twice 4 | to json
[8]
local://~ > alias ll = get dir --all; explain ll
  `ll` is an alias for `get dir --all` — step 3 of the resolution order; explaining the expansion
local://~ > echo (now())
2026-08-27T16:38:18.146453403Z
local://~ > get file /etc/hostname | where modified < 2026-01-01T00:00:00Z | count
VALUE
0
local://~ > FOO=bar printenv FOO
bar
local://~ > echo "[1,2,3]" | from json | each { @ * 2 } | to json
[2,4,6]
local://~ > let i = 1; let i = $i + 1; echo $i
2
local://~ > echo "[3,1,2]" | from json | sort | to json
[1,2,3]
local://~ > sleep 5 &; kill %1; get job | select id state | to json
[{"id":1,"state":"done"}]
```

Two syntax details worth knowing, because the old page guessed them wrong: a function's
parameters need parentheses (`fn greet(name) { … }`), and `now()` is an expression, not a
command — `now()` alone at the prompt is a parse error, `echo (now())` and
`where modified > now() - 7d` are the spellings.

One scoping rule worth knowing (ADR-0119, fixed after the first verification pass): `let`
inside a block **rebinds** an enclosing binding of the same name, and a name *first* bound
inside a block stays local to it. Verified:

```text
local://~ > let i = 0; while $i < 3 { echo $i; let i = $i + 1 }; echo "end $i"
0
1
2
end 3
local://~ > if true { let inner = 5 }; echo "[$inner]"
[]
```

Still open on the language side (recorded on the board, not verified here beyond the parse
error): `--name=value` in expression mode — `reduce $acc + @ --initial=10` is
`E0001 expected a value, found '='`; write `--initial 10`. `wait` is not a builtin
(`command not found: wait`). `explain` of a `NAME=value cmd` stage, and functions and aliases
as completion candidates, are listed as left open.

## Depth gaps, by family

Each item says what the binary does today. "Board" means the item is on `docs/STATE.md` →
*Next up* and was not independently re-verified here.

### Data and transforms

- **`diff` of two identical provider snapshots reports `changed`.** `get user root | diff
  (get user root) | select change | to json` answers `[{"change":"changed"}]`, and the same
  for `group`, `file`, `mount` and `service` records — while the identical values captured
  once, `let u = get user root; $u | diff $u`, answer `[]`, and synthetic records behave. So
  `help diff`'s own "Unchanged objects produce no row" holds for values, not for two fresh
  provider reads. Treat `added`/`removed` as reliable and `changed` as noisy until this is fixed.
- **A field *of* an error is not navigable.** `stop process 4000000 | select error.code`
  projects the whole `ono.error/1` under `code` rather than the string; `select error` works.
- `join` rows are `ono.join/1` (`key`, `left`, `right`), not a flat merge, so `select name`
  after a join is `type.unknown_field`; write `select key left.name`.
- JSON object keys come out alphabetically, not in schema order (board; visible in every
  `to json` on this page).
- `to bytes --field body` refuses a record (`a map has no raw byte form`) although `--field`
  names the one bytes field; the adapted-`curl`-to-file recipe waits on it (board, reproduced).
- The pipeline's skipped-unknown and skipped-null counters are not surfaced (board).

### Files

- `tail file` and `watch file` **poll** every 100 ms rather than subscribing through inotify —
  every event says `source: poll`; a change is seen at the next poll, not before.
- `read file` of a file larger than the pipeline's chunk size streams several `bytes` values
  instead of one (board).
- `explain remove file *.txt` lists the resolved paths (`1. remove file a.txt b.txt c.txt`) but
  no count of them (board).
- `copy file --recursive --preserve` skips timestamps on directories (board).
- `find file --follow-symlinks` lists a directory under *every* symlink that reaches it and
  cuts only a true cycle — a directory that is its own ancestor on the walk path (ADR-0120,
  fixed after the first verification pass; verified with two links to one directory, both
  listed, and a `loop -> ..` link listed once with nothing beneath it).

### Processes and jobs

- `get process --tree` streams the roots with nested `children` (visible through `to json`);
  at the terminal it renders as an ordinary table of the roots, not as a tree.
- `explain get process` inside `enter process 1` prints the unnarrowed spelling
  (`1. get process`) although the frame narrows the run (verified).
- Backgrounding a native pipeline (`get process | count &`) works and is a job; the
  `config.*` settings of the session do not reach a job started with `&` (board).

### Identity and environment

- `get env` answers from the session's live environment: a variable set with `set env`
  shows up with `source: shell` (`inherited` for what the shell started with), and `remove env`
  withdraws it (fixed after the first verification pass; verified with
  `set env FOO = bar; get env FOO | to json` →
  `[{"exported":true,"name":"FOO","source":"shell","value":"bar"}]`).
- `add`/`remove`/`set user|group` run the shadow-utils tools by exit status. Only the
  unprivileged refusal is proven (see below).

### Network

- `resolve dns --server <ip>` is refused as `E0402 provider.unsupported`: the system resolver
  answers only from `resolv.conf` and NSS; a DNS client is not built.
- `watch interface` and `watch route` poll (`source: poll`); no rtnetlink subscription yet.
  Neither takes `--every` — nor do `watch mount|user|group|file|container`; `watch
  process|socket|service|host` do.
- `trace connection --remote 127.0.0.1` without a selector answers `nothing to trace: no
  connection answers to `` ` — the message is empty where the option should be named.
- `get interface lo | stop interface` (and `get device … | mount filesystem`) refuse a piped
  record with "`stop interface` writes bytes or text, and a record is neither": the contract
  declares `null` input for these, but the wording is about the wrong thing.

### Services and logs

- `get journal`, `get log` and `tail journal` are typed views over the `journalctl --output=json`
  adapter (`inspect` shows the provenance); with no journald they answer `E0401` with a reason.
- `set service --enabled` reaches systemd over D-Bus and is refused by polkit for an ordinary
  user (`E0302`, the row's `help` says so); the success path is unproven (below).

### Storage

- `trace mount` has no propagation-peer edges yet (board); it shows `backed-by`, `filesystem`
  and the processes rooted on the mount.
- **Two labels for the same object.** `unmount filesystem /` renders its target as
  `ono.mount/1[/] /dev/sda2`; `get mount / | unmount filesystem` renders `ono.mount/1[/]`
  (verified) — ADR-0116 names the rule that should unify them.
- `unmount filesystem /tmp/somedir` for a directory that is no mount point answers `E0301` with
  the seam's "no filesystem answers" wording instead of the provider's "nothing is mounted
  at …" (board; cosmetic).

### Remote links

- **`--agentless` is recorded, not served.** `link host x --agentless` sets `mode: agentless`
  and the summary line says *agentless requested — served by the agent until the fallback
  exists*; the far side still needs `ono`. The reduced provider set of spec §21.3 is not built.
- **Piped forms (ADR-0118, fixed after the first verification pass).** `get link | remove
  link`, `… | detach link`, `… | set link --transport local` and `… | rename link <new>` answer
  one `ono.action-result/1` row per piped link; `get plugin | verify plugin` and `… | load
  plugin` act per package. Commands that declare `input: null` — `connect host`, `link host`,
  `test host`, `add link`, `install plugin`, `grant capability` — refuse a piped record with
  `E0201 `connect host` takes nothing from the pipe: name the host — `connect host <name>``
  before anything to their left runs. `get assistant | ask assistant "x"` keeps the head form's
  `E0102 no loaded assistant answers` because no assistant runtime exists to receive the
  context. The old "declared but this build implements nothing" message is gone from every
  spelling tried.
- `watch host` polls the host table; it does not probe reachability (board). `trace link`
  shows the negotiated providers (`offers -> linux.procfs …`), not the multiplexed streams.
- The `EXECUTION CONTEXT` block `explain` prints inside a link is not in the structured
  `ono.execution-plan/1` value (board).
- The acceptance case for a live link over a pipe pair (`049`) has raced the hangup at `exit`
  under heavy machine load (board).

### KUANG/11 plugins

- **A loaded package's commands are callable but not registered.** `echo:clock` runs after
  `load plugin dev.example.echo --grant clock.read`, but `help echo:clock` is
  `E0101 … is not a command, verb, target or topic` and `get command` does not list the
  contribution (spec §31.64 registry integration is on the board).
- `always` grants and leases are not persisted; `grant capability` has no `--scope`/`--duration`
  yet (board). Grants last the session.
- `get plugin` reports `memory: null` and no cpu figures; `verify plugin` reports `integrity:
  unknown` and `signature: absent` — there is no signing.
- The wasm-component tier, the objects/streams/views/models host domains, on-disk state
  migrations and a binary frame encoding are the Phase I remainder (board).

### Containers

- `get container` lists every container the engine knows, running or not. A `watch` over an
  empty listing — `watch container | take 1` with an engine and no containers, `watch host …`
  with no hosts — begins with one `snapshot` event whose object is `null`
  (`{"container":null,"kind":"snapshot","source":"poll", …}`), so `take 1` returns (fixed after
  the first verification pass; it used to wait forever).
- `trace container` knows one edge — `image` — and needs a container to trace; `get image | take
  1 | trace container` prints the image node alone. Namespaces, cgroups, mounts, processes and
  sockets are not joined yet.
- `enter container` is a context frame, not an execution context: later commands still run on
  this machine.
- `watch container` polls the engine listing rather than reading `/events`.

### Packages

- The provider speaks dpkg and apt (`dpkg-query -W -f`, `apt-cache search`, `apt-get`,
  `apt-mark`). On an rpm system the refusal is `E0401` naming `dpkg` and `rpm`; there is no
  rpm/dnf provider. `ono.package/1` has `name`, `version`, `installed`, `provider`,
  `description` — no `summary`.

### Configuration

- Five settings are declared. `render.table.max_rows` and `safety.confirm.bulk_threshold` are
  read; `prompt.path`, `history.result_cache` and `safety.confirm.remote_destructive` are
  recorded and their `description` says "Recorded; … not yet". Anything else is `E0202 there
  is no setting`.
- `get config --problems` returns the load diagnostics as rows, but the stream is typed as
  `ono.config-setting/1`, so `select code message` on it is refused.

## Privileged paths are unproven

Every mutation is attempted for real, and the acceptance suite runs as an unprivileged user
with networking disabled. So what is *proven* for these commands is the refusal — one `failed`
row, `changed: false`, `Ono-Sendai-E0302 io.permission_denied` with a `help` that names the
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

The board lists a `CAP_NET_ADMIN` case and a root package case as the next steps. Until then,
run `explain` first, then the command as root, and read the row.

## Behaviour that differs from the contract

The four rows of the v0.2.0 table are gone: a `failed` row now exits 1, narrow terminals stack
records, completion offers schema fields after `where`, and globs resolve before a command
acts — all verified. What still differs:

| Contract says | The branch does |
|---|---|
| `diff`: "Unchanged objects produce no row" | two fresh provider snapshots of the same object are reported `changed` |
| a dotted path reads a field of the value | `select error.code` on a failed row yields the whole error |
| `--agentless`: "Use the agentless mode of spec §21.3" | the mode is recorded; the agent answers |
| spec §31.64: contributions enter the registry | a loaded package's commands are absent from `get command` and `help` |
| §33.5 field order | JSON keys are alphabetical |

## The good news

None of this is hidden. `help` describes the whole surface, `explain` shows the plan, a refusal
names its capability and its fix, and the project's own board — `docs/STATE.md` in the
repository — lists every item above with the test that will close it. See
[Under the Hood](Under-the-Hood) if you want to read along.

---

Back to [Command Index](Command-Index) or [Home](Home).
