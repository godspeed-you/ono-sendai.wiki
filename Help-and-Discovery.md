# Help and Discovery

Ono's help is generated from the same registries the shell dispatches from, so it cannot drift
from what the shell actually does. If `help` describes it, that description is the contract —
and every one of the 188 commands it describes runs.

## `help`

```text
local://~ > help
help  —  188 commands, 66 verbs and 63 targets — the shell's whole public surface

  get                      Obtain current objects or state.
  find                     Discover by search criteria or location.
  …

SEE ALSO
  help verbs             every verb and what it means
  help targets           every target and what it denotes
  help capabilities      what a provider must be allowed to do
  help commands          every stable command
  help get process       one command in full
```

`help spatial` is the overview of the v0.4 command family, and `help find place` is the one to
reach for when you meant `find file` — see [Spatial Navigation](Spatial-Navigation).

One command in full:

```text
local://~ > help get process
get process  —  Enumerate or resolve processes.

SYNOPSIS
  get process [pid] [name] [--user <ref<ono.user/1>>] [--group <ref<ono.group/1>>] [--tree]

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
  stability     stable
  phase         C

EXAMPLES
  get process
  get process 4419
  get process | where cpu > 20
```

The **SAFETY** block is the one people skip and shouldn't: privilege, the provider capability
required, and the risk class (`read`, `observe`, `mutate`, `destructive`) before you run
anything.

`phase` is the letter of the specification's build phase (A–J) the command belongs to;
`stability` is `stable` or `experimental`, and the experimental ones (63 of 170 — `tail`,
`join`, `diff`, the container mutations, the journal, …) may still change shape. What `help`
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

3. stop process
   command      ono.process.stop
   provider     linux.procfs
   capability   process.signal
   input        null | stream<ono.process/1>
   output       stream<ono.action-result/1>
   streaming    yes
   privilege    conditional
   risk         mutate
```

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
get process  stream<ono.process/1>  ono.process/1  [{name: pid, type: int, …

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

- **A 40 ms deadline per keystroke.** A provider slower than that contributes nothing to *this*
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
ono: Ono-Sendai-E0101 command not found: lst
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
