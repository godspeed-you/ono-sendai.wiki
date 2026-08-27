# Scripting

Ono scripts are the interactive shell written down. They are also, in v0.2.0, more limited than
the interactive shell feels — mostly because a value you cannot store is a value you cannot
build a program around. Read the constraints first and you will write something that works on
the first try.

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
ono: Ono-Sendai-E0701 `stop process` would act on 461 objects, which is more than the bulk
  threshold of 10
  nothing was changed. Write `--confirm` to act on all 461, or narrow the selection
```

Nothing was changed. A cron job that would have hung waiting for a TTY fails visibly instead,
which is the entire point. Pass `--confirm` when you mean it:

```ono
get process | where name == "worker" | stop process --confirm
```

## The constraints, plainly

**You cannot capture a pipeline's values.**

```text
let n = get process | count     # runs the pipeline, prints its output, binds $n to the status
```

There is no command substitution either — `$(cmd)` substitutes the exit status. So write one
pipeline that does the whole job rather than assembling intermediate variables.

**You cannot call a function.** `fn` parses; calling it reports
`no function to call`. Extract repeated logic into separate script files and run those.

**Arithmetic in statement position needs parentheses.** `let i = $i + 1` binds `$i` and drops
the rest. `let i = ($i + 1)` adds. Getting this wrong in a `while` loop produces an infinite
loop, so prefer `for x in [...]` over hand-rolled counters.

**Blocks in `each` do not run.** `each { … }` reports `E0402`. Use `each <expression>`, or a
`for` statement.

**There is no timestamp literal and no `now()`.** Time-based filtering is not available; sorting
by time is.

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
    get file /etc/shadow
} catch err {
    echo "could not read it"
}
```

`try`/`catch` catches a structured error as a value. The error is also reported on stderr, and
digging into its fields is unreliable in v0.2.0 — treat the binding as "it failed, here is the
message".

For mutations, remember that a `failed` ActionResult still exits 0 in this build. Check the
rows:

```ono
get service | where state == "failed" | restart service | where status == failed | count
```

## Determinism

Redirected and piped output is deterministic: no identity line, no colour, no cursor control,
no interactive view. A `view` stage in a script falls back to plain rendering rather than
trying to own a terminal that is not there. That is a rule the shell enforces, not a habit it
happens to have.

## When to use bash instead

Honestly: whenever you need functions, command substitution, or a loop with a counter. Ono's
scripting will grow — the contracts are written — but v0.2.0 is best at *one good pipeline per
line*. A bash script that shells out to `ono -c '…'` for the structured parts is a completely
reasonable design today:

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
