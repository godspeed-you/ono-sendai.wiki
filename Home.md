# Ono-Sendai

**A typed, structured Unix shell for people who like machines.**

Welcome. You are looking at the user documentation for `ono` — a shell where `get process`
hands the next command a stream of *processes*, not a rectangle of characters that used to be
processes before someone printed them.

If you have ever written `ps aux | awk '{print $2}' | xargs kill` and felt a small, cold
worry about column four, you are the person this thing was built for.

```text
local://~ > get process | sort memory desc | take 3 | select pid name memory
   PID  NAME                MEMORY
855671  2.1.286         357.13 MiB
  2329  gnome-shell     350.89 MiB
  3595  claude-desktop  348.75 MiB
```

That table is a *rendering*. What actually travelled down the pipe was `stream<ono.process/1>`,
and the next stage gets the objects, not the pixels.

---

## New in v0.6.3 — language and contract stabilization

A stabilization release: the language and the contracts each promise one thing, and the
repository checks the promise. A **function is a pipeline stage** wherever it stands, so
`get process | mine | count` streams through the body of `mine`. **`to jsonl`** writes one JSON
document per value the moment the value arrives, which is how a live `watch` reaches a file or a
program. **`measure` holds nothing** unless you ask it for the median. A **refusal prints the
fields that decided it** — the stage, the limit, the setting. **`explain "…"` is data** you can
pipe, and it runs nothing; **`ono --complete`** answers what Tab would offer without a terminal;
**`get process --tree`** draws a tree; **`each { … } &`** is a job. See [Pipelines](Pipelines),
[Scripting](Scripting) and [Help and Discovery](Help-and-Discovery), and the upgrade notes on
[Install](Install).

## New in v0.6.2 — the verification foundation

A foundation release: it changes what the shell is built from and how it is proven. The binary
is **22 MB, down from 46**, and a size budget keeps it there. KUANG/11 components are compiled
**once, at install**, by the new `kuang-compile`, which both packages ship beside `ono`; a
component placed by hand is refused with the exact command that fixes it. A **static core
build** of about 7 MB exists for containers and embedded Linux. And the test suite, the
acceptance harness and the release tooling give the same answer on a loaded machine as on a quiet
one. See [Install](Install) and [Plugins](Plugins-KUANG-11).

## New in v0.6.1 — one piece

A polish release with no new capability. Tab after `where` now follows the predicate the way the
grammar reads it — field, operator, value, connector — and every candidate says what it is. The
prompt keeps what a program printed without a final newline. A contributed command answers from a
function body as it does at the prompt, and `ss` keeps every socket it can read. See
[Help and Discovery](Help-and-Discovery).

## New in v0.6 — a change is a thing before it is an event

> A shell is unusually close to mutations. v0.6 puts a semantic layer between intent and
> irreversible effect.

`plan` turns a mutation into an object you can read before anything happens: what it would
touch, what would protect it, what would stay irreversible, and how its success will be checked.
Protection is a matrix per mutation domain, never a single badge; `apply` creates the recovery
point immediately before the first change, stops on drift, and verifies against the world rather
than against an exit status; `recover` plans the way back and names every newer thing it would
discard before it discards one. ZFS, Btrfs and a file-copy provider make the recovery points.

```text
local://~ > plan remove file /home/william/.cache/wiki-work/a1/tree/x
PLAN / 32a6  rev 1  sealed
…
protection
  PROTECTED ↔  byte-consistent
…
PLAN NOT EXECUTED
```

Start at [Changing Things](Changing-Things).

## New in v0.5 — time is a coordinate

v0.4 gave the session a place; v0.5 gives it an instant. `at -10m` moves *when* you are and
leaves *where* alone, `now` comes back, and the read-only commands that declare `--at` take it. `timeline`,
`changes`, `why`, `find event` and an opt-in recorder sit underneath, and one rule governs all of
them: **Ono reconstructs only what its evidence supports**. Where nothing was watching, the answer
is *unknown* — never zero, never empty, never a plausible guess — and a nearby event is never
promoted to a cause. Start at [Time and History](Time-and-History).

## New in v0.4.3 and v0.4.4 — install a plugin by name, and grant intentions

`install plugin <name>` is the whole ceremony. A short name resolves through a catalog, your
distribution's package manager or a local directory; the prompt speaks in permissions a person
decides, each resolving to exact capabilities the broker enforces. A login helper is asked about
at first use, for that one program; changing an external system is a permission you enable
deliberately; and how a package reached the machine never decides what it may do. Since v0.4.4 a
package may also be signed keylessly, by a CI identity you enrol once. See
[Plugins / KUANG-11](Plugins-KUANG-11); the first real package, the Kubernetes provider, has its
[own wiki](https://github.com/godspeed-you/ono-sendai-kubernetes/wiki).

## New in v0.4 — the machine is a place

> Bash is a command interpreter. PowerShell is an object shell. Ono-Sendai is a systems
> interface.

The machine has a geography: `look` describes where you are, `near` lists what is next to you,
`enter` and `follow` move you through it, and every place says who observed it, how fresh that
is and what it was not allowed to see.

```text
local://~ > enter compute
local/compute://~ > look
COMPUTE / PC12-Ubuntu   local/compute

 exits
   processes      264
   services       585
   jobs           0
   cgroups        unsupported — no provider answers for cgroups

 799 more neighbours not shown — `near` lists them
```

You can find the listening web service without knowing that it is nginx. Start at
[Spatial Navigation](Spatial-Navigation), then [The Map](The-Map). v0.4.1 hardened every
boundary under it — mutually authenticated links, client authorization, resource limits,
plugin confinement that fails closed, and keyless release signing.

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
[Time and History](Time-and-History) (the past, as far as the evidence reaches),
[Changing Things](Changing-Things) (a change you can read before it happens),
[Live Watching](Live-Watching) (tables that move because the machine moved),
[Trace and the Graph](Trace-and-the-Graph) (relationships the kernel actually asserts),
[Remote Links](Remote-Links) (other hosts become places too).

**Something is broken or confusing.** [Errors and Exit Codes](Errors-and-Exit-Codes) and
[Troubleshooting](Troubleshooting).

**Want the full inventory.** [Command Index](Command-Index) lists every command — all 222 run
in this build. [What Is Not Built Yet](What-Is-Not-Built-Yet) is the other half of that story:
what is shallow, unproven or known to be wrong.

---

## The one thing to understand before anything else

Ono ships a **contract** and an **implementation**, and the contract is written first.

The contract declares 222 commands — the whole designed surface, with schemas, options and
error codes — and `help` and the reference pages are generated from it. Every one of them runs:

```text
local://~ > get command | count
VALUE
222
```

What remains is *depth*: a `trace container` that knows only the image edge, a `watch socket`
that polls, a handful of defects named with their issue numbers in
[What Is Not Built Yet](What-Is-Not-Built-Yet). The shell itself is candid: `explain` shows the
plan, a refusal is a structured error that names itself, and nothing is faked.

## What is genuinely good right now

- Typed pipelines over real Linux providers: procfs, netlink, NSS, systemd over D-Bus. Where a
  familiar program is the better source, a declared adapter decodes `ps`, `df`, `ss`, `git log`
  or `journalctl` into the same types — nothing is guessed. [Pipelines](Pipelines),
  [External Command Adapters](External-Command-Adapters)
- A geography you can navigate, where denied is reported as denied and a process that exits
  leaves a tombstone. [Spatial Navigation](Spatial-Navigation)
- A past you can visit as far as the evidence reaches, with gaps drawn where nothing was
  watching. [Time and History](Time-and-History)
- Changes you can read before they happen, protected where a provider can protect them, and
  recovered by a plan that names what it would lose. [Changing Things](Changing-Things)
- A prompt that tells you where you are — place, working directory, branch, host, instant.
  [Context and Navigation](Context-and-Navigation)
- `watch`, which subscribes where the kernel can tell it and says `poll` where it cannot.
  [Live Watching](Live-Watching)
- `trace`, which draws the graph from `/proc/<pid>/fd` and friends and refuses to imply
  certainty it does not have. [Trace and the Graph](Trace-and-the-Graph)
- `explain`, which shows you the plan — provider, capability, privilege, risk — before a single
  byte of it happens. [Help and Discovery](Help-and-Discovery)
- Remote links that authenticate both ends, refuse an unpinned host and an unauthorized client,
  and fall back to a *visibly* reduced provider set where the far side has no agent.
  [Remote Links](Remote-Links)
- Plugins that run as WebAssembly components or confined processes, signed by a key or by a CI
  identity, and permitted in words a person decides. [Plugins](Plugins-KUANG-11)
- Ordinary Unix underneath, unharmed: `git log --oneline | grep fix` is still just that.
  [Running Unix Programs](Running-Unix-Programs)

## What will bite you

Read [What Is Not Built Yet](What-Is-Not-Built-Yet) before you get attached. The short version:
the mutations that need root have been proven to *refuse* correctly and are unproven as
succeeding; `trace container` knows only the image edge; a function cannot sit between two
pipeline stages; `changes --since` answers an interval nothing recorded with an empty success;
and a few renderings are rough. `get package` speaks dpkg/apt and the RPM database through
`dnf`, `yum` or `zypper`; other package managers are refused by name. If you are upgrading from
v0.4.x, read the upgrade notes on [Install](Install) — a component plugin needs `kuang-compile`
once after every upgrade that changes the WebAssembly engine, v0.6.3 among them.

---

*Ono-Sendai builds the cyberspace decks in Gibson's Sprawl. The command is `ono`, the extension
runtime is called KUANG/11, and yes, the naming is entirely on purpose. See
[Under the Hood](Under-the-Hood) if you want the project's own documents — the specifications,
some six hundred and sixty architecture decision records, and the gate that has to go green.*

**Version documented here:** **v0.6.3**, released on 2026-10-08 — `ono --version` answers
`ono 0.6.3`. It is the latest tagged release, with installable `.deb`/`.rpm` packages for x86_64
and aarch64 attached to it; see [Install](Install). Linux only. Every page describes the product
as of Ono 0.6.3.
