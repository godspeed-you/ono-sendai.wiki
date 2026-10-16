# Help and Discovery

Ono's help is generated from the same registries the shell dispatches from, so it cannot drift
from what the shell actually does. If `help` describes it, that description is the contract —
and every one of the 222 commands it describes runs (as of Ono 0.6.3).

## `help`

```text
local://~ > help
help  —  222 commands, 80 verbs and 72 targets — the shell's whole public surface

  get                      Obtain current objects or state.
  find                     Discover by search criteria or location.
  inspect                  Expose a detailed representation and its provenance.
  …
  changes                  Compare two instants and classify what is different.
  why                      Explain a state, an event or a field from registered causal rules.

SEE ALSO
  help verbs             every verb and what it means
  help targets           every target and what it denotes
  help capabilities      what a provider must be allowed to do
  help commands          every stable command
  help get process       one command in full
  help raw               the escape hatch that bypasses adaptation
  help adapt             force a program's output into values
  help spatial           moving through the system as a space
  help plugin-trust      what a KUANG/11 plugin can and cannot reach
  help permissions       what you grant a plugin, and what the broker grants
  help here              what the place you are standing in offers
```

The topics under SEE ALSO are pages of their own. `help raw` and `help adapt` are the two words
of the adapter layer ([External Command Adapters](External-Command-Adapters)); `help here` lists
what the place you are standing in offers, which changes as you move.

`help spatial` is the overview of the v0.4 command family, and `help find place` is the one to
reach for when you meant `find file` — see [Spatial Navigation](Spatial-Navigation).

One command in full:

```text
local://~ > help get process
get process  —  Enumerate or resolve processes.

SYNOPSIS
  get process [pid] [name] [--user <ref<ono.user/1>>] [--group <ref<ono.group/1>>] [--tree] [--sample <duration>] [--at <string>]

SELECTORS
  pid           int
                  Resolve one process by id, as in `get process 4419` (spec §6.1).
  name          string
                  Resolve processes whose name matches exactly.

OPTIONS
  --user        ref<ono.user/1>
                  Restrict to processes of one user.
  --group       ref<ono.group/1>
                  Restrict to processes whose effective group is this one.
  --tree        bool
                  Emit the parent/child structure rather than a flat stream.
  --sample      duration
                  Measure `cpu` over this interval instead of over each process's lifetime: the provider reads the CPU counters, waits, and answers the rate over exactly that window (ADR-0232). The invocation takes at least this long.
  --at          string
                  Evaluate at this instant without changing the session's coordinate — one of §4.4's five selector forms (v0.5 §4.5). It uses the same engine `at` does; there is no second historical code path.

TYPES
  input         null
  output        stream<ono.process/1>
  streaming     yes

SAFETY
  privilege     none
  capability    process.list  Enumerate processes and their metadata.
  risk          read
  provider      linux.procfs

CONTRACT
  id            ono.process.get
  origin        core
  stability     stable
  phase         C

EXAMPLES
  get process
  get process 4419
  get process | where cpu > 20
  get process --sample 500ms | where cpu > 20

RELATED
  enter process  get assistant  get audit  get capability  get client-key  get command  get config  get connection
```

The **SAFETY** block is the one people skip and shouldn't: privilege, the provider capability
required, and the risk class (`read`, `observe`, `mutate`, `destructive`) before you run
anything. `--at` appears on the read-only commands that declare it, since v0.5 — it asks the same
question of an earlier instant ([Time and History](Time-and-History)). The `origin` line in CONTRACT says who
declared the command: `core`, or the id of the KUANG/11 package that contributed it.

`phase` is the letter of the build phase the command belongs to (A–J for the base shell, S, T and
P for the spatial, temporal and change tranches); `stability` is `stable` or `experimental`, and
the experimental ones (71 of 222 — `tail`, `join`, `diff`, the container mutations, the journal,
the `client-key` and `host-key` families, …) may still change shape. What `help`
describes, the build runs; what is still *shallow* is on
[What Is Not Built Yet](What-Is-Not-Built-Yet).

## `explain`

```text
local://~ > explain get process | where cpu > 20 | stop process
PIPELINE
1. get process
   command      ono.process.get
   provider     linux.procfs
   capability   process.list
   input        null
   output       stream<ono.process/1>
   streaming    yes
   privilege    none
   risk         read

2. where cpu > 20
   command      ono.data.where
   field        cpu
   input        stream<ono.process/1>
   output       stream<ono.process/1>
   streaming    yes
   execution    streaming
   privilege    none

3. stop process
   command      ono.process.stop
   provider     linux.procfs
   capability   process.signal
   input        null | stream<ono.process/1>
   output       stream<ono.action-result/1>
   streaming    yes
   privilege    conditional
   risk         mutate


MUTATION
   stage        3. stop process
   operation    signal TERM
   targets      null | stream<ono.process/1>
   risk         mutate
   privilege    conditional
```

The MUTATION block at the end names the one stage that would change something. For a change you
want to inspect more deeply than that — what else it would touch, whether it can be undone —
`plan` is the next step up ([Changing Things](Changing-Things)).

Nothing ran. This is the single best habit to build: `explain` anything destructive before you
run it, and `explain` anything confusing while you are learning.

It also answers "what is this word":

```text
local://~ > explain ls
PIPELINE
1. ls
   resolution   `ls` is not a native command
   input        bytes
   output       bytes
   demand       bytes (stdout is not a terminal)
   adaptation   raw (no adapter)
   streaming    yes
   note         resolved after the registry: a user function, an alias, or an executable on PATH (ADR-0011)


  `ls` is an external program and resolves to /usr/bin/ls
```

`adaptation` is where the adapter layer shows its decision: `raw` here, because nothing adapts
`ls`. For a program an adapter does know, followed by a stage that wants objects, the same block
names the adapter, what it cannot report and the argv it would really run:

```text
local://~ > explain ps | where cpu > 1
PIPELINE
1. ps
   resolution   `ps` is not a native command
   input        bytes
   output       stream<ono.process/1>
   demand       structured (`where cpu > 1` consumes objects)
   adaptation   adapted by org.ono.compat.procps.ps with limits: `executable` is not reported by ps; `group` is not reported by ps; `cpu_window` is not reported by ps; `cwd` is not reported by ps; `service` is not reported by ps; `container` is not reported by ps; `pid_namespace` is not reported by ps
   argv         ps -o pid=,ppid=,user=,stat=,pcpu=,rss=,vsz=,nlwp=,etimes=,args=
   candidates   org.ono.compat.procps.ps (the only candidate)
   streaming    yes
…
```

And `resolve command` answers the narrower question — *which stage of the resolution order
claims this word* — as a record:

```text
local://~ > resolve command ls
SPELLING  KIND      SUMMARY                             STABILITY
ls        external  an external program at /usr/bin/ls  null
local://~ > resolve command get
SPELLING  KIND    SUMMARY                           STABILITY
get       native  Obtain current objects or state.  null
```

`kind` is `keyword`, `function`, `alias`, `native` or `external`, in the order the shell tries
them; a name nothing claims is E0101.

## `type` and `inspect`

```text
local://~ > type get process
SUBJECT      TYPE                   SCHEMA         FIELDS
get process  stream<ono.process/1>  ono.process/1  [{name: pid, type: int, nu...

local://~ > get process | where pid == 1 | inspect
```

`type` answers "what will come out of this", before it comes out. `inspect` answers "what is
this value really" — fields, types, whether each is known, and provenance. See
[Values and Types](Values-and-Types).

## Browsing the registry as data

`get command` is the registry itself, as objects:

```text
get command | count
get command | where verb == "trace" | select spelling summary
find command socket
get command | to json > commands.json
```

Which means you can answer questions about the shell with the shell:

```text
get command | group verb
get command | where privilege == "elevated" | select spelling
get command | where stability == "experimental" | count
```

(`get command | where phase == "planned" | count` used to be the way to count what no phase
delivered. It is `0` now, and `phase` only ever holds a letter.)

## Completion

Tab completes a unique prefix:

```text
get pro<Tab>        →  get process
get file /et<Tab>   →  get file /etc/
```

Tab twice lists the candidates when the prefix is ambiguous:

```text
local://~ > get s<Tab><Tab>
service  session  socket
```

Where a verb waits for its target, the targets are listed alone; file names are offered where a
path can stand — `get file`, `cd`, the arguments of programs. After `where`, `select`, `sort` and
friends, Tab offers the **fields of the schema flowing into that stage**:

```text
get process | where na<Tab>      →  get process | where name
```

The schema is known before anything runs, so the candidates come from `ono.process/1`, not
from a wordlist — and not from running `get process`. One limit: after an adapted external
stage (`lsblk | where <Tab>`) the incoming schema is not yet known to completion; `type` still
tells you.

### Inside a predicate (since v0.6.1)

Completion follows the predicate the way the grammar reads it: a field, then an operator its
type supports, then a value, then `and` or `or`, and after those a field again. The compact
form works the same way — `where size>5G<Tab>` completes the `5G`.

```text
local://~ > get filesystem | where size <Tab><Tab>
!=      Inequality.
<       Less than. A comparison only in expression mode; a redirection in words mode.
<=      Less than or equal.
==      Equality. Compares values, converting compatible units first.
>       Greater than. A comparison only in expression mode; a redirection in words mode.
>=      Greater than or equal.
in      List or range membership.
not in  Negated membership.
```

- **Operators by type.** Sizes, durations, numbers, instants, ports and enums order; text gets
  `~=` and `!~=` for regular expressions; a `bool` gets `==` and `!=`, and `and`/`or` right away,
  because it is a predicate on its own.
- **Values the type already knows.** After `==` on an enum field its variants, found in any
  case (`where state == ESTA<Tab>` → `established`); `true` and `false` for a `bool`; after a
  number compared with a size or a duration, its units (`where size > 5<Tab><Tab>` lists `5GiB`
  among the others). After `in`, the opening `[`, and inside it the same values. Text and
  addresses offer nothing — that would take reading the machine.
- **Each candidate says what it is.** The second Tab lists fields, operators and units with the
  one line their schema or the language gives them, trimmed to the terminal's width. What gets
  inserted is the candidate alone.
- **No file names inside a predicate.** Where nothing fits, Tab offers nothing.

### Values come from the providers now

Since v0.4, completing a *selector* asks the providers for real values — `get service ss<Tab>`
offers unit names the machine actually has — and it does so without ever blocking the prompt:

- **A deadline per keystroke.** After 50 ms completion stops waiting for a slow provider and
  answers with what it has; after 150 ms it asks no further provider (`limits.completion_soft_ms`
  and `limits.completion_hard_ms`). A provider slower than that contributes nothing to *this*
  keystroke; the query finishes on its own thread and leaves what it read in the cache.
- **A five-second cache.** The first Tab for an expensive target may run out of budget; the next
  one has it in microseconds.
- **Nothing is executed.** A snapshot is the read `get <target>` performs and nothing else — no
  mutation, no candidate run, no side effect.
- **Every selector is offered, not the one the position would bind.** `get user` declares `uid`
  then `name`, and `get user ro<Tab>` offering uids would be the one answer that is certainly
  wrong.
- Only values that can be *typed back* are offered. A record has no spelling on a command line.

With `spatial.enabled = false`, completion offers nothing from the neighbourhood — an offered
`enter compute` that would then refuse is worse than no offer at all.

## History

Ctrl-R does what your fingers expect:

```text
(reverse-i-search)`marker': echo marker-one
```

History is `~/.local/state/ono/history.jsonl`, one JSON object per line, carrying the command,
the working directory, the exit status, the duration and a session id. It is written as you go
and read only when you reach for it.

## When a name does not resolve

```text
local://~ > lst
ono: Ono-Sendai-E0101 resolve.command_not_found command not found: lst
  did you mean: ls
```

Suggestions come from an edit-distance search across native commands, functions, aliases and
`PATH`, computed only on the failure path — so it costs nothing when you type the name right.

## The reading order for a new command

1. `help <command>` — what it promises, what it needs, what it risks
2. `type <command>` — what will come out
3. `explain <pipeline>` — what would happen
4. run it

---

Next: [Errors and Exit Codes](Errors-and-Exit-Codes).
