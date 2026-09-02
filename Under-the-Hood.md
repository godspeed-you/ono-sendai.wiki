# Under the Hood

For the people who want to read along with the project rather than just use it. Everything
below lives in the [repository](https://github.com/godspeed-you/ono-sendai). This wiki documents
**v0.4.0**, tagged on `main` on 2026-08-29; a build from it answers `ono --version` with
`ono 0.4.0`.

## The documents that matter

| Path | What it is |
|---|---|
| `docs/ono_sendai_shell_spec_v0.2.md` | the base specification — 5 805 lines, immutable, checksummed |
| `docs/ono_sendai_shell_spec_v0.3_external_command_adapters.md` | the External Command Adaptation Layer — 2 182 lines, an enhancement layered on the base |
| `docs/ono_sendai_shell_spec_v0.4_spatial_systems_interface.md` | the Spatial Systems Interface — 3 835 lines, layered on both |
| `docs/spec/` | the machine-readable contracts: commands, schemas, verbs, targets, errors, capabilities, grammar, spatial relations |
| `docs/reference/` | generated from `docs/spec/` — every command, verb, target, schema, error, capability |
| `docs/decisions/` | 256 architecture decision records, ADR-0001 … ADR-0402 |
| `docs/releases/` | the written release notes, one file per version |
| `docs/ACCEPTANCE.md` | what "finished" means, in boxes a script can check |
| `docs/STATE.md` | the work board, including the post-release backlog |
| `AGENTS.md` | the contract the development agents work under |

Three specifications, layered: v0.2 is the base, v0.3 adds the external command adapters, v0.4
adds the spatial interface. Where two overlap, the later one wins — which is how a failed
`enter` came to answer `spatial.not_found` (ADR-0191).

The specification is **immutable and checksummed**. Where it turned out to be ambiguous or
wrong, the document stays exactly as written and the deviation is recorded in an ADR — so the
complete list of divergences is one `grep` away instead of buried in a diff.

## The contract is the product surface

`docs/spec/commands/*.yaml` is not documentation *about* the shell; it is what the shell
dispatches from. `help`, completion, `explain` and the reference pages are all generated from
it, which is why they cannot drift.

```yaml
- id: ono.process.get
  verb: get
  target: process
  summary: Enumerate or resolve processes.
  stability: stable
  input: "null"
  output: stream<ono.process/1>
  provider_capability: process.list
  selectors:
    - {name: pid, type: int, doc: "Resolve one process by id."}
  options:
    - {name: tree, type: bool, doc: "Emit the parent/child structure."}
  privilege: none
  phase: C
```

It also explains how the project caught up with itself: every command the contract declared
and the v0.2.0 release did not build got an outcome test first — 329 of them, in the
`*_missing.rs` suites under `crates/ono-cli/tests/` — and the run of 2026-08-27 turned them
green family by family. The test files stay as the executable record of what "works" means.

## The ADRs worth reading

Each one records a decision the specification did not fix, why, and what test pins it.

| ADR | What it decides |
|---|---|
| 0006 | the error model and the closed, additive code taxonomy |
| 0008 | the exit-status contract, and why a pipeline that cannot be built runs nothing |
| 0009 | the concrete grammar and argument modes |
| 0010 | configuration, layers, config mode, the startup sequence |
| 0011 | name resolution order and namespaces |
| 0014 | null semantics, three-valued comparison, and why `where` admits only `true` |
| 0019 | word expansion — and why a variable is always exactly one argument |
| 0023 | what a context frame may and may not do |
| 0024 | live semantics, identity-based sameness, overflow policies |
| 0028 | how native transforms and Unix programs share one pipeline |
| 0030 | the two JSON encodings, and why `to json` is one-way |
| 0033 | positional selection, and how the cursor later sets `@` |
| 0034 | why `watch` polls, and why every event admits it |
| 0036/0037 | remote provider projection, and ssh as the first transport |
| 0050 | the `view` command |
| 0051 | plugins at the shell boundary |
| 0069–0071 | `let` captures a pipeline, functions and aliases, the last language gaps |
| 0072–0074 | `tail`/`join`/`diff`, narrow-terminal stacking, field completion |
| 0075/0076 | `enter` for every provider-served target, and the implicit-selector seam |
| 0081–0083 | globs for native selectors, file mutations, `read`/`tail file` |
| 0088 | network write paths over netlink |
| 0094 | the typed settings catalogue and configuration layers |
| 0103–0106 | links and hosts as objects, agentless visibility |
| 0107–0111 | the KUANG/11 management surface as records |
| 0112–0115 | the container engine API and the dpkg machine formats |
| 0118–0120 | piped forms of shell-answered commands, `let` rebinding an enclosing binding, the symlink walk — the fixes for what this wiki's verification pass reported (`implementation` at cc6f4ce) |

## The architecture

25 crates, roughly in dependency order:

```text
ono-core         codes, names, the smallest shared vocabulary
ono-value        the value model, schemas, provenance, serialisation
ono-parser       lexer, grammar, incremental parse for the line editor
ono-process      external execution, PTYs, pipes, signals, jobs
ono-pipeline     the stream engine: bounded channels, backpressure, cancellation
ono-command      the registry, the command table, transforms, explain
ono-render       tables, list, tree, raw, hex, themes, presentation
ono-editor       the line editor and its latency budget
ono-graph        graph values for trace
ono-history      the semantic history
ono-provider-api the provider trait, capabilities, snapshot/subscribe/watch
ono-provider-linux / -netlink / -systemd / -net / -container
ono-adapter      the external-command adapters of the v0.3 enhancement
ono-protocol     the link protocol, handshake, trust
ono-remote       both ends of a link, and the ssh transport
ono-kuang-protocol / -supervisor / -sdk / -testhost
ono-testkit      the test harness
ono-cli          the `ono` binary
```

Roughly 2 000 outcome tests across the workspace.

## The gate

```bash
scripts/gate.sh            # format, lint, test, contract check, docs
scripts/acceptance.sh      # a container, the real binary as a login shell, network cut
scripts/release-check.sh   # both, plus the packages and the release checklist
scripts/package.sh         # build the .deb and .rpm into dist/ (in a pinned container)
scripts/package-check.sh   # install and run them in fresh Debian and Fedora containers
```

The middle one is the interesting one: it builds a clean Debian image, installs `ono` as an
unprivileged user's login shell, cuts the network, and asks the binary to prove each advertised
capability against a process table nobody tuned for the test — **107 cases**, from "a person can
do ordinary work in ono instead of bash" through hostile filenames, live watches, a remote link
against a real child agent, host-key pinning against a second `ono` on the loopback, a KUANG/11
package signed, installed, granted, confined, audited and removed, the adapters of the v0.3
enhancement and the spatial interface of v0.4 — including the two discovery scenarios whose
house rule is that no case may type the name of the object it discovers.

**106 of the 107 pass.** The one that does not is `152-pathological-sockets`, and v0.4.0 ships
it red on purpose rather than relaxing the budget — see
[What Is Not Built Yet](What-Is-Not-Built-Yet).

Since v0.4 the gate also runs the five fuzz targets of spec §35.6 — parser, serializers, remote
protocol, plugin protocol, system decoders — with a corpus and a bounded run, and a generated
provider conformance suite held against `docs/spec/providers/*.yaml` (`cargo xtask conformance`,
which refuses to emit a hole rather than generating one).

`scripts/gate.sh` refuses to run on `main` unless you set `ONO_ALLOW_MAIN=1`, because
implementation belongs on the `implementation` branch.

## Branches and tags

- `main` — the released product. `v0.4.0` is tagged here, 240 commits after `v0.3.0`.
- `implementation` — where work happens; promoted to `main` deliberately, by a human.
- `phase-a` … `phase-j` — one annotated tag per completed phase, so the tree after each phase
  stays findable.

```bash
git tag -n99 phase-c            # what Phase C delivered, and what proves it
git switch --detach phase-c     # the tree exactly as that phase left it
```

`main` is now what this wiki documents. `implementation` may be ahead of it; if you want
exactly v0.4.0, build the tag.

## How it was built

Test-driven and largely agent-driven, under the contract in `AGENTS.md`: no production code
before a failing test, every decision the spec does not fix made autonomously and recorded as
an ADR, and the run ends when `release-check.sh` passes rather than when someone declares
victory.

That is also the honest context for this wiki's favourite subject. The contract-first approach
produced a very complete design first and a partial implementation (v0.2.0), and the shell
was built to be candid about which is which. The same discipline closed the gap: a RED suite
per family, then the increments that turned it green. What remains is depth — polling where
subscriptions belong, privileged paths proven only by their refusal — and the board says so.

## Performance, treated as a product feature

Cold start, parse time and the first rows of `get process` are all measured inside the
container on every acceptance run, against the budgets in spec §34. In practice `ono -c true`
returns in single-digit milliseconds. Startup loads no plugin, queries no network-backed
configuration, and does not read history until you reach for it — and the acceptance suite
checks that rather than trusting it.

## Reading the source

```bash
git clone https://github.com/godspeed-you/ono-sendai
cd ono-sendai
cargo doc --open -p ono-value       # the value model is the best entry point
```

Start with `crates/ono-value` for how values work, `crates/ono-command/src/impls/mod.rs` for
exactly which commands this build registers, and `crates/ono-cli/src/native.rs` for how a
pipeline is split into native and external runs.

---

Back to [Home](Home).
