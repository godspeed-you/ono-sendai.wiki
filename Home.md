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

## New in v0.4.3 — install a plugin by name, and grant intentions

`install plugin kubernetes` is the whole ceremony. A short name resolves through a catalog, your
distribution's package (`apt install ono-plugin-kubernetes`) or a local directory; the prompt
speaks in permissions a person decides — *Connect to Kubernetes clusters*, *Read Kubernetes
configuration* — and every one of them resolves to exact capabilities the broker enforces. A
login helper is asked about at first use, for that one program; changing a cluster is a
permission you enable deliberately; and how a package reached the machine never decides what it
may do. See [Plugins / KUANG-11](Plugins-KUANG-11) and [Install](Install).

## New in v0.4.0 — the machine is a place

> Bash is a command interpreter. PowerShell is an object shell. Ono-Sendai is a systems
> interface.

The shell you could already pipe typed objects through is now one you can **stand somewhere
in**. The machine has a geography: `look` describes where you are, `near` lists what is next to
you, `enter` and `follow` move you through it, and every place says who observed it, how fresh
that is and what it was not allowed to see.

```text
local://~ > enter compute
local/compute://~ > look
COMPUTE / PC12-Ubuntu   local/compute

 exits
   processes      733
   services       603
   jobs           0
   cgroups        unsupported — no provider answers for cgroups

 landmarks
   rustc          high cpu — cpu 87%
```

Fourteen new commands — `look`, `near`, `enter`, `follow`, `jump`, `back`, `up`, `home`,
`trail`, `find place`, `map`, `map links`, `pin` and `unpin` — and one idea worth the whole
release: **you can find the listening web service without knowing that it is nginx**. Start at
[Spatial Navigation](Spatial-Navigation), then [The Map](The-Map).

Also new since v0.3.0: KUANG/11 package **process confinement and Ed25519 signatures**, an **agentless**
remote link that really reads a machine with no `ono` on it, **host-key pinning** that refuses a
changed key, fuzzing in the quality gate, themes, a prompt that carries your git branch, and
`watch` that subscribes through the kernel where the kernel can tell it.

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

**Here for the interesting parts.** [Spatial Navigation](Spatial-Navigation) (the machine is a
geography) and [The Map](The-Map) (the graph, drawn four ways),
[Context and Navigation](Context-and-Navigation) (the prompt is a place),
[Live Watching](Live-Watching) (tables that move because the machine moved),
[Trace and the Graph](Trace-and-the-Graph) (relationships the kernel actually asserts),
[Remote Links](Remote-Links) (other hosts become places too).

**Something is broken or confusing.** [Errors and Exit Codes](Errors-and-Exit-Codes) and
[Troubleshooting](Troubleshooting).

**Want the full inventory.** [Command Index](Command-Index) lists every command — all 188 run
in this build. [What Is Not Built Yet](What-Is-Not-Built-Yet) is the other half of that story:
what is shallow or unproven.

---

## The one thing to understand before anything else

Ono ships a **contract** and an **implementation**, and the contract is written first.

The contract declares 188 commands — the whole designed surface, with schemas, options and
error codes — and `help` and the reference pages are generated from it. Every one of them runs:

```text
local://~ > get command | count
VALUE
188
local://~ > get command | where phase == "planned" | count
VALUE
0
```

What remains is *depth*, not existence, and one measured performance defect the release ships
red rather than hidden (`get socket | take 1` pays for the whole table on a host with thousands
of sockets — the numbers are in [What Is Not Built Yet](What-Is-Not-Built-Yet)). The shell
itself is candid: `explain` shows the plan, a refusal is a structured error, and nothing is
faked.

Every page here marks commands **works**, and where a command is shallow it says so, so you
never plan a pipeline around something that will surprise you at the last stage.

## What is genuinely good right now

- Typed pipelines over real Linux providers: procfs, netlink, NSS, systemd over D-Bus. No
  screen-scraping of other tools' output. [Pipelines](Pipelines)
- A geography you can navigate, where denied is reported as denied and a process that exits
  leaves a tombstone rather than a lie. [Spatial Navigation](Spatial-Navigation)
- A prompt that tells you where you are — place, working directory, branch, host — including
  *inside* a service or on another machine. [Context and Navigation](Context-and-Navigation)
- `watch`, which subscribes where the kernel can tell it and says `poll` where it cannot.
  [Live Watching](Live-Watching)
- `trace`, which draws the graph from `/proc/<pid>/fd` and friends and refuses to imply
  certainty it does not have. [Trace and the Graph](Trace-and-the-Graph)
- `explain`, which shows you the plan — provider, capability, privilege, risk — before a single
  byte of it happens. [Help and Discovery](Help-and-Discovery)
- Remote links that certify their peer, refuse an unpinned host, and fall back to a *visibly*
  reduced provider set where the far side has no agent. [Remote Links](Remote-Links)
- Ordinary Unix underneath, unharmed: `git log --oneline | grep fix` is still just that.
  [Running Unix Programs](Running-Unix-Programs)

## What will bite you

Read [What Is Not Built Yet](What-Is-Not-Built-Yet) before you get attached. The short version:
one acceptance case ships red on purpose (the socket provider reads the whole `sock_diag` dump
before yielding row one, so `get socket | take 1` is over budget on a host with thousands of
sockets); the wasm-component plugin tier does not exist; `trace container` knows only the image
edge; `get package` speaks dpkg and apt only; and the mutations that need root have been proven
to *refuse* correctly rather than to succeed. If you are upgrading from v0.3, note that `look`
now shadows util-linux `look(1)` (the program stays reachable as `exec:look`) and that a failed
`enter` answers `spatial.not_found`, not `resolve.target_not_found`.

---

*Ono-Sendai builds the cyberspace decks in Gibson's Sprawl. The command is `ono`, the extension
runtime is called KUANG/11, and yes, the naming is entirely on purpose. See
[Under the Hood](Under-the-Hood) if you want the project's own documents — the specification,
two hundred and fifty-odd architecture decision records, and the gate that has to go green.*

**Version documented here:** **v0.4.3**, the `implementation` branch — `ono --version` answers
`ono 0.4.3`. The latest tagged release is v0.4.1 (2026-09-05), with installable `.deb`/`.rpm`
packages for x86_64 and aarch64 attached to it; see [Install](Install). Linux only.
