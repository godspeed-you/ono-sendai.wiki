# Glossary

Words this project uses precisely, in the order you are likely to meet them, as of Ono 0.8.0.

**Verb** — one of 80 curated action words (`get`, `watch`, `trace`, `stop`, `enter`, `look`,
`plan`, `apply`, `refresh`, …). The registry is deliberately small so that learning one family teaches you the
next. `help verbs`.

**Target** — one of 76 nouns a verb acts on (`process`, `file`, `socket`, `service`, `place`,
`host-key`, `plan`, `recovery`, `recorder`, …). `help targets`.

**Command** — a verb plus a target (`get process`), or a bare transform (`where`). 229 are
declared and all 229 run (`get command | count`).

**Selector** — a positional argument that identifies what to act on: the `4419` in
`get process 4419`.

**Option** — a `--flag` or `--flag value`. Reaches the provider: `get process --user root`
narrows, `find file --name` filters. An option a command does not declare is `E0202` before
anything runs.

**Words mode / expression mode** — the two ways a stage's arguments are read, decided by the
head word alone. In words mode `>` is a redirection and bare words are text; in expression mode
`>` is a comparison and bare identifiers are field paths. The idea that keeps the syntax honest.
See [The Language](The-Language).

**Record** — a map-like value with a stable schema and a semantic type name, such as
`ono.process/1`.

**Schema** — the contract for a record: fields, types, nullability, identity, default columns.
Versioned in its id (`/1`).

**Identity** — the fields that *are* the object. A process is `(pid, started)`; a file is
`(device, inode)`. This is what lets `watch` update a row in place honestly.

**Ref** — `ref<ono.user/1>`: an identity handle you can resolve to the full record. Renders in
a table as `ono.user/1 {uid: 0}`, which is why you often write `{user: user.name}`.

**Provenance** — which provider answered, when it looked, what it read, and over which link.
Carried by every value, reachable through `inspect`.

**Semantic scalar** — a value that knows what it is: `512MiB`, `10s`, `192.0.2.4`,
`/etc/passwd`, a port. Compares, sorts and renders accordingly, and refuses to compare across
dimensions.

**Stream** — a lazily produced, possibly unbounded sequence, moved through bounded channels
with backpressure.

**Streaming vs bounded transform** — `where` and `take` emit as they go; `sort`, `group`,
`count` and `reduce` need the input to end. `measure` keeps constant state and answers an endless
stream after every value; with `--median` or `--percentiles` it needs the end too.

**Provider** — the thing that actually answers: `linux.procfs`, `linux.fs`, `linux.nss`,
`linux.sock-diag`, netlink, systemd over D-Bus. Named in `help` and in every value's
provenance.

**Provider capability** — what a provider must be allowed to do for a command to work
(`process.list`, `service.manage`). Shown by `help <command>` and `explain`.

**KUANG/11 capability** — what an *extension* may ask Ono to do (`filesystem.write`,
`network.connect`, `model.infer`). A security boundary: granted, scoped, audited, revocable.

**Risk class** — `read`, `observe`, `mutate`, `destructive`. In the SAFETY block of `help`.

**ActionResult** — what a mutation returns, one per target: `target`, `operation`, `status`,
`changed`, `duration`. Never collapsed into a single boolean.

**Partial failure** — 97 successes and 3 failures stay 100 rows. On the read side, a value that
could not be produced goes to the error channel *with its identity* and the stream continues.

**Context frame** — an entry on the context stack pushed by `enter`. May contribute an implicit
selector, an execution location and an environment overlay — and nothing else.

**Context stack** — the frames you are standing in. `get context` shows them; the prompt shows
the ones that change where or what.

**Location URI** — the prompt: `local://~`, `local:///etc`,
`local/compute/processes://~/work git:main`, `prod-db://~`. The link and the current place, the
working directory, and the source-control branch — three separate facts, shown separately.

**Place** — somewhere you can stand in the machine's geography. A canonical space (`COMPUTE`),
or an object a provider answers for (a process, a listener, a directory). `look` describes the
one you are in. Not everything that exists is a place: `spatial.not_enterable` is the refusal.

**Canonical hierarchy vs relationship graph** — "where does this belong" against "what is this
connected to". `enter` and `up` walk the first; `follow` traverses the second. An object has one
canonical parent and every relationship parent it actually has.

**Spatial id** — a place's stable name. `ono:stable:…` for something that does not move,
`ono:lifetime:…` for a process, which is why a pid can be reused without a place being confused
for another one.

**Tombstone** — a place you visited that has since gone. Visibly distinct from a place that
never existed (`spatial.destination_gone`, not `spatial.not_found`), refuses traversal, keeps
its trail record, and expires after `spatial.tombstone.lifetime`.

**Landmark** — a computed reason a place stands out: `high cpu`, `recently changed`,
`restarting`, `connection spike`, `storage pressure`, `privileged`, `user pinned`. Thresholds
are settings, not opinions.

**Trail** — the movements of this session, in the order you made them. `back` retraces it; `up`
does not. Session state, not written to disk unless you ask.

**Scope marker** — the boundary a place lies behind: `container:<id>`, or `namespace:pid:[<inode>]`
where a process's pid namespace differs from the shell's. The path and the trail show it, and
stepping across one prints `crossing scope: A -> B` on the diagnostic stream *(v0.6.4)*.

**Pin** — a landmark of your own. `pin --name edge-proxy`, then `jump @edge-proxy`. Persists
across sessions, which the trail does not.

**Permission state** — one of `available`, `empty`, `unknown`, `permission_denied`,
`unsupported`, `stale`, carried by every neighbourhood group. They stay distinct: denied is
never rendered as empty.

**`@`, `@N`, `@-1`** — the row picked in a `view`, row N of the last shown result, and the
previous result. At an interactive terminal a result names itself in its footer
(`2 Process values  result 17 (@-1)`); `@-N` reaches it until it expires, and after that it is
`result.expired`, never run again *(v0.7)*.

**Link** — a persistent connection to another machine, with negotiation and mounted remote
providers. `link host`, `enter link`.

**Agent** — `ono --agent`, the far end of a link, speaking the link protocol over stdin/stdout.

**Agentless mode** — a reduced provider set built from standard commands, for hosts without
`ono`. `link host … --agentless` really reads the far side that way; a target the agent would
answer is refused by name rather than emptied, and every record says which command on which host
produced it.

**Host key pin** — a fingerprint you recorded on purpose, in `~/.config/ono/trusted_hosts`. An
unpinned host is refused (`E0702`), a changed key is refused (`E0603`), and re-trusting is its
own command.

**Event** — what `watch` emits: `kind` (`snapshot`/`added`/`changed`/`removed`), `at`, the
object, the changed fields, and `source` (`poll` or `subscription`).

**Graph** — what `trace` returns: nodes, edges with `relation`, `direction`, `confidence` and
`provider`, plus truncation and failure records.

**Pushdown** — a `where` directly after a producer hands the provider the comparisons it
declared it can decide at the source, and decides them again on what comes back; `explain` names
what was handed over, and `providers.pushdown` turns it off *(v0.6.4)*.

**Exact vs inferred** — an edge's `confidence`. Exact means the provider observed it. The
renderer may not imply certainty the provider does not have.

**Error code / name** — `Ono-Sendai-E0202` and `type.unknown_field`, printed together on every
error headline (`ono: error: <code> <name> <message>`). The code is stable forever; the name is what `try`/`catch` and predicates match on.

**Adapter** — a declared contract that turns a known program's output into values: `ps`, `df`,
`ss`, `git log`, `journalctl` and others. It rewrites the invocation into the program's
machine-readable form where one exists and decodes that; it never guesses at a table. Applied
only when the next stage wants objects. See [External Command Adapters](External-Command-Adapters).

**`raw` / `adapt`** — the two explicit answers to "should this program be adapted?". `raw ls`
runs the program as typed, bytes in and bytes out, whatever follows it. `adapt ls` demands
values, and refuses with `adapter.required_for_structured_pipeline` where no adapter answers.

**Temporal coordinate** — the session's *when*, beside its *where*. `at -10m` moves it; `now`
returns. While it is in the past every mutation refuses (`temporal.read_only`), and the prompt
says `[PAST]` or `[PAST?]`. See [Time and History](Time-and-History).

**Recorder** — the opt-in, user-level collector that turns observation into retained history,
under `~/.local/share/ono/temporal/`. Off by default; `start recorder`, `get recorder`,
`remove temporal-history`.

**Evidence** — an observation with its source, its strength (`authoritative`, `asserted`,
`derived`, `correlated`, `observational`) and three separate instants: when it happened, when Ono
saw it, when it was stored. Nothing in the system can raise a strength.

**Coverage** — what a source was *able* to observe over an interval, per capability. Coverage is
what turns "nothing seen" into "absent"; without it the honest answer is *unknown*, and Ono gives
that answer. A stretch with no coverage is a **gap**, and gaps are drawn.

**Correlation vs cause** — `why` reports a cause only where a registered causal rule found the
evidence it requires. A change nine seconds before a failure is a correlation and stays one.

**ChangePlan** — a proposed mutation as an object: identity, revision, frozen targets, ordered
actions, impact, a protection matrix, verification checks, risk. `plan` makes one and changes
nothing; `apply` carries out a sealed plan once. See [Changing Things](Changing-Things).

**Protection coverage** — the answer to "can this be undone?", computed per mutation domain and
composed into one of six words: `PROTECTED`, `PARTIALLY_PROTECTED`, `COMPENSATABLE`,
`TRANSACTIONAL`, `UNPROTECTED`, `UNKNOWN` — always printed with what it does *not* cover. Risk is a
separate axis.

**Recovery point** (recovery asset) — what protection created before a change: a ZFS or Btrfs
snapshot, or a file copy in Ono's own store. `get recovery` lists them. A snapshot is a local
recovery point, never a backup.

**Recovery plan** — what `recover` produces: a plan back, with the newer state it would keep or
discard listed first. Nothing is restored until it is applied.

**Phase** — `A`–`J`, the implementation sequence of the base shell, plus `S` for the v0.4 spatial
tranche, `T` for the v0.5 temporal one and `P` for the v0.6 change tranche. Shown in the CONTRACT
block of `help`.

**Core build** — a static build of the shell without the spatial, temporal, change, adapter,
remote, graph, container, systemd and KUANG/11 tiers, for containers and embedded Linux. A command
it leaves out answers `resolve.not_in_build`.

**Spec / ADR** — the checksummed specifications (eleven in `docs/specs/`, from the v0.2 base to the
v0.10 assistance tranche, plus the KUANG/11 addenda), and some 980 architecture decision records
(up to ADR-1468) that resolve everything they left open. Where two specs overlap, the later wins.
The specs for v0.9 and v0.10 are written and not yet built. See [Under the Hood](Under-the-Hood).

**Presentation profile** — what the shell decided, once per session, about where its output goes:
`rich` for an interactive terminal it can drive, `plain` for that terminal under `--plain`, `dumb`
for `TERM=dumb` or no `TERM`, `redirected` for a pipe or a file. Values are the same under every profile; only the drawing differs.
`inspect presentation` shows it *(v0.7)*.

**Guidance region** — what the second Tab opens below the line: the command's usage, input and
output types and its mutation and risk facts, then the candidates with their kind and type. Esc
leaves the line as it was *(v0.7)*.

**Deck** — `ono deck`: an optional full-screen workspace with the result, one side view and the
shell's own command line on one screen. Same parser, evaluator, history and `@N`; only the
presentation changes. See [The Deck](The-Deck) *(v0.8)*.

**Terminal lease** — the one record of who owns the terminal's modes: the line editor, the Deck,
a full-screen view such as the map, or a program the shell hands the terminal to. There is one
owner at a time; a handover to a program and the return are transitions of the lease, and after a
program the shell restores the cursor, keypad, mouse and focus reporting it found
*(v0.7, v0.8)*.

**KUANG/11** — the extension runtime. Ono is the deck; KUANG/11 is the software you load into
it.

---

Back to [Home](Home).
