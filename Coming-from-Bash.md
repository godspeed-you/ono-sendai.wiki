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
process groups, signals, `Ctrl-C`, `Ctrl-Z`, `fg`, `bg`. `vim`, `htop` and `ssh` behave. `$?`
works, and `$status` is the same variable with a name you can say out loud.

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

### `$(…)` does not capture output

This is the one that will trip you first. In v0.2.0, `$(cmd)` inside a string substitutes the
command's *exit status*, and the command's output goes to the terminal:

```text
local://~ > let s = "$(echo hi)"
hi
local://~ > echo $s
0
```

Command substitution as you know it is not there yet, and neither is capturing a *pipeline's*
values into a variable:

```text
local://~ > let n = get process | count
VALUE
468
local://~ > $n
VALUE
0
```

The pipeline ran, printed its result, and `$n` got the exit status. Parentheses around an
**expression** do give you a value, which covers arithmetic and little else:

```text
local://~ > echo (1 + 2)
3
```

So in v0.2.0, treat pipelines as things that *produce output*, not as things that produce
values you can stash. Keep the whole computation in one pipeline — which is how the shell wants
you to write anyway.

### No `VAR=value cmd` prefix

```text
local://~ > FOO=bar env
ono: Ono-Sendai-E0101 command not found: FOO=bar
```

Prefix assignments are not in the grammar. Use `set env FOO = bar` for the session, or the
`env` program for one command: `env FOO=bar some-command`.

### No `alias`, no callable functions (yet)

`fn` parses and `alias` does not exist at all. You can declare a function; you cannot call one.
The shell says so plainly rather than pretending:

```text
local://~ > fn double(n) { $n * 2 }
local://~ > echo (double(4))
ono: Ono-Sendai-E0101 no function to call at 6..14
  user functions arrive with the module system of spec §19.6
```

Keep your helper shell functions in bash for now. See
[What Is Not Built Yet](What-Is-Not-Built-Yet).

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
ono: Ono-Sendai-E0101 command not found: nonesuch
```

Bash runs `cat`, produces empty output, and exits 0 — so a typo in stage one silently succeeds.
Ono refuses the whole pipeline before any of it runs.

### Structured values do not become text by accident

Piping objects straight into a foreign program is a type error with the fix in the message,
not a table the receiving program would have to parse back:

```text
get process | to json | jq '.[0].name'
get process | select pid name | to csv > procs.csv
```

And in the other direction you say when text becomes structure:

```text
curl -s https://example.com/api | from json | where status == "open"
```

## The translation table

| You would type | Ono |
|---|---|
| `ps aux` | `get process` |
| `ps aux \| grep nginx` | `get process \| where name ~= /nginx/` |
| `ps aux --sort=-rss \| head -10` | `get process \| sort memory desc \| take 10` |
| `pgrep -u root \| wc -l` | `get process \| where user.name == "root" \| count` |
| `kill 1234` | `stop process 1234` |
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
| `mount` | `get mount` |
| `df -h` | `get filesystem` |
| `id` / `getent passwd` | `get user` |
| `env` | `get env` |
| `export FOO=bar` | `set env FOO = bar` |
| `unset FOO` | `remove env FOO` |
| `watch -n1 'ps aux'` | `watch process --every 1s` |
| `lsof -p 1` | `trace process 1` |
| `type ls` | `explain ls` |
| `man`-ish | `help get process` |

Commands in that table are the ones that actually run in v0.2.0. Several obvious neighbours —
`read file`, `write file`, `copy file`, `remove file`, `resolve dns`, `test port` — are declared
but not implemented, so keep using `cat`, `cp` and `rm`. They work fine; they are just text.

## Things to keep in bash for now

- Your prompt customisation, completions and `.bashrc` logic. Ono's config file is a different
  language and, in v0.2.0, a much smaller one. [Configuration](Configuration)
- Anything that needs command substitution or callable functions.
- Scripts you cannot afford to port. `#!/bin/bash` keeps working, and `ono` runs them like any
  other program.

## Things worth stealing immediately

- `explain <anything>` before you run it.
- `get process | view table`, arrows, Enter, leave, then `@ | inspect`.
- `watch process` instead of `watch -n1 ps aux`, because rows update rather than the screen
  flashing.
- `trace process <pid>` the next time you want to know what a process has open.

---

Next: [The Language](The-Language) for the rules behind all of this, or
[Recipes](Recipes) if you would rather learn by stealing.
