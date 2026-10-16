# First Five Minutes

Type `ono`. You get a line that looks like this:

```text
Ono-Sendai/0.6.3  local  linux/x86_64
SYSTEM / PC12-Ubuntu   local

 exits
   COMPUTE        4
   NETWORK        7
   STORAGE        4
   CONTAINERS     0
   IDENTITY       3
   DEVICES        225

 209 more neighbours not shown — `near` lists them
local://~ >
```

That block is the machine describing itself before you have asked it anything — it is `look`,
run once. Step 8 is what to do with it. The banner appears whenever standard input is a
terminal; pipe a script into `ono` and it stays quiet.

The prompt is a location URI, and it means what it says: `local` is where commands run, `~` is
where you are standing. Both of those can change, and when they do the prompt changes with
them. Nothing in this shell moves you somewhere without telling you.

## 1. Ask for something

```text
local://~ > get process | sort memory desc | take 3 | select pid name memory

    PID  NAME                MEMORY
   2329  gnome-shell     350.89 MiB
   3595  claude-desktop  346.03 MiB
2471336  2.1.286         334.50 MiB
```

Four stages, no `awk`, no guessing which column is which. `sort memory desc` sorted by a byte
size, so 4.44 GiB would land above 778 MiB — where every text-based pipeline you have ever
debugged at 2am would have put it below, comparing strings.

## 2. Filter like you mean it

```text
local://~ > get process | where memory > 500MiB | select pid name memory
```

`500MiB` is a value with a dimension. Compare it against a duration and the comparison
fails — once for every row it meets, because the units are checked when the values arrive:

```text
local://~ > get process | where memory > 10s
ono: Ono-Sendai-E0203 type.invalid_unit cannot compare bytesize and duration: incompatible units
ono: Ono-Sendai-E0203 type.invalid_unit cannot compare bytesize and duration: incompatible units
…
```

The pipeline exits 1 and no row passes. Misspell a field and the shell refuses before
enumerating a single process, because `get process` already declared what it produces:

```text
local://~ > get process | where cpy > 1
ono: Ono-Sendai-E0202 type.unknown_field unknown field `cpy` on Process
  perhaps: cpu
```

One honest detail while we are here: `cpu` in `get process` is the share over the process's
*whole lifetime*, and the record carries `cpu_window` beside it saying exactly which window that
is. A single procfs read cannot produce an instantaneous rate, so the shell names the window it
can produce and leaves "now" unclaimed. For an instantaneous rate, ask for two samples:

```text
local://~ > get process --sample 500ms | sort cpu desc | take 3 | select pid name cpu cpu_window
   PID  NAME           CPU  CPU_WINDOW
  2329  gnome-shell  27.4%       511ms
855671  2.1.286       3.9%       515ms
901120  ono           3.9%       516ms
```

`watch process` samples the same way on every tick. See [Processes](Processes).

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
local://~ > get process | where pid == 901315 | stop process
TARGET                              OPERATION         STATUS   CHANGED  DURATION
ono.process/1[901315, 2026-10-0...  ono.process.stop  success  true         14ms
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
ono.process/1[4000000]  ono.process.stop  failed  false       241us
status=1
```

See [Errors and Exit Codes](Errors-and-Exit-Codes). And when you want to know what a change
would touch before it touches anything, put `plan` in front of the same command: it names the
targets, the protection the change gets and how it could be undone.
[Changing Things](Changing-Things) walks through plans, protection and recovery.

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
+-- child -> process/449 systemd-oomd
|   +-- parent -> process/1 systemd (already shown)
+-- child -> process/454 systemd-udevd
|   +-- parent -> process/1 systemd (already shown)
+-- child -> process/458 systemd-resolve
…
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
   processes      261
   services       585
   jobs           0
   cgroups        unsupported — no provider answers for cgroups

 796 more neighbours not shown — `near` lists them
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

A program writes bytes, and bytes are what a pipe to `grep` or a redirect into a file receives.
A short list of familiar tools learns a second trick, though: when a typed stage follows them,
or they print straight to your terminal, a declared adapter runs them in their machine-readable
form and the shell gets records.

```text
local://~ > df | where available < 10GiB | select target available
TARGET                                      AVAILABLE
/sys/firmware/efi/efivars                  127.96 MiB
/run/credentials/systemd-resolved.service    1.00 MiB
/boot/efi                                    1.04 GiB
/run/user/1000                               6.08 GiB
/run/credentials/systemd-journald.service    1.00 MiB
```

`ps`, `ss`, `ip`, `lsblk`, `findmnt`, `journalctl`, `systemctl`, `git log` and a few more work
the same way; `raw df` keeps the bytes. [External Command Adapters](External-Command-Adapters)
has the list. For a tool without an adapter you decode the output yourself:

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

Two more doors open from here. [Time and History](Time-and-History) asks what the machine
looked like ten minutes ago (`get process --at -10m`, or `at -10m` for the whole session), and [Changing Things](Changing-Things)
shows a change before it happens.

And before you build anything ambitious, skim [What Is Not Built Yet](What-Is-Not-Built-Yet).
Every declared command runs in this build, but a few are shallower than their contract reads,
and it is better to learn that here than three stages into a pipeline.
