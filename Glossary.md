# Glossary

Words this project uses precisely, in the order you are likely to meet them.

**Verb** — one of 55 curated action words (`get`, `watch`, `trace`, `stop`, `enter`, …). The
registry is deliberately small so that learning one family teaches you the next. `help verbs`.

**Target** — one of 60 nouns a verb acts on (`process`, `file`, `socket`, `service`, …).
`help targets`.

**Command** — a verb plus a target (`get process`), or a bare transform (`where`). 170 are
declared, and all 170 run on the `implementation` branch after the 2026-08-27 run
(`get command | count`).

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

**Location URI** — the prompt: `local://~`, `local:///etc`, `local://service/nginx`,
`prod-db://~`. Where commands run, and where you are standing.

**`@`, `@N`, `@-1`** — the row picked in a `view`, row N of the last shown result, and the
previous result.

**Link** — a persistent connection to another machine, with negotiation and mounted remote
providers. `link host`, `enter link`.

**Agent** — `ono --agent`, the far end of a link, speaking the link protocol over stdin/stdout.

**Agentless mode** — a reduced provider set over plain ssh, for hosts without `ono`.
`link host … --agentless` records `mode: agentless` on the link and says so in every place the
link is shown, but this build still serves the link through the agent; the fallback provider
set is not built.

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

**Phase** — `A`–`J`, the project's implementation sequence, tagged in git. Shown in the
CONTRACT block of `help`.

**Spec / ADR** — the immutable specification, and the hundred-odd architecture decision
records (ADR-0001 … ADR-0117) that resolve everything it left open. See [Under the Hood](Under-the-Hood).

**KUANG/11** — the extension runtime. Ono is the deck; KUANG/11 is the software you load into
it.

---

Back to [Home](Home).
