# First Five Minutes

Type `ono`. You get a line that looks like this:

```text
Ono-Sendai/0.4.0  local  linux/x86_64
SYSTEM / your-host   local

 exits
   COMPUTE        4
   NETWORK        7
   STORAGE        4
   CONTAINERS     6
   IDENTITY       3
   DEVICES        215

 199 more neighbours not shown — `near` lists them

local://~ >
```

That block is the machine describing itself before you have asked it anything — it is `look`,
run once. Step 8 is what to do with it.

The prompt is a location URI, and it means what it says: `local` is where commands run, `~` is
where you are standing. Both of those can change, and when they do the prompt changes with
them. Nothing in this shell moves you somewhere without telling you.

## 1. Ask for something

```text
local://~ > get process | sort memory desc | take 3 | select pid name memory

PID      NAME            MEMORY
3647     claude-desktop  4.44 GiB
2573964  rustc           778.16 MiB
1585214  postgres        627.12 MiB
```

Four stages, no `awk`, no guessing which column is which. `sort memory desc` sorted by a byte
size, not by the string `"4.44 GiB"` — which is why 778 MiB sorts below 4.44 GiB instead of
above it, as it would in every text-based pipeline you have ever debugged at 2am.

## 2. Filter like you mean it

```text
local://~ > get process | where memory > 500MiB | select pid name memory
```

`500MiB` is a value with a dimension. Compare it against a duration and the shell refuses,
politely, before running anything:

```text
local://~ > get process | where memory > 10s
ono: Ono-Sendai-E0203 cannot compare bytesize and duration: incompatible units
```

Misspell a field and it also refuses before enumerating a single process, because
`get process` already declared what it produces:

```text
local://~ > get process | where cpy > 1
ono: Ono-Sendai-E0202 unknown field `cpy` on Process
  perhaps: cpu
```

One honest detail while we are here: `cpu` in `get process` is the share over the process's
*whole lifetime*, and the record carries `cpu_window` beside it saying exactly which window that
is. A single procfs read cannot produce an instantaneous rate, so the shell names the window it
can produce rather than implying "now". For a rate over the last few seconds, `watch process`
takes two samples. See [Processes](Processes).

## 3. Look inside a value

```text
local://~ > get process | where pid == 1 | inspect
```

`inspect` shows every field, its type, whether the value is known, and where it came from —
provider, observation time, the exact `/proc` path that was read. Provenance is not a debug
feature here; it is part of the value.

`type` answers the other question:

```text
local://~ > type get process
```

## 4. Ask what would happen, without it happening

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
```

Nothing was stopped. `explain` is a plan, and it is the fastest way to learn the shell — every
command tells you its provider, its capability, its privilege and its risk before you commit.

## 5. Do something that changes the world

```text
local://~ > get process | where name == "sleep" | stop process

TARGET                                     OPERATION  STATUS   CHANGED  DURATION
ono.process/1[3325274, 2026-08-27T10:3…]   stop       success  true      492us
```

A mutation answers with one result *per target*, not with silence and an exit code. That
matters when 97 succeed and 3 fail: you get 100 rows, and you can pipe them.

```text
get process | where name == "sleep" | stop process | where status == failed
```

And any `failed` row makes the whole pipeline exit 1, so `$status` and the rows agree:

```text
local://~ > stop process 4000000; echo "status=$status"
TARGET                  OPERATION         STATUS  CHANGED  DURATION
ono.process/1[4000000]  ono.process.stop  failed  false       122us
status=1
```

See [Errors and Exit Codes](Errors-and-Exit-Codes).

## 6. Watch it move

```text
local://~ > watch process
```

The table updates rows in place, because a row is keyed by object identity — `(pid, started)` —
so a recycled pid gets a new row rather than pretending to be the old one. Ctrl-C ends it. Add
`--every 5s` if two seconds feels twitchy, or `&` to park it as a job.

Piped, the same command is a stream of ordinary event values instead of a moving picture:

```text
local://~ > watch process --every 1s | take 3 | select kind changed
```

## 7. Follow the wires

```text
local://~ > trace process 1

process/1 systemd
+-- child -> process/812 postgres
|   +-- connects -> socket/59113
+-- child -> process/401 systemd-journal
```

Every edge came from somewhere real — `/proc/<pid>/fd`, the socket inode table, the cgroup.
Edges that were inferred rather than observed say so. The shell will not draw you a
relationship it cannot defend.

## 8. Stand somewhere

The machine is a place. `look` says where you are, `enter` moves you in, `up` and `back` get you
out:

```text
local://~ > enter compute
local/compute://~ > look
COMPUTE / your-host   local/compute

 exits
   processes      733
   services       603
   jobs           0
   cgroups        unsupported — no provider answers for cgroups

 landmarks
   rustc          high cpu — cpu 87%
local/compute://~ > up
local://~ >
```

Now the trick worth the whole release — **find something without knowing its name**:

```text
local://~ > find place --where local.port == 631 | take 1 | enter
local/listener/127.0.0.1:631://~ > look
```

You did not have to know it was CUPS. `near` lists what is adjacent, `follow` walks a
relationship, `map` draws the graph, and `pin` bookmarks a place you will want again.
[Spatial Navigation](Spatial-Navigation) is the whole story.

The older context stack is still here and does a different job — it narrows commands:

```text
local://~ > enter service nginx
local/service/nginx://service/nginx > get process
```

Inside that frame, `get process` means *that service's* processes. It is exactly the same thing
as `get process --service nginx` — but it stays put while you work. `leave` pops back.
[Context and Navigation](Context-and-Navigation) has the rest.

## 9. Point at what is on screen

Every row of the last result is numbered by position:

```text
local://~ > get process | sort memory desc | take 5
local://~ > @1 | inspect
local://~ > @-1 | where memory > 1GiB
```

`@1` is row one, `@-1` is the previous result. And if you would rather use the arrow keys:

```text
local://~ > get process | view table
```

Move with the arrows, Enter toggles a pane showing the selected object's fields, and when you
leave the view the row you picked is what bare `@` refers to. Selection never changes the data
— the view consumes a stream that has already been produced.

## 10. Unix is still right there

```text
local://~ > git log --oneline | grep fix
local://~ > cargo build 2> errors.log
local://~ > sleep 30 &
[%1]
local://~ > jobs
[%1] running /usr/bin/sleep 30
```

Text from foreign programs enters as text. Ono does not invent a schema out of somebody's
stdout. When you want structure out of a foreign tool, you say so:

```text
local://~ > curl -s https://example.com/api | from json | where status == "open"
```

And when you want to hand structure *to* a foreign tool, you also say so — a record aimed at a
process is a type error, not a silently rendered table:

```text
local://~ > get process | to json | jq '.[0].name'
```

---

That is the tour. Two ways to go from here: [Coming from Bash](Coming-from-Bash) if you want
the translation table, or [The Language](The-Language) if you want to know why
`sort memory desc` needed no quotes and `echo *.txt` still globs.

And before you build anything ambitious, skim [What Is Not Built Yet](What-Is-Not-Built-Yet).
Every declared command runs in this build, but a few are shallower than their contract reads,
and it is better to learn that here than three stages into a pipeline.
