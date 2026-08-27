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

**`where cpu > 20` matches nothing**

`cpu` is `null` in `get process` — a rate needs two samples. Use `watch`:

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

**My `while` loop hangs**

`let` inside a block binds a *new* variable in that block; the outer one never changes, so
`let i = 0; while $i < 3 { let i = $i + 1 }` loops forever. Ctrl-C, then iterate over a
collection instead — `for x in [1, 2, 3] { … }` or `get process | each { … }` — which is what
the language is built for. The same scoping applies to `if` and `for` bodies: a `let` inside
them is not visible after them.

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

`select error.code` gives you the whole error under `code` rather than the code string; select
`error` and read the JSON.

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

`ssh -o BatchMode=yes -T -- <host> ono --agent` has to work. So: your key must already be
accepted (no prompts, ever), and `ono` must be installed on the far side. To see links working
without any of that:

```text
link host loop --transport local
```

---

**My config file printed `there is no setting …` at startup**

`set config` only accepts the settings the catalogue declares — `get config` lists them (five
today: `prompt.path`, `render.table.max_rows`, `history.result_cache`,
`safety.confirm.remote_destructive`, `safety.confirm.bulk_threshold`). An unknown key is E0202
at every startup and is ignored; `get config --problems` lists the same diagnostics. Remove
the line. See [Configuration](Configuration) for which settings actually have an effect.

---

**`set env FOO = bar` — and then `get env FOO` is empty**

Child processes see it (`printenv FOO` prints `bar`, `echo $FOO` too), but `get env` does not
list a variable set by `set env` in the same session. Use `$FOO` or `printenv` to check it.

---

**`watch container | take 1` never returns**

With a container engine reachable and no containers, `watch container` emits nothing —
there is no snapshot to send and no event to wait for — so `take 1` waits forever. Ctrl-C.
`get container` answers `[]` immediately.

---

**`diff` says everything changed when nothing did**

`get service | diff @-1` (or `get user root | diff (get user root)`) reports `changed` for
every object even when the two snapshots are identical. Synthetic records and `let u = …;
$u | diff $u` compare correctly; provider records do not yet. Read `left` and `right` in the
JSON if you need to know what actually differs.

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

**Something is genuinely wrong**

`inspect` the value, `explain` the pipeline, and check `help <command>` for the SAFETY block —
privilege, capability and provider. If a provider emitted something outside its own schema you
will get `provider.schema_violation` (E0403), which is a defect worth reporting with the
`inspect` output attached.

---

Back to [Home](Home), or on to [Errors and Exit Codes](Errors-and-Exit-Codes).
