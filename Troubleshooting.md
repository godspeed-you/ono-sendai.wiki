# Troubleshooting

Symptom first, cause second, fix third. Most surprises in v0.2.0 have exactly one cause: the
contract is bigger than the build. See [What Is Not Built Yet](What-Is-Not-Built-Yet) for the
full map.

---

**"`… is declared but this build implements nothing for it`"**

The command exists in the registry and not in this binary. `help` will still document it. Check
the [Command Index](Command-Index) for what does work, and use the Unix equivalent in the
meantime.

---

**"`no provider answers 'session'`" (or `device`, or `job`)**

The target exists, the schema is written, nothing answers it here. Not a configuration problem
on your side.

---

**`get process --user root` returns everything**

Provider options are accepted and ignored in v0.2.0. Filter instead:

```text
get process | where user.name == "root"
```

The same goes for `find file --name`, `get route --table`, `trace socket --port` and several
others. Full list in [What Is Not Built Yet](What-Is-Not-Built-Yet).

---

**`where cpu > 20` matches nothing**

`cpu` is `null` in `get process` — a rate needs two samples. Use `watch`:

```text
watch process --every 2s | where kind == "changed" | where process.cpu > 10
```

---

**`get socket | where local.port == 22` finds nothing, but the port is open**

Endpoint refs do not resolve inside a predicate. Use the selector:

```text
get socket 22
```

And remember that a `port` is not an integer: `where port > 1000` is
`cannot compare port and int`.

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

**My variable is empty after `let x = <pipeline>`**

`let` does not capture a pipeline's values in v0.2.0. The pipeline ran, printed its output, and
`$x` holds the exit status. Keep the work in one pipeline.

---

**`$(cmd)` gives me `0`**

Command substitution substitutes the exit status. Same story. Parenthesised *expressions*
(`echo (1 + 2)`) do work.

---

**My `while` loop hangs**

`let i = $i + 1` binds `$i` and drops the `+ 1`, so the condition never changes. Ctrl-C, then
write `let i = ($i + 1)` — or use `for x in [...]`, which is safer.

---

**`each { … }` reports E0402**

Blocks do not run in `each` yet. Use an expression: `each name`, `each memory`.

---

**`FOO=bar cmd` says command not found**

Prefix assignments are not in the grammar. Use `set env FOO = bar`, or `env FOO=bar cmd`.

---

**`get file *.md` says no such file**

Globs are expanded for external programs, not for native selectors. Use:

```text
find file . | where name ~= /\.md$/
```

---

**`sort` says it needs a key**

Give it one: `sort memory desc`, `sort name`. A stream of bare scalars will not sort itself in
this build.

---

**"`a live stream needs a representation when nobody is watching`"**

You piped a `watch` somewhere that is neither a terminal nor a serialiser. Add `| to json`, or
bound it with `take`.

---

**"`count needs input that ends`"**

A bounded transform met an unbounded stream. `watch … | take 20 | count`.

---

**A mutation printed `failed` but the script continued**

In v0.2.0 a failed `ActionResult` still exits 0. Check the rows, not `$status`:

```text
… | stop process | where status == failed | count
```

---

**"`would act on 461 objects, which is more than the bulk threshold of 10`"**

The safety net working. Nothing changed. Narrow the selection, or add `--confirm` if you meant
it. Scripts never get a prompt — they get this error instead, by design.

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

**My config file does nothing**

Probably true. `set config` binds a value nothing reads in v0.2.0. `let` bindings and `set env`
do work. See [Configuration](Configuration).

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

It completes command names and paths only. Press Tab twice for a candidate list. For fields,
use `type get process`.

---

**Something is genuinely wrong**

`inspect` the value, `explain` the pipeline, and check `help <command>` for the SAFETY block —
privilege, capability and provider. If a provider emitted something outside its own schema you
will get `provider.schema_violation` (E0403), which is a defect worth reporting with the
`inspect` output attached.

---

Back to [Home](Home), or on to [Errors and Exit Codes](Errors-and-Exit-Codes).
