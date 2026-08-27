# Ono-Sendai

**A typed, structured Unix shell for people who like machines.**

Welcome. You are looking at the user documentation for `ono` — a shell where `get process`
hands the next command a stream of *processes*, not a rectangle of characters that used to be
processes before someone printed them.

If you have ever written `ps aux | awk '{print $2}' | xargs kill` and felt a small, cold
worry about column four, you are the person this thing was built for.

```text
local://~ > get process | sort memory desc | take 3 | select pid name memory

PID      NAME            MEMORY
3647     claude-desktop  4.30 GiB
2573964  rustc           777.04 MiB
1585214  postgres        638.45 MiB
```

That table is a *rendering*. What actually travelled down the pipe was `stream<ono.process/1>`,
and the next stage gets the objects, not the pixels.

---

## Where to go

**Never used it.** [Install](Install) takes ten minutes, and
[First Five Minutes](First-Five-Minutes) is the guided tour. If your fingers already know bash,
[Coming from Bash](Coming-from-Bash) is the shortest path from muscle memory to competence.

**Want to know how the language actually works.** [The Language](The-Language),
[Values and Types](Values-and-Types), [Pipelines](Pipelines) and
[Data Transforms](Data-Transforms). Read them in that order and nothing later will surprise you.

**Want to do a specific job.** [Processes](Processes), [Files](Files),
[Network](Network), [Services](Services), [Storage](Storage),
[Users, Groups and Environment](Users-Groups-and-Environment). Or skip to
[Recipes](Recipes) and steal something that already works.

**Here for the interesting parts.** [Context and Navigation](Context-and-Navigation) (the
prompt is a place), [Live Watching](Live-Watching) (tables that move because the machine
moved), [Trace and the Graph](Trace-and-the-Graph) (relationships the kernel actually
asserts), [Remote Links](Remote-Links) (other hosts become places too).

**Something is broken or confusing.** [Errors and Exit Codes](Errors-and-Exit-Codes) and
[Troubleshooting](Troubleshooting).

**Want the full inventory.** [Command Index](Command-Index) lists every command — all 170 run
in this build. [What Is Not Built Yet](What-Is-Not-Built-Yet) is the other half of that story:
what is shallow or unproven.

---

## The one thing to understand before anything else

Ono ships a **contract** and an **implementation**, and the contract is written first.

The contract declares 170 commands — the whole designed surface, with schemas, options and
error codes — and `help` and the reference pages are generated from it. When this wiki was
first written, the binary ran 56 of those. After the run of 2026-08-27 on the `implementation`
branch it runs all of them:

```text
local://~ > get command | count
VALUE
170
local://~ > get command | where phase == "planned" | count
VALUE
0
local://~ > read file /etc/hostname --encoding utf-8
PC12-Ubuntu
```

What remains is *depth*, not existence: some commands are shallower than their contract reads
(`trace container` knows only the image edge, `tail file` polls rather than subscribing), and
the privileged success paths of mutations are proven by hand rather than by the acceptance
suite. Every one of those is listed in [What Is Not Built Yet](What-Is-Not-Built-Yet), and the
shell itself is candid about them: `explain` shows the plan, a refusal is a structured error,
and nothing is faked.

Every page here marks commands **works**, and where a command is shallow it says so, so you
never plan a pipeline around something that will surprise you at the last stage.

## What is genuinely good right now

- Typed pipelines over real Linux providers: procfs, netlink, NSS, systemd over D-Bus. No
  screen-scraping of other tools' output. [Pipelines](Pipelines)
- A prompt that tells you where you are, including *inside* a service or on another host.
  [Context and Navigation](Context-and-Navigation)
- `watch`, with a table that updates rows in place because the object identity matched — and
  admits in every event that it polled. [Live Watching](Live-Watching)
- `trace`, which draws the graph from `/proc/<pid>/fd` and friends and refuses to imply
  certainty it does not have. [Trace and the Graph](Trace-and-the-Graph)
- `explain`, which shows you the plan — provider, capability, privilege, risk — before a single
  byte of it happens. [Help and Discovery](Help-and-Discovery)
- Remote links where the far end is `ono --agent` and `get process` is the same code path it
  was locally. [Remote Links](Remote-Links)
- Ordinary Unix underneath, unharmed: `git log --oneline | grep fix` is still just that.
  [Running Unix Programs](Running-Unix-Programs)

## What will bite you

Read [What Is Not Built Yet](What-Is-Not-Built-Yet) before you get attached. The short version:
a few things are shallow (`--agentless` is recorded on the link but the agent still answers;
packages come from dpkg/apt only, rpm refuses honestly; `tail file` and `watch file` poll
every 100 ms), `select error.code` on a failed result row projects the whole error rather than
the code, a `let` inside a `while` block does not rebind the outer counter, and the mutations
that need root have only been proven to *refuse* correctly when you are not root. None of
these are secrets — they are all on the project's own board — but a wiki that let you find out
by accident would not be much of a wiki.

---

*Ono-Sendai builds the cyberspace decks in Gibson's Sprawl. The command is `ono`, the extension
runtime is called KUANG/11, and yes, the naming is entirely on purpose. See
[Under the Hood](Under-the-Hood) if you want the project's own documents — the specification,
a hundred-odd architecture decision records, and the gate that has to go green.*

**Version documented here:** the `implementation` branch after the run of 2026-08-27, which
answers `ono --version` with `ono 0.3.0`. Installable `.deb`/`.rpm` packages for x86_64 and
aarch64 ship with the `v0.3.0` release — see [Install](Install); the tag is the user's to set.
Linux only.
