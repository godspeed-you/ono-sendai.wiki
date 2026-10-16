# What Is Not Built Yet

The title is kept because links point at it; the content changes shape with every release. In
v0.2.0 this page listed 114 declared commands that refused to run. Today all 222 run, and this
page is the honest remainder **as of Ono 0.6.3**: what is shallow, what is unproven, what is known
to be wrong, and what is specified and not yet built. The items were checked against the 0.6.3
release binary in a scratch environment, except where an item says otherwise, and where the
project tracks one the issue number is given — `gh issue view <n>` in the
[repository](https://github.com/godspeed-you/ono-sendai/issues) has the evidence.

The release itself is clean by its own measure: 7 569 tests and 274 acceptance cases green,
including case 152, the pathological-sockets budget that shipped red in v0.4 and is now held to
its budget unless the same run shows the machine loaded (#189).

## Closed since this page last changed

v0.6.3 closed these:

| Was | Now |
|---|---|
| a function could not stand between two pipeline stages (#191), a body of `each { … }` collected (#192), and `each { … } &` did not run (#193) | a call after a stage streams through its body, and a backgrounded block, call or program is a job with its own evaluator ([Scripting](Scripting), [Processes](Processes#jobs)) |
| `to json` collected, so a live view could not be scripted (#214) | `to jsonl` writes one line per value as it arrives ([Live Watching](Live-Watching)) |
| `measure` held every value for its median (#174) | it keeps constant state; `--median` and `--percentiles` ask for the distribution |
| an evaluated option that did not fit its type was dropped (#168) | it is refused with `type.mismatch`, naming the parameter |
| error metadata reached no screen (#180) | a refusal prints its deciding fields between message and help |
| `resource.materialization_limit` was never raised (#183) | a budget of zero raises it before the stage reads |
| a closed stderr could panic the shell (#163) | it cannot; a closed *stdout* still panics the text builtins (#282, below) |
| `explain FOO=1 env` read `FOO=1` as a program, functions and aliases did not complete, and `get process --tree` rendered as a flat table (#223) | the assignment shows under `environment`, functions and aliases complete with their signature, and the tree is drawn |
| `explain` could not hand its plan to a pipeline (#173), and global acquisition was invisible (#177) | a delimited subject makes `explain` a producer of `ono.execution-plan/1`, and `acquisition  global, moderate` is printed |
| there was no completion without a terminal (#176), and a cut-short listing looked complete (#178) | `ono --complete` answers `ono.completion/1`, and a truncated listing ends with `…` |
| nothing checked that a command produces the schema it declares (#149) | a generated conformance suite runs the command examples and validates every value |
| `history.result_cache` duplicated `limits.history_bytes_total` (#175) | it is a retired name for it |

## Known defects in 0.6.3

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

### Files

- **`remove file link/ --recursive` on a symbolic link to a directory empties the link's target**
  and then reports `failed`. Recorded on the project's board after the release, on the
  development line, and not re-run here against 0.6.3, because it destroys data: remove the link
  itself, without the trailing slash and without `--recursive`.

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

- **The collecting serializers wait forever on an endless stream.** `to json`, `to yaml`,
  `to csv`, `to text` and `from json` neither refuse an unbounded upstream nor end, and their memory
  grows (#283). `tail file` follows by default, so `tail file x | to json` and even
  `tail file x --lines 5 | take 5` on a two-line file never finish; add `--follow false`, or use
  `to jsonl`.
- **Nothing reads JSON Lines back as a stream**: `from jsonl` does not exist (#288).
- **Input redirection into a native transform is refused**: `sort < file` and `exec:sort < file`
  both answer `Ono-Sendai-E0001 … a stage whose arguments are expressions cannot be redirected`.
  The `exec:` prefix does not take the stage out of expression mode. `cat < file`,
  `exec:cat < file`, `exec:sort file` and `cat file | sort` work.
- `wait` is not a builtin (`command not found: wait`).
- Unary minus on `null` answers differently in the session and in a stage: `let r = (- null)` is
  E0201, `each (- null)` is `null` (#284). An option written once as a word and once as an
  expression keeps only the expression: `--x a --x (b)` is `b` (#285).
- `explain` prints `streaming no` beside `execution streaming` for the aggregates (`count`,
  `measure`) (#287), and its option-dependent execution classes are resolved only in the first
  pipeline of a `&&`/`||` chain (#298).
- `help` prints text and produces no `ono.help-page/1` value (#289), and seven
  `enter <target>` commands that declare `ono.context/1` produce no value in a pipeline (#290).
- `explain leave` says `` `leave` is not a native command`` and `has no target`; `leave` itself
  works.
- `resolve command raw` and `resolve command adapt` answer `command not found`; both words work.
- `join` rows are `ono.join/1` (`key`, `left`, `right`), so `select name` after a join is
  `type.unknown_field`; write `select key left.name`.
- `diff` still reports a spurious change where several objects share a **degenerate identity** —
  `get filesystem | diff (get filesystem) | count` is `2` on a host with two identityless tmpfs
  superblocks (#167).
- The config file's parse diagnostics lack the error name
  (``Ono-Sendai-E0001 expected a command, found `}` …``), where every other error line carries it.
- The command conformance suite proves less than its count: 52 of its 111 cases may produce
  nothing and then validate no schema (#299), and no `privilege: conditional` command —
  `get file`, `get socket`, `get container` — is run at all (#295).
- The E1103 help in the generated errors reference also names "requires finite input", which is
  E0801's case; the shell raises E1103 only for a zero budget.

### Jobs

- **`cd <dir> &` on its own runs in the foreground** and moves the shell, and no job is made. The
  refusal of ADR-0955 holds for `cd` inside a backgrounded function or block.
- **A bare `fg` can miss an evaluator job**: after `my_function &`, `fg` answers
  `there are no jobs` while `jobs` lists it. `fg %N` collects it.
- **`bg %N` on a native job** answers `resolve.target_not_found … there is no job %1`, although
  `jobs` lists the job.
- **Ctrl-Z does nothing to a native job brought forward with `fg %N`**; Ctrl-C ends it. A program
  fed by a native stream does stop (ADR-0956).
- `fg` on a still-running plain native job (`get process | where cpu > 1 &`) loses or truncates
  its output and reports 0 (#301); a job's relative paths follow a later `cd` in the foreground
  (#302); and leaving the shell leaves a job's child running when it ignores SIGTERM (#303). Fixes
  for these three are on the development line, after 0.6.3.
- A job starts its own instance of a loaded plugin and kills it without a graceful unload (#304),
  and the `config.*` settings of the session do not reach it: a job's table ignores
  `render.table.max_rows`.
- A live view holds every per-item failure until it closes, unbounded and unseen (#305).

### The binary itself

- **`ono --help` leaves out `--agent`** and its family (`--listen`, `--print-host-key`,
  `--host-key`); [Install](Install) and [Remote Links](Remote-Links) document them.
- **A closed stdout can panic the builtins that print text.** When the reader has gone before
  `help` writes — `ono -c 'help' | head -c0` — the shell panics with
  `failed printing to stdout: Broken pipe` and exits 101 (#282). Native pipelines end with 141
  instead, and a closed stderr no longer panics anything.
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
- The bootstrap catalog compiled into 0.6.3 still names the Kubernetes provider's v0.2.0;
  v0.2.3 is current.
- `install plugin ./pkg` at the prompt records its source as the relative `path:./pkg`, so a later
  reinstall from another directory resolves differently (recorded on the board after the release;
  not re-run here, because it installs a plugin).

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
`docs/specs/`, and nothing of them ships in 0.6.3:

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
