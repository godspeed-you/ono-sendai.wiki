# Troubleshooting

Symptom first, cause second, fix third. On the `implementation` branch documented here every
declared command runs, so the surprises left are about *depth*, not existence. See
[What Is Not Built Yet](What-Is-Not-Built-Yet) for the full map.

---

**"`no provider answers`", or E0401 `provider.unavailable`**

The target exists and the system behind it is not there: no systemd-logind for `get session`,
no container engine socket for `get container` (the message names the sockets it tried), no
`dpkg` for `get package`. Not a configuration problem on your side, and not a missing feature —
the refusal names what it looked for.

---

**`get process --user root` returns the wrong set**

It should not: `--user`, `--group`, `--tree`, `find file --name/--depth/--kind`, `get route
--table/--family`, `get filesystem --mounted`, `trace socket --port` are all honoured now. If
an option seems ignored, `explain` shows what the provider was asked; and `where` still works
as a second opinion:

```text
get process | where user.name == "root" | count
```

---

**`where cpu > 20` matches nothing I expected**

`cpu` in `get process` is the share over the process's whole lifetime — `cpu_window` says how
long that is — so a process that is busy *right now* but has been idle for a day scores low. For
a rate over the last few seconds, use `watch`:

```text
watch process --every 2s | where kind == "changed" | where process.cpu > 10
```

---

**`get socket | where local.port == 22` — does that work?**

Yes: endpoint fields resolve inside a predicate, and a port compares with an integer
(`where local.port > 1000`). `get socket 22` is the shorter spelling for one port.

---

**"`ono.selection/1 declares 'name' twice`"**

Two field paths in one `select` end in the same word — usually `name` and `user.name`. Rename
one with a record literal:

```text
get process | select pid name {user: user.name}
```

---

**"`unknown field 'cpy' on Process`" before anything ran**

That is the point. Field names are checked against the declared schema before the producer
starts. Read the suggestion; it is usually right.

---

**"`cannot compare bytesize and duration`"**

Units have dimensions. `512MiB` and `10s` do not compare. Also check that your suffix touches
the number: `512MiB` is one token, `512 MiB` is two.

---

**My variable holds nothing useful after `let x = <pipeline>`**

It should hold the pipeline's values: `let n = get process | count; echo $n` prints the count,
and `$(printf hello)` substitutes the output. If you see an exit status instead you are on a
build older than the one this wiki documents.

---

**A variable I set inside an `if` is empty afterwards**

A name *first* bound inside a block stays local to that block; `let` on a name that already
exists outside rebinds it (ADR-0119). Bind it before the block — `let found = false; if … {
let found = true }` — and the counter idiom `let i = 0; while $i < 3 { let i = $i + 1 }`
terminates with `$i` at 3.

---

**`each { … }` — what is the item called?**

`@`: `get process | each { @.pid }`. `$_` is not a name the shell knows.

---

**`get file *.md` finds nothing**

It should find every match — globs are resolved by the shell for native selectors too. A glob
that matches nothing is refused rather than passed on as a filename:

```text
ono: Ono-Sendai-E0301 no path matches `*.zzz`
  quote the pattern to pass it through literally, or check the directory you are in.
```

---

**"`a live stream needs a representation when nobody is watching`"**

You piped a `watch` somewhere that is neither a terminal nor a serialiser. Add `| to json`, or
bound it with `take`.

---

**"`count needs input that ends`"**

A bounded transform met an unbounded stream. `watch … | take 20 | count`.

---

**A mutation printed `failed` — did the script notice?**

Yes: any `failed` row makes the exit status 1. The rows are still there for the detail:

```text
… | stop process | where status == failed | select target error | to json
```

`select error.code` reaches into the error and gives you the code string
(`[{"code":"Ono-Sendai-E0301"}]`) — in v0.3 it projected the whole error under that key.

---

**"`would act on 387 objects, which is more than the bulk threshold of 100`"**

The safety net working. Nothing changed. Narrow the selection, or add `--confirm` if you meant
it. Scripts never get a prompt — they get this error instead, by design. The threshold is
`set config safety.confirm.bulk_threshold = N`.

---

**A wall of identical error lines**

An error inside a `where` predicate is reported once per value. Read the first line; the rest
are the same. Errors on a *stream* — a process that exited mid-read, a directory you cannot
enter — are per-value on purpose, and the stream keeps going.

---

**`link host` fails**

Over `ssh`, `ssh -o BatchMode=yes -T -- <host> ono --agent` has to work: your key must already be
accepted (no prompts, ever), and `ono` must be installed on the far side. If it is not, use
`--agentless` — a reduced provider set built from standard commands. To see links working
without any of that:

```text
link host loop --transport local
```

Over the `tcp` transport, `Ono-Sendai-E0702 safety.policy_denied` means the host is not pinned —
that is deliberate. Get its fingerprint (`ono --agent --print-host-key` on the far side), check
it by some other means, then `add host-key <host> --fingerprint sha256:…`. `E0603` means the key
*changed*, which is a different and more serious thing. See [Remote Links](Remote-Links).

---

**My config file printed `there is no setting …` at startup**

`set config` only accepts the settings the catalogue declares — `get config` lists all 26, and
`get config spatial.` narrows to a prefix. An unknown key is E0202 at every startup and is
ignored; `get config --problems` lists the same diagnostics. Remove the line. See
[Configuration](Configuration) for which settings actually have an effect.

---

**`watch container | take 1` answers a row with `container: null`**

That is the snapshot of an empty listing: the engine is reachable and has no containers. The
same for `watch host` with no hosts. A real object arrives as the next `added` event.

---

**`diff` reports a change I cannot find**

v0.3 reported *every* object as `changed` when two provider snapshots were compared; v0.4 does
not — `get user | diff (get user)` is `[]`. What is left is objects whose schema identity does
not actually distinguish them: two `none`-source filesystems with no uuid, or two mounts sharing
a target. They get matched against each other and reported `changed`. Read `left` and `right` in
the JSON to see whether the difference is real.

---

**The shell printed a config error at startup and started anyway**

By design. A bad setting never stops the shell from starting, because a shell that will not
start has taken away the tool that could fix its config. Use `--no-config` for a guaranteed
clean session.

---

**No colour**

`NO_COLOR` is set somewhere, or `TERM` is `dumb` or empty, or output is not a terminal. Colour
is only ever emitted to a capable terminal.

---

**Tab does not complete a field name**

After `where`, `select` or `sort` it should: `get process | where na<Tab>` completes `name`
from the schema flowing into the stage. Where it cannot — after an adapted external program
such as `lsblk |` — the incoming schema is not known to completion; `type get process` shows
the fields.

---

**`look` ran a Unix program, or `look` refuses**

The bare name belongs to the spatial command; util-linux `look(1)` is `exec:look`. If `look`
answers `Ono-Sendai-E1009 spatial.unsupported`, the spatial layer is switched off —
`set config spatial.enabled = true`. It refuses rather than disappearing precisely so this is
diagnosable instead of silently becoming a word-list lookup.

---

**`enter` or `jump` says `spatial.ambiguous_selector`**

More than one place answers and none is obviously the one you meant. The error lists the
candidates. Narrow it (`follow socket :443` rather than `follow socket`), or select one from a
stream: `find place <selector> | take 1 | enter`. A script never gets a picker — ambiguity is
deterministic and fails, on purpose.

---

**`follow <name>` says "is a canonical child, not a relationship edge"**

You asked the graph a hierarchy question. `enter` walks the canonical hierarchy; `follow`
traverses relationships. `look` names the exits this place actually has.

---

**A place I was standing in says `tombstone`**

The object ended while you were there. `Ono-Sendai-E1007 spatial.destination_gone` is the
refusal for anything that needs it to still exist — it is deliberately *not*
`spatial.not_found`, which means "there is no such thing". `back` again skips to the nearest
place that still exists, and the tombstone expires after `spatial.tombstone.lifetime` (1m).

---

**`cd` did not move my place, or moved it when I did not want it to**

`spatial.follow_cwd` decides. `storage-only` (the default) synchronises only while the place is
already in the filesystem family — so a `cd` cannot end a process investigation. `always`
synchronises everywhere, `never` nowhere.

---

**Something is genuinely wrong**

`inspect` the value, `explain` the pipeline, and check `help <command>` for the SAFETY block —
privilege, capability and provider. If a provider emitted something outside its own schema you
will get `provider.schema_violation` (E0403), which is a defect worth reporting with the
`inspect` output attached.

---

Back to [Home](Home), or on to [Errors and Exit Codes](Errors-and-Exit-Codes).
