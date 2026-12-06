# The Language

Ono's grammar is small on purpose. There is one shape for commands, one shape for pipelines,
and one genuinely clever idea — *argument modes* — that removes the ambiguity every other
shell papers over with quoting rules.

## The canonical shape

```text
<verb> <target> [selector] [arguments] [options]
```

```text
get process
get process 4419
get service nginx
restart service nginx
get file ./src --recursive
```

Verbs are a curated vocabulary of 80 words (`help verbs`); targets are the 76 nouns
(`help targets`). A module reuses an existing verb whenever the meaning matches, which is why
you can guess `stop service` correctly after learning `stop process`.

## Pipelines

```text
producer | transform | transform | consumer
```

```text
get process | where memory > 1GiB | sort memory desc | take 10
```

Plus the operators you already know:

```text
cmd &&  other     run other only if cmd succeeded
cmd ||  other     run other only if cmd failed
cmd ;   other     two statements
cmd &             detach into a job — a program, a block, a function call or a whole pipeline
```

Every backgrounded line is a job with an evaluator of its own (since v0.6.4): its relative paths
mean the directory it started in, `fg %N` collects its values once with its status, and every
job ends with the shell. [Scripting](Scripting) has the details.

## Argument modes — the one idea to internalise

Every head word is either a **words-mode** head or an **expression-mode** head, and which one
it is is known from the word alone, before any registry is consulted.

**Words mode** — external commands, native `verb target` commands, and `to` / `from` /
`format`. Bare words are word atoms and keep their source text. `<` `>` `>>` are redirections.

```text
cargo build > build.log
get file ./src --recursive
```

**Expression mode** — `where select sort group take skip each reduce count measure join diff`
and the statement heads `if while let return match` (plus `elif` and `until`, which are
reserved). Bare identifiers are field paths, so nothing needs quoting. `<` and `>` are
comparisons and there is no redirection.

```text
get process | where memory > 1GiB | sort memory desc | select pid name
```

Order matters in that line for a reason of its own: `select pid name` keeps two fields, so a
`sort memory` after it finds no `memory` to sort by and answers `type.unknown_field`.

That is why `sort memory desc` needs no quotes and `where memory > 1GiB` is not trying to write
a file called `1GiB`. The editor can also colour a line correctly while you are still typing it,
because the decision never depends on what a name resolves to.

Crossing between the two:

```text
echo (1 + 2)                   # a parenthesised expression inside a words-mode argument
where name == "systemd"        # a quoted string is a word wherever a word is expected
```

A *pipeline* inside those parentheses is its values: `echo (get process | count)` prints the
count, and `"$(echo hi)"` inside a string is the same capture spelled the bash way.

## Expressions

Operators, loosest first:

| Precedence | Operators |
|---|---|
| 1 | `or` |
| 2 | `and` |
| 3 | `==` `!=` |
| 4 | `<` `<=` `>` `>=` |
| 5 | `in` `not in` `~=` `!~=` |
| 6 | `+` `-` |
| 7 | `*` `/` `%` |
| 8 | `not x` `-x` |
| 9 | `.` `?.` `[…]` `(…)` |

```text
get process | where memory > 1GiB and user.name != "root"
get process | where name ~= /postgres|redis/
get process | where pid in [1, 2, 3]
get process | where not (state == "sleeping")
```

`~=` is a regex match, and regexes are always explicit — `/…/` with optional `i`, `m`, `s`, `x`
flags. Nothing is ever *implicitly* a pattern.

`?.` is null-safe field access: it yields `null` where `.` would fail.

## Literals

```text
42   -7   0x1f   0b1010   1_000_000        integers (no octal)
1.5  2.5e-3                                floats
"double quoted, with \n escapes and $vars"
'raw, no escapes, no interpolation'
/regex/i
true  false  null
[1, 2, 3]                                  a list
{name: "x", port: 80}                      a record
127.0.0.1   ::1                            IP addresses, where an operand is expected
```

A `{ … }` is a record when the first token after the brace is `name:`; otherwise it is a block.
One token of lookahead, no ceremony.

### Units are part of the value

A number with a suffix glued to it is a semantic scalar. The suffix must touch the number:
`512MiB` is one token, `512 MiB` is two.

| Dimension | Suffixes |
|---|---|
| byte size | `B` `KiB` `MiB` `GiB` `TiB` `PiB` and `KB` `MB` `GB` `TB` `PB` |
| duration | `ns` `us` `ms` `s` `m` `h` `d` `w` |
| ratio | `%` |

```text
local://~ > echo (1GiB == 1024MiB)
true
local://~ > echo (1GB == 1000MB)
true
local://~ > get process | where memory > 10s
ono: error: Ono-Sendai-E0203 type.invalid_unit cannot compare bytesize and duration: incompatible units
  the same error for 308 more values
  target: ono.process/1 {pid: 1, started: 2026-12-05 15:18:54 +01:00}
```

Dimensions are checked when values meet, so the mismatch fails every row the comparison sees,
and the pipeline exits 1; the report names the first and counts the others. A misspelled field
is caught earlier, before anything runs, because the producer declared its fields.

The binary and decimal families are both accepted and are *not* the same thing, which is the
correct amount of pedantry for a systems tool. `m` is minutes; there is no month suffix,
because a month is not a fixed span of time and pretending otherwise causes incidents.

## Words mode in detail

### Escapes and quoting

```text
echo My\ Documents        # backslash carries the next character into the word
echo 'raw $notvar'        # single quotes: no escapes, no interpolation
echo "cooked $HOME"       # double quotes: escapes and interpolation
```

### Expansion order

Tilde, then variables, then globs — each applied to the result of the previous step, and each
applied only to the word's own source text.

```text
local://~ > echo ~/projects
/home/operator/projects
local://~ > echo *.txt
notes.txt report.txt
```

### A variable is one argument

```text
local://~ > let f = "My Documents"
local://~ > printf "[%s]\n" $f
[My Documents]
```

No word splitting. No second round of globbing. A value's content cannot change a command's
structure — which removes an entire genre of shell bug and a decent share of shell injection.
A list splices into several arguments, because it genuinely is several values.

### Redirection

```text
cmd > file      cmd >> file      cmd < file
cmd 2> err.log  cmd 2>&1
```

The file descriptor prefix must touch the operator: `2>`, not `2 >`. Redirections exist only on
words-mode stages, which are exactly the stages that deal in bytes.

## Variables

```text
let limit = 1GiB
let name = "postgres"
```

`let` is the only binding form; rebinding is another `let`.

**`let` captures a pipeline's values.** Nothing is printed; the stream is the binding, and the
objects stay objects:

```text
local://~ > let hot = get process | where pid == 1
local://~ > $hot | select pid name
pid  1
name systemd
local://~ > let n = get process | count
local://~ > echo $n
264
```

`$NAME` resolves the shell binding first and the environment second; `$env.NAME` skips straight
to the environment.

```text
$status     the exit status of the last statement
$?          the same thing, kept because your fingers already know it
$env.PATH   an environment variable, explicitly
$args       a script's arguments
```

## Statements and control flow

The statement keywords are `let fn alias if else for while match try catch return break
continue use`; `elif` and `until` are reserved so that a later spelling cannot change what an
existing script means.

```text
let name = pipeline
fn name(param: Type = default) -> Type { … }
alias name = words …
if expr { … } else if expr { … } else { … }
for name in expr { … }
while expr { … }
match expr { pattern => { … }, … }
try { … } catch name { … }
return expr
break
continue
use module
# comment to end of line
```

Working examples:

```text
local://~ > if 2 > 1 { echo a } else { echo b }
a
local://~ > for x in [1, 2] { echo $x }
1
2
local://~ > match 2 { 1 => { echo one }, 2 => { echo two } }
two
local://~ > try { get file /nope } catch err { echo "handled" }
handled
```

`catch` binds the error as an ordinary value. Printed whole it reads `name: message`, and its
fields answer one by one:

```text
local://~ > try { get file /nope } catch err { echo $err; echo $err.code; echo $err.name }
io.not_found: /nope: No such file or directory
Ono-Sendai-E0301
io.not_found
```

Branch on `$err.name` or `$err.code`; the message is for people.

### Functions, `now()`, `age()`, `between()`, arithmetic

**A function is called as a command.** Parameters are declared in parentheses and should be
typed, because an untyped parameter arrives as a word:

```text
local://~ > fn double(n: Int) { ($n * 2) }
local://~ > double 4
VALUE
8
local://~ > fn top() { get process | sort memory desc | take 1 }
local://~ > top | select pid name
pid  7637
name claude-desktop
```

`echo (double(4))` is refused, and the refusal lists what an expression can call:

```text
local://~ > echo (double(4))
ono: error: Ono-Sendai-E0101 resolve.command_not_found no function to call at 6..15
  help: an expression can call `now()` takes 0, `age()` takes 1, `between()` takes 3; a user function is called as a command (spec §19.3, ADR-0070)
```

A function can open a pipeline (`top | select …`), close one, and since v0.6.3 stand between two
stages: `get process | big | count` feeds the stream into the first stage of `big`'s body, which
must be able to read one (`fn big() { where memory > 100MiB }`). A body that cannot is refused with
E0201 before anything runs (ADR-0951); [Scripting](Scripting) has the samples.

**`now()` is a timestamp, and timestamps are literals.** The specification's
`where modified < now() - 7d` runs:

```text
local://~ > echo (now())
2026-12-06T13:42:24.688770145Z
local://~ > get file /etc/hostname | where modified < now() - 7d | select path
PATH
/etc/hostname
local://~ > let when = 2026-01-01T00:00:00Z; $when | type | to json
[{"subject":null,"type":"timestamp","schema":null,"fields":null,"code":null}]
```

`type` answers an `ono.type-info/1` record (since v0.6.3), so `to json` carries every field the
schema declares, `null` ones included; `subject` names the command when `type` is asked about one
(`type get process`).

`age(t)` is `now() - t`, and `between(t, from, to)` asks whether an instant falls inside a
window, both ends included. An argument that is not an instant makes either answer unknown:

```text
local://~ > get file /etc/hostname | each (age(modified))
VALUE
47d 21h
local://~ > get file /etc/hostname | where (between(modified, now() - 3650d, now())) | select path
PATH
/etc/hostname
```

### Time as a coordinate

Besides the place you stand in, the session has an instant. `at -10m` moves it ten minutes
back (also `at 12:17`, an RFC 3339 timestamp, or `at event @e42`), every read that follows
answers from recorded evidence, and `now` returns. A single command takes the same selector as
`--at`: `get service --at -1h`. The selector resolves before the session moves; where no
source recorded that instant you get `temporal.not_recorded` (E1302) and stay where you were.
[Time and History](Time-and-History) explains the recorder and the evidence behind it.

**Arithmetic in statement position works.** `let i = $i + 1` adds; so does `"a" + "b"`.

```text
local://~ > let i = 1; let i = $i + 1; echo $i
2
local://~ > echo ("a" + "b")
ab
```

**Scoping (ADR-0119):** `let` inside a block rebinds an enclosing binding of the same name —
`let i = 0; while $i < 3 { let i = $i + 1 }; echo $i` prints `3` — while a name *first* bound
inside a block stays local to it (`if true { let inner = 5 }; echo "[$inner]"` prints `[]`).

## How a name resolves

A head word resolves in exactly this order, first match wins:

1. a language keyword or control form
2. a user function
3. an alias
4. a native command from the registry, including plugin contributions
5. the first executable hit on `PATH`
6. `resolve.command_not_found`, with edit-distance suggestions

You can force a step with a namespace:

```text
ono:get process      # native only
exec:ls              # PATH only
fn:helper            # user functions only
echo:emit            # a loaded KUANG/11 package
```

A forced namespace that does not resolve fails; it is never quietly retried elsewhere. A head
containing `/` is a path and never a namespace, so `./build.sh` and `/usr/bin/env` behave.

One extra rule keeps ordinary Unix work working: a native transform whose declared input is a
stream of *objects* only binds where objects actually reach it. So `printf 'b\na\n' | sort` is
the program `/usr/bin/sort`, and `get process | sort memory` is the transform. `ono:sort` forces
the transform either way.

`resolve command <word>` reports which step matched, as data:

```text
local://~ > fn hi() { echo hi }; resolve command hi
SPELLING  KIND      SUMMARY                            STABILITY
hi        function  a user function declared at 0..19  null
local://~ > alias hi = echo hello; resolve command hi
SPELLING  KIND   SUMMARY                    STABILITY
hi        alias  an alias for `echo hello`  null
local://~ > resolve command ls
SPELLING  KIND      SUMMARY                             STABILITY
ls        external  an external program at /usr/bin/ls  null
```

`explain <command>` prints the plan behind the match — the resolution order is reported by the
code, not merely documented next to it.

---

Next: [Values and Types](Values-and-Types), then [Pipelines](Pipelines).
