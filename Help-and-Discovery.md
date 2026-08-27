# Help and Discovery

Ono's help is generated from the same registries the shell dispatches from, so it cannot drift
from what the shell actually does. If `help` describes it, that description is the contract —
though, as everywhere in v0.2.0, the contract may be larger than the implementation.

## `help`

```text
local://~ > help
help  —  170 commands, 55 verbs and 60 targets — the shell's whole public surface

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

One command in full:

```text
local://~ > help get process
get process  —  Enumerate or resolve processes.

SYNOPSIS
  get process [pid] [name] [--user <ref<ono.user/1>>] [--tree]

SELECTORS
  pid           int
                  Resolve one process by id, as in `get process 4419`.
  name          string
                  Resolve processes whose name matches exactly.

OPTIONS
  --user        ref<ono.user/1>
  --tree        bool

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

**The catch:** `help` describes the registry, not this build. It will happily document
`read file`, which does not run. `phase` is a hint — but the honest test is to run the command
and see whether it says *"declared but this build implements nothing for it"*. Or check
[Command Index](Command-Index), which lists exactly what works.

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
```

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
get command | where phase == "planned" | count
```

## Completion

Tab completes a unique prefix:

```text
get pro<Tab>        →  get process
get file /et<Tab>   →  get file /etc/
```

Tab twice lists the candidates when the prefix is ambiguous:

```text
local://~ > get s<Tab><Tab>
s1.ono      s3.ono      service     socket
s2.ono      sample.txt  session
```

Note that the candidate list mixes targets with filenames, and that field-name completion after
`where` does not exist in v0.2.0 — the specification wants
`get process | where <Tab>` to offer `pid ppid name cpu memory …`, and that has not landed. Use
`type get process` to see the fields instead.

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
