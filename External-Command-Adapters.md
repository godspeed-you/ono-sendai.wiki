# External Command Adapters

You already know `ps aux`, `df`, `ss -tln`, `ip route`, `lsblk`, `journalctl -u nginx` and
`git log`. Ono lets you keep typing them. When one of them is followed by a stage that works on
objects, the shell runs the real tool in its documented machine-readable form, decodes that, and
hands the stage typed records — the same `ono.process/1`, `ono.filesystem/1` or `ono.socket/1`
the native commands produce:

```text
local://~ > df | where available < 10GiB | select target available
TARGET                                      AVAILABLE
/sys/firmware/efi/efivars                  127.96 MiB
/run/credentials/systemd-resolved.service    1.00 MiB
/boot/efi                                    1.04 GiB
/run/user/1000                               6.08 GiB
/run/credentials/systemd-journald.service    1.00 MiB

local://~ > ps aux | sort memory desc | take 3 | select pid name memory
   PID  NAME                MEMORY
  2329  gnome-shell     350.35 MiB
  3595  claude-desktop  346.22 MiB
855671  2.1.286         339.75 MiB
```

Nothing scrapes the text you see on a terminal. Each adapter rewrites the invocation into the
tool's stable output format — `df --output`, `ps -o`, `ip -j`, `journalctl --output=json`,
`git log` with a fixed format — and decodes exactly that. Where that is not possible, the tool
runs as you typed it. This is the External Command Adaptation Layer, in the product since
v0.3, and as of Ono 0.6.3 it covers fourteen tools.

## When a command is adapted

What decides it is the **demand** of whatever receives the output:

| The output goes to | Demand | What runs |
|---|---|---|
| a stage defined over objects (`where`, `select`, `sort`, `count`, `enter`, …) | structured | the adapter, records |
| the terminal, with nothing after it | interactive | the adapter, rendered as an Ono table |
| a byte program (`grep`, `head`, `wc`), a redirect, a file | bytes | the program exactly as typed |
| `adapt <cmd>` | structured, forced | the adapter, or an error |
| `raw <cmd>` | none | the program exactly as typed, always |

So `ps aux | grep sshd` and `df > report.txt` behave exactly as they always did, and so does
anything printed through `raw`:

```text
local://~ > raw ps aux | head -2
USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root           1  0.5  0.0  27160 18404 ?        Ss   Okt01  34:21 /usr/lib/systemd/systemd --switch
```

At the prompt, a bare `df` or `ps aux` draws the table you know from `get filesystem` and
`get process`. When you want the tool's own text there, `raw df` gives it to you.

An adapter claims only the invocations it declares. `df` is adapted, `df -h` is not: human sizes
are a rendering, and the adapter cannot promise what a row means once `-h` changes it. An
undeclared invocation runs raw when the output goes to the terminal or to a program, and it is
refused when a typed stage needs records:

```text
local://~ > df -h | where available < 1GiB
ono: Ono-Sendai-E0903 adapter.unsupported_invocation adapter org.ono.compat.coreutils.df recognizes `df` but cannot guarantee structured semantics for `-h`
  `raw df -h` runs the program as typed; `df -h | from <format>` decodes its output yourself (spec v0.3 §1.16)
```

A program no adapter knows is never guessed at. A typed stage after it is a type error, with
the ways out named:

```text
local://~ > ls | where name == "x"
ono: Ono-Sendai-E0911 adapter.required_for_structured_pipeline `where` is defined over objects, and no adapter can give `ls` structured output
  `raw ls` runs the program as typed; `ls | from <format>` decodes its output yourself; `get command ls` lists what adapts it
```

(For `ls` itself the native spelling is `get dir`.)

## `raw` and `adapt`

`raw <program> [arguments]` is the guaranteed escape hatch: no argv rewrite, no decoder, no Ono
renderer, the program's own stdout, stderr and exit status. Bytes only — so a typed stage after
it is E0911 as well.

`adapt <program> [arguments]` is the opposite promise: records, or an error, never text. It is
how you ask for structure where the shell would otherwise print raw, and the only way in for an
adapter that is declared structured-only, such as `curl`:

```text
local://~ > adapt curl -s -m 5 https://example.com | select status url
STATUS  URL
   200  https://example.com/
```

`help raw` and `help adapt` have the full text; `exec:<program>` is a third, different tool —
it skips Ono's *native* commands of the same name and still lets adaptation follow the demand.

## `explain` shows the decision

Every adapted stage is visible in `explain`: which adapter answered, the argv that actually
runs, which fields the tool cannot report, and why the demand was what it was.

```text
local://~ > explain df | where available < 10GiB
PIPELINE
1. df
   resolution   `df` is not a native command
   input        bytes
   output       stream<ono.filesystem/1>
   demand       structured (`where available < 10GiB` consumes objects)
   adaptation   adapted by org.ono.compat.coreutils.df with limits: `uuid` is not reported by df; `label` is not reported by df; `read_only` is not reported by df; `device_number` is not reported by df; `device` is not reported by df; the version of /usr/bin/df is checked when the command runs, against >=8.21: planning runs nothing
   argv         df --block-size=1 --output=source,fstype,size,used,avail,target
   candidates   org.ono.compat.coreutils.df (the only candidate)
   streaming    yes
   note         resolved after the registry: a user function, an alias, or an executable on PATH (ADR-0011)

2. where available < 10GiB
   command      ono.data.where
   …
```

`explain raw df` says `adaptation bypassed (raw, spec v0.3 §1.17)`, and `explain ls` says
`adaptation raw (no adapter)`. The fields an adapter lists under its limits arrive as `null` —
unknown, never invented.

## The adapters

As of Ono 0.6.3 nine first-party packs carry 22 adapters for 14 tools. The generated matrix —
with every supported invocation, the version range each adapter was proven against, its schema
and its limits — is in the repository:
[docs/reference/adapters](https://github.com/godspeed-you/ono-sendai/blob/main/docs/reference/adapters/README.md).

| Tool | Adapted invocations (short form) | Records |
|---|---|---|
| `ps` | `ps aux`, `ps -ef`, `ps -e`, `ps -A`, `ps -u <user>`, `ps -p <pid>`, `ps -C <name>` | `ono.process/1` |
| `df` | `df [-a] [-l] [-t <fs>] [-x <fs>] [path …]` | `ono.filesystem/1` |
| `stat` | `stat [-L] <path …>` | `ono.file/1` |
| `find` | `find [path …] [tests …]` — every test, no action | `ono.file/1` |
| `ip` | `ip address`, `ip link`, `ip route`, `ip -6 route`, `ip neigh` | `ono.interface-address/1`, `ono.interface/1`, `ono.route/1`, `ono.neighbor/1` |
| `ss` | `ss -t…`, `ss -u…`, `ss -tu…` with `a`/`l`/`n`/`p`/`e`/`4`/`6` | `ono.socket/1` |
| `lsof` | `lsof [-n] [-P] [-i] [-U] [-p <pids>] [-u <users>] [-c <cmd>] [path …]` | `ono.open-file/1` |
| `lsblk` | `lsblk [-a] [-d] [device …]` | `ono.block-device/1` |
| `findmnt` | `findmnt [--real] [target]` | `ono.mount/1` |
| `lsns` | `lsns [-t type]` | `ono.namespace/1` |
| `journalctl` | `-u`, `-p`, `-n`, `--since`, `--until`, `-b`, `-k`, `-r`, `-g`, and `-f` as a live stream | `ono.journal-event/1` |
| `systemctl` | `systemctl list-units […]`, `systemctl show <unit …>` | `ono.service/1` |
| `git` | `git status […]`, `git log [-n] [--since] [--author] [--grep] […]` | `ono.git-status-entry/1`, `ono.commit/1` |
| `curl` | `adapt curl [-L] [-k] [-f] [-X] [-d] [-m] <url …>` — only through `adapt` | `ono.http-exchange/1` |

A few that show the range:

```text
local://~ > lsblk -d | where size > 1GiB | select name size
NAME        SIZE
sda   200.00 GiB

local://~ > findmnt --real | take 3
TARGET        SOURCE      FILESYSTEM  READ_ONLY
/             /dev/sda2   ext4        false
/snap/bare/5  /dev/loop0  squashfs    true
/boot/efi     /dev/sda1   vfat        false

local://~/git/ono-sendai-wiki > git log -n 3 | select author subject
AUTHOR         SUBJECT
Marcel Arentz  docs(wiki): completion inside a predicate, as of Ono 0.6.1
Marcel Arentz  docs(wiki): the Kubernetes pages move to the provider's own wiki
Marcel Arentz  docs(wiki): link the Kubernetes rough edges to the issues that...

local://~/git/ono-sendai-wiki > git status | select path state | take 3
PATH                 STATE
Coming-from-Bash.md  modified
Command-Index.md     modified
Configuration.md     modified
```

An adapter's schema is the native one, so field names are the native ones too: `ip address`
answers `interface` and `address`, and `git status` answers `state`. A misspelled field is
refused with a suggestion:

```text
local://~/git/ono-sendai-wiki > git status | select path status
ono: Ono-Sendai-E0202 type.unknown_field unknown field `status` on GitStatusEntry
  perhaps: state
```

Adapted records enter the spatial index like native ones: `ip link | where name == "lo" | enter`
stands you in the same interface place `enter interface lo` reaches.

### Versions

Each adapter declares the version range it was tested with, and the shell probes the installed
tool before it trusts a format. A tool outside the range is refused when structure is demanded
(E0904) and runs raw otherwise. This catches substitutes too: on a system whose `stat` is the
Rust `uutils` implementation, the GNU-format adapter does not recognise it and says so:

```text
local://~ > stat /etc/hostname | select name size
ono: Ono-Sendai-E0904 adapter.version_incompatible adapter org.ono.compat.coreutils.stat supports >=8.0, found no detectable version
  `raw stat /etc/hostname` runs the program as typed; `stat /etc/hostname | from <format>` decodes its output yourself (spec v0.3 §1.16)
```

`get file` answers the same question natively.

## The errors

All eleven are structured values, catchable like any other (`$err.name`), with the details in
their metadata. [Errors and Exit Codes](Errors-and-Exit-Codes) has the full table.

| Code | Name | When |
|---|---|---|
| E0901 | `adapter.not_available` | structure was demanded and no adapter answers the invocation |
| E0902 | `adapter.disabled` | an adapter exists but is switched off in this context |
| E0903 | `adapter.unsupported_invocation` | the adapter knows the tool, not this combination of options |
| E0904 | `adapter.version_incompatible` | the installed version is outside the tested range |
| E0905 | `adapter.executable_mismatch` | the program that resolved on `PATH` is not the one the adapter names |
| E0906 | `adapter.rewrite_failed` | the invocation could not be turned into its machine form — an adapter defect |
| E0907 | `adapter.decode_failed` | the output was not what the decoder expects; the raw bytes are kept |
| E0908 | `adapter.schema_violation` | the adapter decoded a value outside its schema — an adapter defect |
| E0909 | `adapter.capability_denied` | the adapter's package may not run this executable |
| E0910 | `adapter.conflict` | two adapters claim the invocation and nothing separates them |
| E0911 | `adapter.required_for_structured_pipeline` | a stage needs objects and no adapter can give them |

In every case the program itself stays one `raw` away.

## Rough edges in this build

- `ip -4 route` and `ip -4 address` put the `-4` after the subcommand when they rewrite it, and
  `ip` rejects that (`Error: any valid prefix is expected rather than "-4"`). `ip route` and
  `ip address` without the family flag work.
- `git log` keeps a stray newline in front of the hash of every commit after the first, so
  `select hash` shows `\u{a}3443f58…`. The other fields are right.
- A typed stage that stops reading early — `journalctl -n 20 | take 2` — ends the tool with
  SIGPIPE, and the shell reports that as `external.exit_nonzero … status 141` after the rows.
  The rows are correct; the error is noise.
- The E0911 hint for a `raw` command doubles the prefix (`` `raw raw df -h` runs the program as
  typed ``), and the `get command <tool>` it points to lists nothing for an external tool.

## Writing your own

A KUANG/11 package can ship a declarative adapter with no code — the same contract the
first-party packs use, under the same capability broker, which grants a package exactly the
executables its manifest names. See [Plugins (KUANG/11)](Plugins-KUANG-11).

---

Related: [Running Unix Programs](Running-Unix-Programs) for everything that stays text, and
[Pipelines](Pipelines) for the seam between bytes and objects.
