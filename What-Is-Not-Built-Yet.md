# What Is Not Built Yet

The title is kept because links point at it; the content changes shape with every release. In
v0.2.0 this page listed 114 declared commands that refused to run. Today all 229 run, and this
page is the honest remainder **as of Ono 0.8.0**: what is shallow, what is unproven, what is known
to be wrong, and what is specified and not yet built. Where a read-only command shows an item, it
was re-checked against the 0.8.0 release binary in a scratch environment; the others are open
issues, or open entries of `docs/STATE.md` at v0.8.0 and limits the release notes state, which no
release since has recorded as fixed. Where the project tracks one the issue number is given —
`gh issue view <n>` in the [repository](https://github.com/godspeed-you/ono-sendai/issues) has
the evidence.

The release itself is clean by its own measure: the v0.8.0 release check ran 9,014 tests and the
404 acceptance cases of the full profile green, CI ran the core profile's 30 cases against the
static core build green, and the relative performance gate held all 12 of its rows against v0.7.1
([Under the Hood](Under-the-Hood)).

## Closed since this page last changed

Six releases closed these, v0.6.4 to v0.8.0:

| Was | Now |
|---|---|
| `fg` on a running native job lost its output (#301), a job's relative paths followed a later `cd` (#302), and a job's child that ignored SIGTERM outlived the shell (#303) | every backgrounded line is a job with its own evaluator, a job keeps the directory it started in, and every job ends with the shell, SIGTERM then SIGKILL ([Processes](Processes#jobs)) |
| a job started its own instance of a loaded plugin and killed it without an unload (#304) | a job runs packages in the session's instance, and every unload is in the trail |
| `trace container` knew only the image edge (#221) | it reaches the container's processes, cgroup, namespaces and mounts; `enter container` as an execution context is rejected for good (ADR-0114, ADR-0968): it narrows what later commands ask for and enters no namespace |
| the account tools (#220) and package mutations (#221) had no root case | acceptance cases 130 and 131 run the account mutations and a package hold as root |
| the spatial gaps of #205–#213, #216, #224 and #129 | `find place` answers canonical spaces, boundaries are marked, the map searches beyond its frame and clusters what it left out, the horizon waits 150 ms for a slow provider, the link map probes latency and draws a second hop, and contributed places keep their pins and scopes ([Spatial Navigation](Spatial-Navigation), [The Map](The-Map)) |
| seven `enter <target>` commands produced no value (#290) | `enter` yields the frame it pushed |
| `get filesystem` called two tmpfs superblocks one filesystem (#167) | one filesystem per superblock; `diff` over filesystems still misfires (below) |
| `ETXTBSY` became exit 126 with "found and not executable" (#186) | a script a writer still holds is `Ono-Sendai-E0305 io.busy`, naming the file |
| `ss`'s stderr reached the terminal (#138), and a failing streamed adapter child could report 0 under load (#158) | an adapter holds back the stderr lines it declares, and the child's status stands |
| a contributed command's declared risk was decoration (#156) | a mutating command declares a risk at least as high as its capabilities, and a destructive one needs `--confirm` everywhere ([Plugins](Plugins-KUANG-11)) |
| three host services answered `provider.unavailable` (#203), and a plugin instance reported no memory or CPU (#222) | `relations.contribute` and `history.append` serve, `get plugin` measures `memory`, `cpu_time` and `jobs`; two remainders are below |
| temporal failures read as "no event retained" (#142), `why <target>` reported a constant identity (#148) | a failed lookup names what happened, and `why` explains the target it is given |
| `changes` read its whole window (#150), the store's open cost grew with it (#147), and the file recovery provider appeared only once its store opened (#144) | a window over 50,000 events is refused with `Ono-Sendai-E1101`, a store opens at the same cost whatever it holds, and a recovery store that cannot open is named in the coverage matrix |
| planning a restart cost about 0.75 s per target (#140) | one plan is one observation of the machine: 50 targets plan in 1.6–3.3 s (debug build, a fixture service manager) |
| `watch host` polled the table, `trace link` showed providers, and `explain` inside a link left its context out of the plan value (#219) | `watch host` reports reachability through the held link, `trace link` draws the streams, and the execution context is in `ono.execution-plan/1` ([Remote Links](Remote-Links)) |
| `transport_trust` could spell `newly_pinned` (#200), `--agent --host-key` bypassed the identity checks (#201), a refused link read `remote.unreachable` (#161), and `--allow` took a comma-separated word (#194) | all four are fixed in v0.6.6; `--allow` is repeatable |
| `ono --help` left out `--agent` | it lists `--agent`, `--listen` and `--link` |
| a configuration file's parse error lacked the error name, and the E1103 reference also named E0801's case | since v0.7 every error reads `ono: error: <code> <name> <message>`; the reference sends an unbounded upstream to E0801 |
| `ono -c 'help' \| head -c0` panicked with exit 101 | it ends with status 0; #282 stays open for the plugin loader's messages |

## Known defects in 0.8.0

Each of these is wrong behaviour, and none of the other pages presents it as working.

### Time and history

- **`changes --since` with the recorder off answers an unrecorded interval with an empty success**
  — exit 0, `[]` through `to json` — where `temporal.not_recorded` is due. An empty `changes`
  therefore proves nothing unless `get recorder` shows a store that covers the window.
- **The recorder collects one source, `ono.session`.** `get recorder` says so on its `sources`
  line. It retains Ono's own actions, plans and coverage markers; process, service and file
  history are not collected, so `get process --at -2s` answers `temporal.not_recorded` with the
  recorder running, and `changes` has no object changes to report.
- **`timeline` draws the same coverage gap several times**, and its footer names the evidence
  source twice (`evidence: ono, ono`). `timeline service <name>` returns events of other subjects
  too.
- **`why event @e…` is not stable over time.** In one session it answered `cause unknown` for a
  retained event; later sessions on the same store refused the same reference with
  `temporal.not_recorded … no source was asked`.
- **A second `start recorder` reports the running recorder** where
  `temporal.recorder_already_running` (E1314) is declared, and `help start recorder` describes the
  refusal.
- **Historical reconstruction reads to now.** A historical `look`, `near`, `enter`, `map` or `why`
  reads from the nearest trusted checkpoint to the present, and without one the scope's whole
  history; `find place` at a past coordinate reads up to retention (ADR-1067).
- **What the whole-file check of the store reaches**: a store written only by shells that end
  within 30 s is never checked, damage done to a cleanly closed store after its check is found
  only after seven days, and no command runs the check on request (ADR-1125).
- `get recorder` cuts the store path at its column width (`…/temporal/ledge`).
- The full-screen timeline has two recorded exclusions: `M` (the map at the event's time) and `C`
  (copy the reference) are not built (ADR-0781).

### Files

- **`remove file link/ --recursive` on a symbolic link to a directory empties the link's target**
  and then reports `failed`. Recorded on the project's board and not re-run here, because it
  destroys data: remove the link itself, without the trailing slash and without `--recursive`.
- `read file` reads a FIFO, bounded (ADR-1425); over a link it is refused.

### Change and recovery

- **Recovering a removal asks for `--accept-newer-state-loss`.** `recover` on a plan that removed a
  file names that very file as newer state it would discard, and `apply` of the recovery plan
  refuses with `recovery.newer_state_conflict` until you accept the loss. With the flag it
  restores the file correctly.
- **`--protection require` refuses every package plan** with `Ono-Sendai-E1807
  recovery.coverage_insufficient`, naming the uncovered domains: no first-party provider maps a
  package's files to a persistence domain. `set package <name> --latest` resolves the newest
  version at apply time, outside the plan's seal (ADR-1084).
- `get config --profile` reads the profile from the configuration files only; a
  `set config change.profile = …` typed in the session does not show there.

### Language and pipelines

- **The collecting serializers wait forever on an endless stream.** `to json`, `to yaml`,
  `to csv`, `to text` and `from json` neither refuse an unbounded upstream nor end, and their memory
  grows (#283). `tail file` follows by default, so `tail file x | to json` and even
  `tail file x --lines 5 | take 5` on a two-line file never finish; add `--follow false`, or use
  `to jsonl`.
- **Nothing reads JSON Lines back as a stream**: `from jsonl` does not exist (#288).
- **Input redirection into a native transform is refused**: `sort < file` answers
  `Ono-Sendai-E0001 parse.syntax a stage whose arguments are expressions cannot be redirected`,
  and `exec:sort < file` the same; `explain "sort < file"` meanwhile reads `file` as a sort field.
  `cat < file`, `exec:cat < file`, `exec:sort file` and `cat file | sort` work.
- **`watch process > file` is not refused**: it runs silently and writes no file.
- `wait` is not a builtin (`command not found: wait`).
- Unary minus on `null` answers differently in the session and in a stage: `let r = (- null)` is
  E0201, `each (- null)` is `null` (#284). An option written once as a word and once as an
  expression keeps only the expression: `--x a --x (b)` is `b` (#285).
- `explain` prints `streaming no` beside `execution streaming` for the aggregates (`count`,
  `measure`) (#287), and its option-dependent execution classes are resolved only in the first
  pipeline of a `&&`/`||` chain (#298).
- `help` prints text and produces no `ono.help-page/1` value (#289).
- `explain leave` says `` `leave` is not a native command`` and `has no target`; `leave` itself
  works.
- `resolve command raw` and `resolve command adapt` answer `command not found`; both words work.
- `join` rows are `ono.join/1` (`key`, `left`, `right`), so `select name` after a join is
  `type.unknown_field`; write `select key left.name`.
- `diff` reports spurious changes where several objects share a **degenerate identity**: on a host
  with several filesystems that have no uuid, `get filesystem | diff (get filesystem) | count` is
  above 0 (10 on the machine this page was checked on), each a pair of different tmpfs or `none`
  filesystems matched to each other.
- The command conformance suite proves less than its count: 52 of its 111 cases may produce
  nothing and then validate no schema (#299).

### Jobs

- **`cd <dir> &` on its own runs in the foreground** and moves the shell, and no job is made. The
  refusal of ADR-0955 holds for `cd` inside a backgrounded function or block.
- **A bare `fg` can miss an evaluator job**: after `my_function &`, `fg` answers
  `there are no jobs` while `jobs` lists it. `fg %N` collects it.
- **`bg %N` on a native job** answers `resolve.target_not_found … there is no job %1`, although
  `jobs` lists the job.
- **Ctrl-Z does nothing to a native job brought forward with `fg %N`**; Ctrl-C ends it. A program
  fed by a native stream does stop (ADR-0956).
- A live view holds every per-item failure until it closes, unbounded and unseen (#305).
- A late chunk of a background job's output is shown under the next command, as that command's
  text; its header and values are not affected.

### The binary itself

- **`ono --help` leaves out `--print-host-key` and `--host-key`**, the agent's identity flags;
  [Install](Install) and [Remote Links](Remote-Links) document them.
- #282 is open: four messages the plugin loader prints still go through a writer that panics when
  nobody reads standard output (`crates/ono-cli/src/plugins.rs`).
- The interactive shell passes two descriptors of its own — a pipe and a second one on the
  terminal — to every program it starts, besides 0–2.
- Error texts still carry specification references (`(spec §6.4)`, `ADR-1192`).

### The terminal and the Deck

v0.7's rich terminal and v0.8's [Deck](The-Deck) state these limits in their release notes:

- **The Deck's value is not yet confirmed by sustained use.** One person has evaluated it, in
  10–15 minutes; the sustained period of real work the specification asks for is deferred by
  the owner to their rollout after v0.10.0 (ADR-1467, #253), and the Deck stays opt-in until it
  exists.
- **The Deck does not come back after F10 in the same session**: `ono deck` starts a new one.
- **`i` in the Deck inserts `@N`, a row of the current result only**: after one more command the
  inserted reference names a row of the new result or fails.
- **Under `LANG=C` the Deck still writes `·` and `›`** in its own lines; borders and rules turn
  to ASCII.
- **The core build has no Deck**, and says so.
- **A paste and its Enter written in one write wait for a second Enter** (ADR-1344) — tmux's
  `paste-buffer -p \; send-keys Enter` in one command, or an editor that sends the bracketed paste
  and `\r` as one string. A paste followed by Enter in a separate write runs.
- **Completion does not continue inside a double-quoted string that holds `\` or `$`**
  (ADR-1346), so Tab stops descending into a directory whose name holds `"` or `\`.
- **Completion offers file paths for a service selector** (DF-8).
- **The git-log adapter prefixes every hash but the first with a newline** (DF-11).
- **The plan view's `unknown` impact row names no target**: five boundaries of one directory
  read alike.
- **Text of East-Asian ambiguous width counts one cell**, so on a CJK-locale terminal that draws
  it two cells wide a long name can still wrap.
- **Completion inside a link frame asks no remote provider** (ADR-1230): it offers no value of
  this machine and says so.

### Adapters

- `ip -4 route` through the adapter places `-4` after the subcommand, and `ip` refuses it
  (`Error: any valid prefix is expected rather than "-4"`); `raw ip -4 route` works.
- The E0911 help after `raw df -h | take 3` suggests `` `raw raw df -h` ``.

See [External Command Adapters](External-Command-Adapters).

### Remote links

- **Agent-held links are TCP only** (ADR-1097).
- **#309 is met without a real two-host proof**: the run's host had no second network stack, so
  the correlation of a connection with the linked host it reaches is proven by unit contracts and
  one container (ADR-1098).
- **A peer stuck in TLS is closed without an Ono code**, within twice the handshake timeout, and
  holds a pending-handshake slot that long (ADR-1057).
- **A narrower client-key grant applies to the client's next connection**; to cut a client off at
  once, `remove client-key`, wait about a second, then add it back (ADR-1416).
- **Over a link, `read file` reads one frame (1 MiB)** and FIFOs are refused (ADR-1425).
- **`get link` and the `linked` line list several targets twice** — `job`, `link`, `host`,
  `host-key`, `client-key`, `package`, `package-source`.
- `trace connection --remote 127.0.0.1` with nothing matching answers
  ``no connection answers to ` ` `` — the option is not named.

### Plugins

- **`secrets.request` stays `provider.unavailable`**, by decision (ADR-1016): this shell keeps no
  secret store, and issues no handle.
- **A component's `cpu_time` is `null`**: wasmtime keeps no per-instance CPU account, and unknown
  is null (ADR-0997).
- **Two restrictions fail closed until a host call names its invocation.** A `recovery.restore` is
  refused while another invocation of the instance that did not declare it is open (ADR-1022), and
  a foreground permission question that arises while a job's invocation is open in the same
  instance is answered `permission.required` (ADR-1023).
- `watch <contributed target>` is refused with `provider.unsupported`: contributed targets have
  no event vocabulary (ADR-1013).
- `find plugin <word> --source local` found nothing in an `ONO_PLUGIN_SOURCES` directory that
  `--source path:<dir>` searched successfully, and `path:~/…` is not expanded.
- The `native-isolated` tier (seccomp and Landlock around a native package) is not built: a
  native package runs as your user without kernel isolation (#313). See
  [Plugins](Plugins-KUANG-11).
- The bootstrap catalog compiled into 0.8.0 still names the Kubernetes provider's v0.2.0;
  v0.2.3 is current.
- `install plugin ./pkg` at the prompt records its source as the relative `source: path:./pkg`, so
  a later reinstall from another directory resolves differently.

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
- **The prompt mangles the pid-namespace scope marker** of a process in another pid namespace:
  `local/"4026532442 "/process/…`.
- **A service place's `cgroup` and `listeners` exits read `unsupported`**: no provider answers
  them from that end. The process's own `cgroup` exit leads somewhere.
- "Unusually high traffic" has no landmark rule, because no provider states a rate (#306), and
  `high_memory` measures against the host's memory, never a cgroup's limit (#307).

### Processes, network and performance

- **A selector miss at Profile M costs 577 ms p95** against a 250 ms target (#187, open since
  v0.6.4): the sweep enumerates every process's descriptors to find socket owners.
- **v0.5 §32.3's temporal budgets are missed on the release run's host**: `changes --since 1h`
  holds its 150 ms up to windows of about 5,000 events (384 ms at 20,000), and
  `timeline --since 15m` is 192 ms at 100,000 events against 100 ms.
- `get socket | take 1` does not stream its first row: the provider reads the whole `sock_diag`
  dump first, so on a host with thousands of sockets `take 1` costs what the full listing costs.
- `watch socket` polls (`source: poll`); there is no `sock_diag` subscription. `watch interface`
  and `watch route` do subscribe.

### Containers

- **A rootless container's processes carry no `container`** (ADR-1443): below a user's
  delegation an engine's scope cannot be told from one the user named. `get container` still
  lists them, and `cgroup` and `uid` say where a process runs.

### Privileged paths are partly unproven

Every mutation is attempted for real, and the acceptance suite runs as an unprivileged user with
networking disabled. Cases 130 and 131 run the account mutations and a package hold as root. For
the rest, what is *proven* is the refusal — one `failed` row, `changed: false`,
`Ono-Sendai-E0302 io.permission_denied` with a help that names the capability, exit status 1.
The success path against a kernel that would accept it is unproven for:

| Family | Commands whose success path no automated case runs as root |
|---|---|
| storage | `mount/unmount filesystem`, `set/add/remove/start/stop mount` |
| network | `add/remove/set route`, `set/start/stop/add/remove interface`, `stop socket` |
| services | `set service --enabled` |
| packages | `add/remove package`, `set package --version`/`--latest` (the container has no network) |
| processes | `set process --priority` *raising* priority; signalling another user's process |

Run `explain` first, then the command as root, and read the row.

## Specified, not built

The specifications for the next two tranches are written and checksummed in the repository's
`docs/specs/`, and nothing of them ships in 0.8.0 (v0.7's rich terminal shipped in 0.7.0, v0.8's
[Deck](The-Deck) in 0.8.0):

| Spec | Subject | Tracked in |
|---|---|---|
| v0.9 | live-view integration for long-running work | #254–#265 |
| v0.10 | native AI assistance — `ask assistant`, model connection, the ChangePlan bridge | #266–#279 |
| Security Specification 01 | governed execution: a Linux sandbox, a credential broker, an operation policy; phases S0–S4 block v0.10 | #266, #312–#314, #273, #277; S5 #315 |

Security Specification 01 lives in `docs/architecture/security-spec-01-governed-execution.md`.
Until v0.10, `get assistant` and `get finding` are typed and empty, and `ask assistant` refuses
by name.

## The good news

None of this is hidden. `help` describes the whole surface, `explain` shows the plan, a refusal
names itself and its fix, and the project's own board — the issues above and `docs/STATE.md` in
the repository — lists every item with the test that will close it. See
[Under the Hood](Under-the-Hood) if you want to read along.

---

Back to [Command Index](Command-Index) or [Home](Home).
