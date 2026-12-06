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
exec:sort unsorted.txt      # the program on PATH
ono:sort                    # the transform, forced the other way
```

Hand `sort` its file as an argument: a redirected `sort < file`, with or without `exec:`, is
refused with a parse error (E0001) in this build, because `sort` is read as an expression-mode
head before the prefix is considered. `cat unsorted.txt | sort` works too:

```text
local://~ > exec:sort < unsorted.txt
ono: error: Ono-Sendai-E0001 parse.syntax a stage whose arguments are expressions cannot be redirected (line 1, column 11)
  exec:sort < unsorted.txt
            ^
  help: serialize the stream first, then redirect: `| to text > file`
```

Before spawning, Ono looks at the file: a `#!` line or ELF magic goes straight to the kernel,
text without a shebang goes through `/bin/sh` (as `execvp` would), and a binary that is neither
fails with status 126 and a structured error *without* spawning. The check happens in the
parent, because after `fork` the child can do nothing but exit with a number.

A file some process still holds open for writing — a script your editor is saving, a binary a
build is still linking — is busy, and says so *(since v0.6.4)*. The status stays 126, and the
error names the file:

```text
local://~/tree > ./build.sh
ono: error: Ono-Sendai-E0305 io.busy running /home/operator/tree/./build.sh: Text file busy (os error 26)
```

Run it again once the writer has closed it.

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

A program gets the terminal as it would under any other shell *(since v0.7)*: the line editor's
raw mode and bracketed paste are released before it starts, and it inherits `TERM`, `COLORTERM`,
`COLUMNS` and `LINES` as the session has them — Ono invents none. `--plain`, `--no-color` and
the `render.*` settings shape Ono's own output; a program that should go plain needs `NO_COLOR`,
which it inherits. When the program ends, Ono puts back the cursor, the keypad and mouse and
focus reporting before the next prompt, also after a program an `apply` ran. If a program left
more behind, `set terminal sane` restores the rest: the main screen, bracketed paste, autowrap,
the attributes, the character set, insert mode, reverse video and the scroll region (`help set
terminal` has the full list). It clears nothing, which stays the work of `reset(1)`, and it fails
with `io.busy` where the terminal belongs to another process group.

In [The Deck](The-Deck) *(new in v0.8)* programs get the real terminal too: `vim` and `less`
take the screen and return you straight to the Deck, and a program that leaves output on the
screen (`ls`, `git status`, `cat`) is followed by `press any key to go back to the Deck`.

`kill %1` signals a job by its number, and a pipeline with native stages can be backgrounded
like any other — it shows up in `jobs` and in `get job` as a `native` job, and `kill %N` ends
that one too:

```text
local://~ > sleep 30 &
[%1]
local://~ > kill %1
local://~ > jobs
[%1] done /usr/bin/sleep 30

local://~ > get process | count &; get job | select id kind state
[%1]
ID  KIND    STATE
 1  native  running
```

The job table learns of the signal's effect a moment later: written on one line,
`sleep 30 &; kill %1; jobs` can still show the job as `running`.

A line that holds a block, a function call or a program between native stages backgrounds too
(since v0.6.3, ADR-0952), and since v0.6.4 every backgrounded line runs with an evaluator of its
own: `get process | each { @.pid } &` or `my_function &` never reads the terminal, keeps its
rebindings to itself, and hands its output and status to `fg %N`. A job's relative paths mean
the directory it was started in, whatever the foreground does with `cd` afterwards; what it keeps
is bounded by `limits.command_capture_bytes` (256 MiB); and every job ends with the shell —
`SIGTERM`, then `SIGKILL` after one bounded grace period. A program meant to outlive the shell
belongs to a service manager (`systemd-run --user …`). [Processes](Processes#jobs) shows a
session. Two more rules:

- **A job does not change directory** (ADR-0955). The shell has one working directory and the
  job shares it, so `cd`, `enter <dir>` and a restoring `leave` inside a job are refused with
  `type.mismatch`. Change directory first, or give the program its directory
  (`make -C <dir>`, `sh -c 'cd <dir> && …'`). In 0.8.0 a bare `cd <dir> &` still runs in the
  foreground and moves the shell.
- **Ctrl-Z on a program fed by a native stream** — `… | to jsonl | less` — stops the program and
  files the line as a stopped job, and the prompt comes back (ADR-0956). Ctrl-Z on a native job
  brought forward with `fg` does nothing in 0.8.0; Ctrl-C ends it.

There is no `wait` builtin; `fg %N` brings a job forward and collects it. For a native job write
the number: a bare `fg` can answer `there are no jobs` while `jobs` lists one, and `bg %N` does
not find a native job.

### When the reader leaves: 141

A program that stops reading — `head`, a pager you quit, a FIFO whose reader closes — ends the
line feeding it with status 141, `128 + SIGPIPE`, and the shell carries on with the next
statement. The shell itself exits 141 only when its own standard output is gone:

```text
$ ono -c 'watch process --every 1s | select kind | to jsonl' | head -1; echo "${PIPESTATUS[0]}"
{"kind":"snapshot"}
141
```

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

External stdout enters the value system as bytes, and undecodable bytes are never lost. Ono
guesses no schema out of somebody's stdout. What it does know is a short list of familiar tools
whose machine-readable forms are documented: `ps`, `df`, `stat`, `find`, `ss`, `ip`, `lsblk`,
`findmnt`, `lsns`, `lsof`, `journalctl`, `systemctl`, `git status`, `git log` and `curl`. When a
typed stage follows one of them, its declared adapter rewrites the invocation into that form and
decodes the records:

```text
local://~ > df | take 2
SOURCE     TYPE         SIZE        USED   AVAILABLE  TARGET
tmpfs      tmpfs   12.16 GiB    1.85 MiB   12.16 GiB  /run
/dev/sda2  ext4   392.12 GiB  156.80 GiB  218.08 GiB  /
provenance: adapted from /usr/bin/df by org.ono.compat.coreutils.df (lines, stable); see `inspect`
```

Printed straight to the terminal, `df` renders the same records as a table. Before a
byte-reading program like `grep`, or redirected into a file, it writes its usual text. `raw df`
guarantees the bytes, `adapt df` demands the records or fails, and
`explain df | …` shows the rewritten argv. A decoded field is text from outside and is drawn
inert: a control character in a commit subject or a file name shows as a visible escape such as
`\u{1b}`, never reaches the terminal as a command *(since v0.7)*.
[External Command Adapters](External-Command-Adapters) has the details. For every other program
you ask for structure yourself:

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
