# Scripting

Ono scripts are the interactive shell written down: `let` holds a pipeline's values, functions
and aliases resolve before `PATH`, and `now()` is a timestamp you can do arithmetic on. Read
the few sharp edges at the end first and you will write something that works on the first try.

## Running a script

```bash
ono script.ono alpha beta        # $args holds ["alpha", "beta"]
ono -c 'get process | count'     # one pipeline, then exit with its status
echo 'get process | count' | ono # stdin decides: not a terminal, so it is a script
ono -                            # read a script from stdin, explicitly
```

Shebangs work:

```ono
#!/usr/bin/env ono
echo "from a script"
get service | where state == "failed" | select name
```

```bash
chmod +x check.ono && ./check.ono
```

## `$args` is a list

```ono
# args.ono
printf "[%s]\n" $args
```

```text
$ ono args.ono a "b c"
[a]
[b c]
```

A list splices into several arguments, and each element stays one argument no matter what is
inside it. No `"$@"` folklore required.

## Non-interactive means non-interactive

Scripts and `-c` never wait for a terminal. No identity line, no history by default, and — this
is the important one — **no confirmation prompt, ever**. An operation that would need one fails
instead:

```text
local://~ > get process | stop process
ono: error: Ono-Sendai-E0701 safety.confirmation_required `stop process` would act on 266 objects, which is more than the bulk threshold of 100
  help: nothing was changed. Write `--confirm` to act on all 266 (spec §17.4), or narrow the selection
```

Nothing was changed. A cron job that would have hung waiting for a TTY fails visibly instead,
which is the entire point. The threshold is the setting `safety.confirm.bulk_threshold`
(default 100; `set config safety.confirm.bulk_threshold = 10` lowers it). Pass `--confirm` when
you mean it:

```ono
get process | where name == "worker" | stop process --confirm
```

`--confirm` counts wherever it is written on the command, and it takes the next word only when
that word is `true` or `false`. A KUANG/11 package's command declared `risk: destructive` needs
it on every run *(since v0.6.5)*, in a script, a job and at a terminal alike; without it the run
is refused with `safety.confirmation_required` before the package is loaded.

To see what such a line would touch before a script commits to it, run it once with `plan` in
front — `plan stop process …` lists the targets and the protection and changes nothing. See
[Changing Things](Changing-Things).

**Jobs end with the script.** A line ending in `&` is a job with an evaluator of its own, and
its relative paths mean the directory it was started in, whatever a later `cd` does (since
v0.6.4). `fg %N` waits for it and shows its values once, with the status the line ended with,
and `get job` reads `failed` for a job that ended unsuccessfully *(since v0.7)*; a filter on
`state == "done"` sees only the ones that succeeded. When the script ends, so does every job it
started: each process group gets `SIGTERM`, then `SIGKILL` after one bounded grace period. There
is no `disown`; a program meant to outlive the script belongs to a service manager
(`systemd-run --user …`).

## Values, functions, aliases

**`let` captures a pipeline's values.** Nothing is printed; the stream becomes the binding, and
the objects come back out as objects:

```text
local://~ > let n = get process | count
local://~ > echo $n
264
local://~ > let hot = get process | where pid == 1
local://~ > $hot | select pid name
pid  1
name systemd
```

At a terminal a single object is drawn as a record, labelled by its field names *(since v0.7)*;
a script, a pipe and `-c` draw the same value as a one-row table.

`$(…)` inside a string and `(…)` around a pipeline are the same capture at expression scale:
`echo "one is $(echo pid-1)"` prints `one is pid-1`, `let s = (printf hello)` binds `hello`.
What a capture collects from a program is bounded by `limits.command_capture_bytes` (256 MiB by
default, since v0.6.4); a program that writes more is refused with `resource.byte_limit`.

**Functions are called as commands.** Parameters go in parentheses and should carry a type,
because an untyped parameter arrives as a word:

```text
local://~ > fn double(n: Int) { ($n * 2) }
local://~ > double 4
VALUE
8
local://~ > fn twice(n: Int = 1) { ($n * 2) }
local://~ > twice
VALUE
2
local://~ > fn top() { get process | sort memory desc | take 1 }
local://~ > top | select pid name
pid  7637
name claude-desktop
```

A function shadows a program of the same name (`fn ls() { echo shadowed }; ls`), and
`resolve command double` reports `function`. Inside an expression only the built-ins `now()`,
`age(t)` and `between(t, from, to)` can be called; `echo (double(4))` is refused with
`resolve.command_not_found` and `no function to call`.

**Aliases expand once, and `explain` shows the expansion:**

```text
local://~ > alias ll = get dir --all
local://~ > ll | count
VALUE
2
local://~ > explain ll
  `ll` is an alias for `get dir --all` — step 3 of the resolution order; explaining the expansion
PIPELINE
1. get dir --all
```

**`now()` and timestamp literals** make time-based filtering real:

```text
local://~ > let t = (now()); echo $t
2026-12-06T13:42:04.917588474Z
local://~ > get file /etc/hostname | where modified < now() - 7d | select path
PATH
/etc/hostname
local://~ > get file /etc/hostname | where modified > 2026-01-01T00:00:00Z | select path modified
PATH           MODIFIED
/etc/hostname  2026-08-18 11:00:30 +02:00
```

**`each` takes a block**, with `@` bound to the current value:

```text
local://~ > echo "[1,2,3]" | from json | each { @ * 2 } | to json
[2,4,6]
local://~ > get process | take 3 | each { @.pid } | to json
[1,2,3]
```

**`NAME=value cmd`** is scoped to that one command, exactly as in bash.

## The sharp edges, plainly

**`let` inside a block rebinds an enclosing binding; a name first bound in a block stays
local** (ADR-0119). So a counter works, and a temporary does not leak:

```text
local://~ > let i = 0; while $i < 3 { echo $i; let i = $i + 1 }; echo "end $i"
0
1
2
end 3
local://~ > if true { let inner = 5 }; echo "[$inner]"
[]
```

A `for` variable, `each`'s `@`, a function's parameters and a `catch` name are always fresh in
their own block and shadow an outer name.

**A function between two stages reads the stream through its body** (since v0.6.3, ADR-0951).
The call feeds what arrives into the first stage of the body, value by value, and the body's
output flows on into the stages after the call. Nothing is collected on the way, and a body built
on `each { … }` streams as one built on `where` does (ADR-0950):

```text
local://~ > fn big() { where memory > 100MiB }
local://~ > get process | big | sort memory desc | take 3 | select pid name memory
    PID  NAME                MEMORY
2619172  cargo-deb         1.05 GiB
2618993  cargo-deb       959.88 MiB
   7637  claude-desktop  453.37 MiB
local://~ > fn doubled() { each { @ * 2 } }
local://~ > echo "[1,2,3]" | from json | doubled | to json
[2,4,6]
```

The rule is about the body, and it is checked before anything runs: the body must be one
pipeline whose first stage reads a stream. A body that starts by producing values of its own, or
with a program, is refused by name:

```text
local://~ > fn top() { get process | sort memory desc | take 1 }
local://~ > get process | top
ono: error: Ono-Sendai-E0201 type.mismatch `top` cannot read the stream in front of it: `get` produces values of its own and reads no input stream
  help: a function between two stages reads its input through its body, which must be one pipeline whose first stage reads a stream — `fn top() { where … }` (ADR-0951); `top` is where the stream arrives
```

At the head of a pipeline the same `top` is a producer (`top | select pid name`), and
`explain "get process | big | count"` names the call as a user function and says that it streams.

## What does work well

Straight-line pipelines, control flow over literals, exit statuses and structured errors:

```ono
#!/usr/bin/env ono
# health.ono — a real script that runs today

echo "failed units:"
get service | where state == "failed" | select name description

echo "filesystems over 90% full:"
get filesystem | where size > 0B | select target {pct: used / size} | sort pct desc | take 5

echo "top memory:"
get process | sort memory desc | take 5 | select pid name memory

echo "listening ports:"
get socket --listening | select local.port protocol | sort port
```

```ono
# json for something else to read
get service | where state == "failed" | select name state | to json > failed.json
```

## Exit status and error handling

```ono
get service nginx | count
if $status != 0 { echo "could not ask systemd" }
```

```ono
try {
    read file /etc/shadow
} catch err {
    echo "could not read it: $err.name"
}
```

```text
could not read it: io.permission_denied
```

`try`/`catch` catches a structured error as a value, and its fields answer: `$err.code` is
`Ono-Sendai-E0302`, `$err.name` is `io.permission_denied`, `$err.kind` is `permission`, and
`$err` printed whole reads `name: message`. Branch on the name or the code.

A mutation with any `failed` row exits 1, so `$status` agrees with the rows — and the rows are
still there to pipe:

```text
local://~ > stop process 4000000; echo "status=$status"
TARGET                  OPERATION         STATUS  CHANGED  DURATION
ono.process/1[4000000]  ono.process.stop  failed  false       241us
status=1
```

```ono
get service | where state == "failed" | restart service | where status == failed | count
```

## Determinism

Redirected and piped output is deterministic: no identity line, no colour, no cursor control,
no interactive view, no result footer and no progress line. A `view` stage in a script falls
back to plain rendering and leaves alone a terminal that is not there. The shell enforces this
as a rule.

Since v0.7 a pipe, a file and `ono -c` get **every** value: `render.table.max_rows` (1000 by
default) bounds only what a terminal shows. A script that relied on v0.6's cut to keep a file
short gets the whole result now; bound it with `take`. Errors on standard error read
`ono: error: <code> <name> <message>`, then labelled `target:`, `caused by:` and `help:` lines.
Match a failure by its code or its name (`catch e { $e.name }`), never by the whole line.

## When to use bash instead

When you have a script you cannot afford to port. Counted loops are fine in Ono — the `while`
counter above works — but Ono is best at *one good pipeline per line*, and a bash script that
shells out to `ono -c '…'` for the structured parts is still a completely reasonable design:

```bash
#!/bin/bash
failed=$(ono -c 'get service | where state == "failed" | select name | to text --field name')
for unit in $failed; do
    echo "restarting $unit"
    sudo ono -c "restart service $unit"
done
```

---

Next: [Help and Discovery](Help-and-Discovery).
