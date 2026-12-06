# Coming from Bash

Ono is not POSIX-compatible and does not pretend to be. That sounds worse than it is: almost
everything your hands do all day still works, and the things that changed mostly changed
because they were bugs waiting to happen.

## What works exactly as you expect

```text
ls -la /etc
git log --oneline | grep fix
cargo build 2> errors.log
cat < input.txt
echo hi >> log.txt
sleep 30 &
jobs
fg
cd /var/log
pwd
exit 3
true && echo yes
false || echo no
echo one; echo two
echo *.txt
echo ~/projects
echo My\ Documents
```

External programs, real `pipe(2)` between them, PTY allocation for full-screen software,
process groups, signals, `Ctrl-C`, `Ctrl-Z`, `fg`, `fg %N`, `bg`. `vim`, `htop` and `ssh` behave.
`$?` works, and `$status` is the same variable with a name you can say out loud.

## What changed, and why you will forgive it

### A variable is one argument. Always.

```text
local://~ > let f = "My Documents"
local://~ > printf "[%s]\n" $f
[My Documents]
```

In bash that prints two lines and eventually eats somebody's data. In Ono a variable's
*content* can never change a command's *structure*: no word splitting, no re-globbing, no
`"$@"` versus `$@` folklore. When you genuinely want several arguments, use a list, because a
list *is* several values:

```text
local://~ > let f = ["a", "b"]
local://~ > printf "[%s]\n" $f
[a]
[b]
```

Globs still glob when you type them — `echo *.txt` does what it always did. They just do not
happen a second time, invisibly, inside a variable.

### `$(…)` captures output, and `let` captures values

Command substitution works the way your fingers expect, and it is the same thing as a
parenthesised pipeline:

```text
local://~ > let s = "$(echo hi)"
local://~ > echo $s
hi
local://~ > echo "one is $(echo pid-1)"
one is pid-1
local://~ > let s = (printf hello)
local://~ > echo $s
hello
```

What bash cannot do is the interesting part: `let` binds a pipeline's *values*, not its text,
so the objects survive the round trip:

```text
local://~ > let n = get process | count
local://~ > echo $n
264
local://~ > let hot = get process | where pid == 1
local://~ > $hot | select pid name
pid  1
name systemd
```

Nothing was printed when `let` ran; the pipeline's stream became the binding. Parentheses
around an expression are the same idea at expression scale: `echo (1 + 2)` prints `3`.

### `VAR=value cmd` works, and is scoped to that command

```text
local://~ > FOO=bar printenv FOO; printenv FOO; echo "after=$status"
bar
after=1
```

The prefix assignment reaches only the command it is written on. Use `set env FOO = bar` for
the session.

### `alias` and functions

Both exist, and both resolve before native commands and `PATH`:

```text
local://~ > alias ll = get dir --all
local://~ > ll | count
VALUE
2
local://~ > fn double(n: Int) { ($n * 2) }
local://~ > double 4
VALUE
8
local://~ > fn top() { get process | sort memory desc | take 1 }
local://~ > top | select pid name
pid  7637
name claude-desktop
```

Two things differ from bash. A function is called *as a command* — `double 4`, not
`double(4)`; the calls an expression accepts are the three built-ins `now()`, `age(t)` (how
long ago an instant was) and `between(t, from, to)`. And an untyped parameter arrives as a
word, so `fn double(n) { ($n * 2) }` fails with `type.mismatch cannot multiply string and
int` — type the parameter (`n: Int`) when you mean a number. A function can start a pipeline, end
one, and stand between two stages: `get process | big | count` with `fn big() { where memory >
100MiB }` streams through the body. The body has to begin with a stage that reads a stream; one
that does not is refused with E0201 before anything runs. See [Scripting](Scripting).

### `<` and `>` mean two things, and the shell knows which

On an external command or a native `get`/`set`-style command, `<` `>` `>>` are redirections,
exactly as always. Inside `where`, `select`, `sort` and the other transforms, they are
comparisons:

```text
cargo build > build.log            # redirection
get process | where memory > 1GiB  # comparison
```

The rule is decided by the head word, before anything is resolved, so there is never an
ambiguous case. [The Language](The-Language) calls this *argument modes* and it is the single
idea that makes the rest of the syntax stay simple.

### A pipeline that cannot be built runs nothing

```text
local://~ > nonesuch | cat
ono: error: Ono-Sendai-E0101 resolve.command_not_found command not found: nonesuch
  help: no keyword, native command or executable on PATH answers to this name
```

Bash runs `cat`, produces empty output, and exits 0 — so a typo in stage one silently succeeds.
Ono refuses the whole pipeline before any of it runs.

Every error has that shape *(since v0.7)*: `ono: error:`, the stable code, the name a script
catches (`catch e { $e.name }`), the message, and then only the labelled lines the error carries —
`target:`, one `caused by:` per cause, `help:`.

### Jobs end with the shell

`sleep 30 &` and `jobs` work as you expect, and every backgrounded line is a job — a native
pipeline as much as a program — with an evaluator of its own (since v0.6.4). Two things differ
from bash. A job's relative paths mean the directory it was started in, so a `cd` in the
foreground does not move it. And every job ends with the shell: on `exit`, end of input,
`SIGHUP` or `SIGTERM`, each process group gets `SIGTERM`, then `SIGKILL` after one bounded grace
period. There is no `disown`; a program meant to outlive the shell belongs to a service manager
(`systemd-run --user …`). A job that ended unsuccessfully reads `failed` in `jobs`, `get job` and
the prompt *(since v0.7)*.

### A pasted newline does not run the line

A paste lands on the command line and waits for Enter *(since v0.7)*, newlines included; Ctrl-C
discards it. A newline hidden in something you copied from a web page, or a paste end forged
inside the pasted text, runs nothing you have not seen.

### Structured values do not become text by accident

Piping objects straight into a foreign program is a type error with the fix in the message,
not a table the receiving program would have to parse back:

```text
get process | to json | jq '.[0].name'
get process | select pid name | to csv > procs.csv
```

In the other direction, the familiar tools come to you. When a typed stage follows `ps`, `df`,
`ss`, `ip`, `lsblk`, `findmnt`, `journalctl`, `systemctl`, `git log` and a handful of others —
or when they print straight to the terminal — a declared adapter runs them in their
machine-readable form and the shell gets records:

```text
local://~ > ps aux | sort memory desc | take 3 | select pid name memory
   PID  NAME                MEMORY
  2329  gnome-shell     350.35 MiB
  3595  claude-desktop  346.22 MiB
855671  2.1.286         339.75 MiB
```

At the terminal, `ps aux` therefore draws an Ono table. Followed by `grep`, or redirected into a
file, it writes exactly the text you know, and `raw ps aux` gives you that text anywhere.
`explain ps aux | count` names the adapter.
[External Command Adapters](External-Command-Adapters) lists them. For any other program you
say when text becomes structure:

```text
curl -s https://example.com/api | from json | where status == "open"
```

## The translation table

| You would type | Ono |
|---|---|
| `ps aux` | `get process` — or `ps aux` itself, which turns typed before a typed stage |
| `ps aux \| grep nginx` | `get process \| where name ~= /nginx/` |
| `ps aux --sort=-rss \| head -10` | `get process \| sort memory desc \| take 10` |
| `pgrep -u root \| wc -l` | `get process \| where user.name == "root" \| count` |
| `kill 1234` | `stop process 1234` |
| `kill -TERM 1234` from a pipeline | `get process 1234 \| send signal SIGTERM` |
| `kill -9 1234` | `kill process 1234 --signal SIGKILL` |
| `ls -la /etc` | `get dir /etc --all` |
| `find /etc -name '*.conf'` | `find file /etc --name "*.conf"` |
| `stat /etc/hostname` | `get file /etc/hostname \| inspect` |
| `du`-ish totals | `get file /var --recursive \| each size \| reduce ($acc + @) --initial 0B` |
| `ss -ltnp` | `get socket --listening` |
| `ip addr` | `get interface` |
| `ip route` | `get route` |
| `ip neigh` | `get neighbor` |
| `systemctl list-units --type=service` | `get service` |
| `systemctl restart nginx` | `restart service nginx` |
| `systemctl status nginx` | `get service nginx \| inspect` |
| `cat file` | `read file file --encoding utf-8` |
| `cp a b` / `mv a b` / `rm a` | `copy file a b` / `move file a b` / `remove file a` |
| `chmod 600 f` | `set file f --mode 0600` |
| `tail -f app.log` | `tail file app.log` |
| `mount` | `get mount` |
| `df -h` | `get filesystem`, or `df \| where available < 10GiB` |
| `id` / `getent passwd` | `get user` |
| `lsblk` | `get device --kind block` |
| `journalctl -p err` | `get log --level error` |
| `journalctl -f` | `tail journal` |
| `getent hosts x` / `dig x` | `resolve dns x` |
| `nc -z host 22` | `test port host 22` |
| `env` | `get env` |
| `export FOO=bar` | `set env FOO = bar` |
| `unset FOO` | `remove env FOO` |
| `watch -n1 'ps aux'` | `watch process --every 1s` |
| `lsof -p 1` | `trace process 1` |
| `type ls` | `explain ls` |
| `man`-ish | `help get process` |
| `type ls` | `resolve command ls` |
| `look` (util-linux) | `exec:look` — the bare name is Ono's |
| wondering what is on port 8080 | `find place --where local.port == 8080` |
| `ss -ltnp` then `lsof` then `ps` to trace one connection | `find place --where local.port == 8080 \| take 1 \| enter`, then `follow process` |
| `apt update` | `get package-source \| refresh package-source` (`--dry-run` shows the command it would run) |
| `apt install --only-upgrade curl` | `set package curl --latest` (as root; `plan set package curl --latest` shows it first) |
| `snapper create` / `zfs snapshot` before a risky change | `plan <the change>`, then `protect` — Ono takes the snapshot the plan calls for |
| `snapper undochange` / `zfs rollback` | `recover <plan>`, then `apply` the recovery plan |

Every command in that table runs in this build. `cat`, `cp` and `rm` still work too; they are
just text. The last two rows are the change workflow, explained in
[Changing Things](Changing-Things); `follow process` answers for listeners whose owner you may
inspect, and a root-owned one says `permission denied` on the exit.

## The three name collisions

Ono takes exactly three names that mean something else in a Unix session, and it is deliberate
about all three (ADR-0124):

| Name | In Ono | The Unix program |
|---|---|---|
| `look` | describe where you are | still there, as `exec:look` |
| `find` | **unchanged** — findutils | the spatial search is `find place`, beside `find file` |
| `enter` | move into a place or push a context frame | no collision |

`look` is the one to know, because `look(1)` is a real util-linux program and a script that
expects a word list will get a place description instead.

## Things to keep in bash for now

- Your `.bashrc` logic. Ono's config file is a different language. You *can* pick a theme
  (`theme.name`), turn the branch segment off (`prompt.vcs`) and choose how the directory is
  spelled (`prompt.path`: `smart`, `full` or `name`), but the shape of the prompt is not yours to
  write yet. `NO_COLOR` removes colour and keeps the layout; `ono --plain` gives the plain look
  and keeps the line editor. [Configuration](Configuration)
- Scripts you cannot afford to port. `#!/bin/bash` keeps working, and `ono` runs them like any
  other program.

## Things worth stealing immediately

- `explain <anything>` before you run it.
- Tab twice. The second Tab opens a guidance region under the line *(new in v0.7)*: the command's
  usage, its input and output types, whether it mutates and at what risk, then the candidates with
  their kind, type and description. Esc leaves the line as it was.
  [First Five Minutes](First-Five-Minutes) shows one.
- `get process | view table`, arrows, Enter, leave, then `@ | inspect`.
- `watch process` instead of `watch -n1 ps aux`, because rows update rather than the screen
  flashing.
- `trace process <pid>` the next time you want to know what a process has open.
- `let hot = get process | where memory > 1GiB` and then `$hot | …` — a variable that holds
  processes, not the text of a table.
- `look` on a machine you have just logged into, and `find place --where local.port == 8080`
  when you know a port and nothing else. [Spatial Navigation](Spatial-Navigation)

---

Next: [The Language](The-Language) for the rules behind all of this, or
[Recipes](Recipes) if you would rather learn by stealing.
