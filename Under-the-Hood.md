# Under the Hood

For the people who want to read along with the project rather than just use it. Everything
below lives in the [repository](https://github.com/godspeed-you/ono-sendai) on `main`.

## The documents that matter

| Path | What it is |
|---|---|
| `docs/ono_sendai_shell_spec_v0.2.md` | the base specification — 5 800 lines, immutable, checksummed |
| `docs/ono_sendai_shell_spec_v0.3_external_command_adapters.md` | an enhancement layered on it, for a later tranche |
| `docs/spec/` | the machine-readable contracts: commands, schemas, verbs, targets, errors, capabilities, grammar |
| `docs/reference/` | generated from `docs/spec/` — every command, verb, target, schema, error, capability |
| `docs/decisions/` | 41 architecture decision records |
| `docs/ACCEPTANCE.md` | what "finished" means, in boxes a script can check |
| `docs/STATE.md` | the work board, including the post-release backlog |
| `AGENTS.md` | the contract the development agents work under |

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

It also explains this wiki's recurring theme: a contract can exist without an implementation,
and the shell says so out loud rather than hiding the command.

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

## The architecture

22 crates, roughly in dependency order:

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
ono-provider-linux / -netlink / -systemd
ono-protocol     the link protocol, handshake, trust
ono-remote       both ends of a link, and the ssh transport
ono-kuang-protocol / -supervisor / -sdk / -testhost
ono-testkit      the test harness
ono-cli          the `ono` binary
```

Roughly 1 400 outcome tests across the workspace.

## The gate

```bash
scripts/gate.sh            # format, lint, test, contract check, docs
scripts/acceptance.sh      # a container, the real binary as a login shell, network cut
scripts/release-check.sh   # both, plus the release checklist
```

The middle one is the interesting one: it builds a clean Debian image, installs `ono` as an
unprivileged user's login shell, cuts the network, and asks the binary to prove each advertised
capability against a process table nobody tuned for the test — 35 cases, from "a person can do
ordinary work in ono instead of bash" through hostile filenames, live watches, a remote link
against a real child agent, and a KUANG/11 package loaded under the broker.

`scripts/gate.sh` refuses to run on `main` unless you set `ONO_ALLOW_MAIN=1`, because
implementation belongs on the `implementation` branch.

## Branches and tags

- `main` — the released product, the specification, the harness. Releases are tagged from here.
- `implementation` — where work happens; promoted to `main` deliberately, by a human.
- `phase-a` … `phase-j` — one annotated tag per completed phase, so the tree after each phase
  stays findable.

```bash
git tag -n99 phase-c            # what Phase C delivered, and what proves it
git switch --detach phase-c     # the tree exactly as that phase left it
```

If you build from `implementation` you may get more than this wiki documents — and also
whatever was mid-flight.

## How it was built

Test-driven and largely agent-driven, under the contract in `AGENTS.md`: no production code
before a failing test, every decision the spec does not fix made autonomously and recorded as
an ADR, and the run ends when `release-check.sh` passes rather than when someone declares
victory.

That is also the honest context for this wiki's favourite subject. The contract-first approach
produced a very complete design and a partial implementation, and the shell was built to be
candid about which is which — `declared but this build implements nothing for it` is a feature
of that discipline, not an accident.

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
