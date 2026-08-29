# Glossary

Words this project uses precisely, in the order you are likely to meet them.

**Verb** — one of 66 curated action words (`get`, `watch`, `trace`, `stop`, `enter`, `look`,
`follow`, …). The registry is deliberately small so that learning one family teaches you the
next. `help verbs`.

**Target** — one of 63 nouns a verb acts on (`process`, `file`, `socket`, `service`, `place`,
`host-key`, …). `help targets`.

**Command** — a verb plus a target (`get process`), or a bare transform (`where`). 188 are
declared and all 188 run in v0.4.0 (`get command | count`).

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
`count` and `measure` need the input to end.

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

**Pin** — a landmark of your own. `pin --name edge-proxy`, then `jump @edge-proxy`. Persists
across sessions, which the trail does not.

**Permission state** — one of `available`, `empty`, `unknown`, `permission_denied`,
`unsupported`, `stale`, carried by every neighbourhood group. They stay distinct: denied is
never rendered as empty.

**`@`, `@N`, `@-1`** — the row picked in a `view`, row N of the last shown result, and the
previous result.

**Link** — a persistent connection to another machine, with negotiation and mounted remote
providers. `link host`, `enter link`.

**Agent** — `ono --agent`, the far end of a link, speaking the link protocol over stdin/stdout.

**Agentless mode** — a reduced provider set built from standard commands, for hosts without
`ono`. `link host … --agentless` really reads the far side that way; a target the agent would
answer is refused by name rather than emptied, and every record says which command on which host
produced it.

**Host key pin** — a fingerprint you recorded on purpose, in `~/.config/ono/hosts.json`. An
unpinned host is refused (`E0702`), a changed key is refused (`E0603`), and re-trusting is its
own command.

**Event** — what `watch` emits: `kind` (`snapshot`/`added`/`changed`/`removed`), `at`, the
object, the changed fields, and `source` (`poll` or `subscription`).

**Graph** — what `trace` returns: nodes, edges with `relation`, `direction`, `confidence` and
`provider`, plus truncation and failure records.

**Exact vs inferred** — an edge's `confidence`. Exact means the provider observed it. The
renderer may not imply certainty the provider does not have.

**Error code / selector** — `Ono-Sendai-E0202` and `type.unknown_field`. The code is stable
forever; the selector is what `try`/`catch` and predicates match on.

**Declared vs implemented** — the distinction that explained the first edition of this wiki.
A declared command has a contract and appears in `help`; every declared command now has code
behind it. The distinction that matters today is *deep vs shallow* — see
[What Is Not Built Yet](What-Is-Not-Built-Yet).

**Phase** — `A`–`J`, the project's implementation sequence, tagged in git, plus `S` for the v0.4
spatial tranche. Shown in the CONTRACT block of `help`.

**Spec / ADR** — three immutable, checksummed specifications (v0.2 base, v0.3 adapters, v0.4
spatial), and the 256 architecture decision records (ADR-0001 … ADR-0402) that resolve everything
they left open. Where two specs overlap, the later wins. See [Under the Hood](Under-the-Hood).

**KUANG/11** — the extension runtime. Ono is the deck; KUANG/11 is the software you load into
it.

---

Back to [Home](Home).
