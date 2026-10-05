# What Is Not Built Yet

The title is kept because links point at it; the content changes shape with every release. In
v0.2.0 this page listed 114 declared commands that refused to run. Today all 222 run, and this
page is the honest remainder **as of Ono 0.6.2**: what is shallow, what is unproven, what is known
to be wrong, and what is specified and not yet built. Every item was checked against the 0.6.2
binary, and where the project tracks it the issue number is given — `gh issue view <n>` in the
[repository](https://github.com/godspeed-you/ono-sendai/issues) has the evidence.

The release itself is clean by its own measure: 7 299 tests and 258 acceptance cases green,
including case 152, the pathological-sockets budget that shipped red in v0.4 and is now held to
its budget unless the same run shows the machine loaded (#189).

## Closed since this page last changed

| Was | Now |
|---|---|
| the wasm-component plugin tier did not exist | it runs, inside the WebAssembly runtime Ono embeds (ADR-0569); since v0.6.2 a component is compiled once at install by `kuang-compile` |
| ten host API domains were absent | objects, schemas, context, views, streams, network, process and models answer; three services still refuse (below) |
| the model broker was unwritten | `get model` answers from `~/.config/ono/kuang/models.yaml`, and a package granted `model.infer` reaches a model through the broker (ADR-0566) |
| `get package` spoke dpkg/apt only | an RPM provider answers through `dnf`, `yum` or `zypper` (ADR-0422); `get package-source` and `refresh package-source` act on the repositories |
| skipped-unknown counts were not surfaced | a predicate that could not be decided says so: `note: 45 values excluded because the condition could not be decided on them` |
| contributed commands were missing from `get command` | a declared contribution is a registry entry with its package as origin |
| `watch container` polled | it subscribes to the engine's events (`source: subscription`) |
| `look --changes` answered `unknown` only the first time | it answers `unknown` wherever the window was not fully covered — by design since v0.5 (ADR-0775) |
| case 152 shipped red | green (#189) |

## Known defects in 0.6.2

Each of these is wrong behaviour, and none of the other pages presents it as working.

### Time and history

- **`changes --since` with the recorder off answers an unrecorded interval with an empty success**
  — exit 0, `[]` through `to json` — where `temporal.not_recorded` is due. An empty `changes`
  therefore proves nothing unless `get recorder` shows a store that covers the window.
- **The recorder collects one source, `ono.session`.** It retains Ono's own actions, plans and
  coverage markers; process, service and file history are not collected, so `get process --at -2s`
  answers `temporal.not_recorded` with the recorder running, and `changes` has no object changes
  to report.
- **`timeline` draws the same coverage gap several times**, and its footer names the evidence
  source twice (`evidence: ono, ono`). `timeline service <name>` returns events of other subjects
  too.
- **`why event @e…` is not stable over time.** In one session it answered `cause unknown` for a
  retained event; later sessions on the same store refused the same reference with
  `temporal.not_recorded … no source was asked`. Related: three temporal paths turn a failure
  into "no event retained" without saying so (#142), and `why <target>` reports a constant subject
  identity (#148).
- **A second `start recorder` reports the running recorder** where
  `temporal.recorder_already_running` (E1314) is declared.
- `get recorder` cuts the store path at its column width (`…/temporal/ledge`).
- `changes` reads its whole window from the ledger, capping the answer and the work separately
  (#150); the whole-process temporal path grows with the store (#147); the session registers the
  file recovery provider only when its store opens (#144).
- The full-screen timeline has two recorded exclusions: `M` (the map at the event's time) and `C`
  (copy the reference) are not built (ADR-0781).

### Change and recovery

- **Recovering a removal asks for `--accept-newer-state-loss`.** `recover` on a plan that removed a
  file names that very file as newer state it would discard, and `apply` of the recovery plan
  refuses with `recovery.newer_state_conflict` until you accept the loss. With the flag it
  restores the file correctly.
- `get config --profile` reads the profile from the configuration files only; a
  `set config change.profile = …` typed in the session does not show there.
- Planning a restart costs about 0.75 s per target, because every target reads every unit and
  every process again (#140).

### Language and pipelines

- **A function cannot be invoked between two pipeline stages** (#191), a function body containing
  `each { … }` still collects (#192), and a backgrounded `each { … }` is unsupported (#193).
- **Input redirection into a native transform is refused**: `sort < file` and `exec:sort < file`
  both answer `Ono-Sendai-E0001 … a stage whose arguments are expressions cannot be redirected`.
  The `exec:` prefix does not take the stage out of expression mode. `cat < file`,
  `exec:cat < file`, `exec:sort file` and `cat file | sort` work.
- `to json` collects, so a live view cannot be scripted (#214).
- An option whose evaluated value does not fit its declared type is dropped where it should be
  refused (#168).
- `wait` is not a builtin (`command not found: wait`).
- `explain FOO=1 env` treats `FOO=1` as a program (`` `FOO=1` resolves to nothing on PATH``), and
  functions and aliases are not completion candidates (#223).
- `explain leave` says `` `leave` is not a native command`` and `has no target`; `leave` itself
  works.
- `resolve command raw` and `resolve command adapt` answer `command not found`; both words work.
- `get process --tree` streams the roots with nested `children` (visible through `to json`); at the
  terminal it renders as a flat table (#223).
- `join` rows are `ono.join/1` (`key`, `left`, `right`), so `select name` after a join is
  `type.unknown_field`; write `select key left.name`.
- `diff` still reports a spurious change where several objects share a **degenerate identity** —
  `get filesystem | diff (get filesystem) | count` is `2` on a host with two identityless tmpfs
  superblocks (#167).
- The config file's parse diagnostics lack the error name (`Ono-Sendai-E0001 expected the end of
  the statement …`), where every other error line carries it.
- Nothing checks that a command produces the schema it declares (#149).
- Error metadata is never rendered by a production path (#180), and
  `resource.materialization_limit` is declared and never constructed (#183).

### The binary itself

- **`ono --help` leaves out `--agent`** and its family (`--listen`, `--print-host-key`,
  `--host-key`); [Install](Install) and [Remote Links](Remote-Links) document them.
- **A closed pipe can panic the shell.** When the reader has gone before `ono` writes —
  `ono -c help | head -3` on a busy machine — the shell panics with
  `failed printing to stdout: Broken pipe` and exits 101. A closed *stderr* panics it too (#163).
- `ETXTBSY` becomes exit 126 with "found and not executable" (#186).

### Adapters

- `ip -4 route` through the adapter places `-4` after the subcommand, and `ip` refuses it
  (`Error: any valid prefix is expected rather than "-4"`); `raw ip -4 route` works.
- The `git log` adapter's `hash` keeps the newline that separates commits: from the second
  commit on it starts with `\n`.
- The E0911 help after `raw df -h | take 3` suggests `` `raw raw df -h` ``.
- `ss`'s own stderr reaches the terminal unfiltered (#138), and a failing streamed adapter child
  can report exit 0 under load (#158).

See [External Command Adapters](External-Command-Adapters).

### Remote links

- **`get link` and the `linked` line list several targets twice** — `job`, `link`, `host`,
  `host-key`, `client-key`, `package`, `package-source`.
- `trace connection --remote 127.0.0.1` with nothing matching answers
  ``no connection answers to ` ` `` — the option is not named.
- `watch host` polls the host table and does not probe; `trace link` shows the offered
  providers, not the multiplexed streams; the `EXECUTION CONTEXT` `explain` prints inside a link
  is not in the structured `ono.execution-plan/1` (#219).
- `transport_trust` can spell `newly_pinned`, which nothing produces (#200); `--agent --host-key
  <path>` bypasses the identity checks (#201); a refused link can report `remote.unreachable`
  instead of `remote.unauthorized` (#161); `set client-key --allow` takes a comma-separated word
  (#194).

### Plugins

- Three host services answer `provider.unavailable`: `relations.contribute`, `history.append`,
  `secrets.request` (#203).
- A plugin instance reports no CPU figure, and `get plugin`'s `MEMORY` stays `null` (#222).
- A contributed command's declared risk is not enforced (#156).
- `find plugin <word> --source local` found nothing in an `ONO_PLUGIN_SOURCES` directory that
  `--source path:<dir>` searched successfully, and `path:~/…` is not expanded.
- The `native-isolated` tier (seccomp and Landlock around a native package) is not built: a
  native package runs as your user without kernel isolation. See [Plugins](Plugins-KUANG-11).

## Still shallow, by family

### Spatial

The fourteen commands, the permission states, tombstones, the map's renderings and remote places
behave as [Spatial Navigation](Spatial-Navigation) describes. Rough edges:

- **`enter dir <path>` moves the working directory and not the place.** `enter dir /etc;
  trail --compact` answers `local > SYSTEM`.
- **`map --type <t>` labels its header and root with a raw spatial id** —
  `map ono:stable:5b2835170ab375fb99a600fda3d72d1b  L3  13 nodes  partial`. The graph is correct.
- **`trail --compact` renders some breadcrumbs badly**: `enter compute` gives
  `local > compute > COMPUTE`, and `jump storage:/home` gives
  `local > storage > mounts >  >  >  >  > /home`.
- The horizon is one synchronous `look`, and `spatial.reduced_motion` disables nothing (#210).
  Further gaps are tracked in #205–#213 and #216, and contributed places in #224 and #129.

### Processes and network

- `get socket | take 1` does not stream its first row: the provider reads the whole `sock_diag`
  dump first, so on a host with thousands of sockets `take 1` costs what the full listing costs.
- `watch socket` polls (`source: poll`); there is no `sock_diag` subscription. `watch interface`
  and `watch route` do subscribe.
- The `config.*` settings of a session do not reach a job started with `&`.

### Containers and packages

- `trace container` knows the image edge; namespaces, cgroups, mounts, processes and sockets are
  not joined yet. `enter container` is a context frame, and later commands still run on this
  machine (#221).
- Package mutations have no root acceptance case (#221).

### Privileged paths are unproven

Every mutation is attempted for real, and the acceptance suite runs as an unprivileged user with
networking disabled. What is *proven* for these commands is the refusal — one `failed` row,
`changed: false`, `Ono-Sendai-E0302 io.permission_denied` with a help that names the capability,
exit status 1 — and not the success path against a kernel that would accept it:

| Family | Commands whose success path no automated case runs as root |
|---|---|
| accounts | `add/remove/set user`, `add/remove/set group` (#220) |
| storage | `mount/unmount filesystem`, `set/add/remove/start/stop mount` |
| network | `add/remove/set route`, `set/start/stop/add/remove interface`, `stop socket` |
| services | `set service --enabled` |
| packages | `add/remove/set package` (#221) |
| processes | `set process --priority` *raising* priority; signalling another user's process |

Run `explain` first, then the command as root, and read the row.

## Specified, not built

The specifications for the next four tranches are written and checksummed in the repository's
`docs/specs/`, and nothing of them ships in 0.6.2:

| Spec | Subject | Tracked in |
|---|---|---|
| v0.7 | presentation consolidation and a rich TTY renderer | #225–#239 |
| v0.8 | the Deck: a bounded workspace of composed views | #240–#253 |
| v0.9 | live-view integration for long-running work | #254–#265 |
| v0.10 | native AI assistance — `ask assistant`, model connection, the ChangePlan bridge | #266–#279 |

Until v0.10, `get assistant` and `get finding` are typed and empty, and `ask assistant` refuses
by name.

## The good news

None of this is hidden. `help` describes the whole surface, `explain` shows the plan, a refusal
names itself and its fix, and the project's own board — the issues above and `docs/STATE.md` in
the repository — lists every item with the test that will close it. See
[Under the Hood](Under-the-Hood) if you want to read along.

---

Back to [Command Index](Command-Index) or [Home](Home).
