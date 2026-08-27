# Running Unix Programs

Ono is a shell first and an object pipeline second. Everything you already do with external
programs keeps working, and the parts that changed changed for a reason.

## Running things

```text
ls -la /etc
git log --oneline
cargo build --release
./build.sh
/usr/bin/env
```

A head containing `/` is a path and is never searched on `PATH`, exactly as everywhere else.
`exec:name` forces the `PATH` lookup when a native command would otherwise claim the word:

```text
exec:sort < unsorted.txt
ono:sort                    # the transform, forced the other way
```

Before spawning, Ono looks at the file: a `#!` line or ELF magic goes straight to the kernel,
text without a shebang goes through `/bin/sh` (as `execvp` would), and a binary that is neither
fails with status 126 and a structured error *without* spawning. The check happens in the
parent, because after `fork` the child can do nothing but exit with a number.

## Pipes

```text
git log --oneline | grep fix | head -20
yes | head -2
cat access.log | awk '{print $1}' | sort | uniq -c
```

Adjacent external stages are handed to the process layer as one unit, joined by real `pipe(2)`
pairs. `yes | head -2` produces a genuine `SIGPIPE`. Nothing is emulated and nothing is buffered
through the shell.

Mixing native and external stages is fine — see [Pipelines](Pipelines) for the rules at the
seam, and remember `to json` in one direction and `from json` in the other.

## Redirection

```text
cmd > file        truncate
cmd >> file       append
cmd < file        stdin
cmd 2> err.log    stderr
cmd 2>&1          duplicate a descriptor
```

The descriptor prefix must touch the operator: `2>`, never `2 >`. Redirections exist only on
words-mode stages, which are exactly the stages that produce bytes — a structured pipeline has
to pass through `to` before it can reach a byte sink.

## Jobs and signals

```text
local://~ > sleep 30 &
[%1]
local://~ > jobs
[%1] running /usr/bin/sleep 30
local://~ > fg
```

`&` detaches, `jobs` lists, `fg` and `bg` move things around, Ctrl-Z stops the foreground job,
Ctrl-C interrupts it. Process groups and terminal ownership are handled properly, so
full-screen programs behave:

```text
vim notes.md
htop
ssh prod-db
less /var/log/syslog
```

`kill %1` signals a job by its number, and a pipeline with native stages can be backgrounded
like any other — it shows up in `jobs` and in `get job` as a `native` job:

```text
local://~ > sleep 30 &; kill %1; jobs
[%1]
[%1] done /usr/bin/sleep 30

local://~ > get process | count &; get job | select id kind state
[%1]
ID  KIND    STATE
1   native  running
```

There is no `wait` builtin; `fg %N` brings a job forward and collects it.

Ctrl-C on a native pipeline exits 130 and cancels cleanly: the cancellation propagates through
the stream and stops the provider, so a detached `watch` nobody reads does not keep a netlink
socket open forever.

## Environment for one command

The prefix assignment works the way your fingers expect, and it is scoped to that one command:

```text
local://~ > FOO=bar env | grep FOO
FOO=bar
local://~ > get env FOO | count
VALUE
0
```

For the whole session, `set env FOO = bar`.

## What text does when it arrives

External stdout enters the value system as bytes, and undecodable bytes are never lost. Text
from a foreign program is *text* — Ono will not invent a schema out of somebody's stdout. When
you want structure, you ask for it:

```text
curl -s https://example.com/api | from json | where status == "open"
podman ps --format json | from json | select Names State
```

And stderr stays stderr. Native commands report structured errors on their own channel; the
two never get shuffled together.

## Exit status

```text
local://~ > false
local://~ > echo $status
1
local://~ > true && echo yes
yes
local://~ > false || echo no
no
```

`$?` is the same variable, kept because your fingers already know it. An external program's own
status passes through untranslated — including 126, 127 and 128+N when the program chose them
itself. Full table in [Errors and Exit Codes](Errors-and-Exit-Codes).

---

Next: [Context and Navigation](Context-and-Navigation).
