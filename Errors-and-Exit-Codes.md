# Errors and Exit Codes

Errors in Ono are values with stable codes. The code never changes meaning, so a script may
match on it, and the human message may improve without breaking anything. This page describes the
taxonomy as of Ono 0.8.0: 181 codes in the core catalogue (`docs/contracts/errors.yaml`), of which
39 carry the KUANG/11 prefix `Ono-Sendai-K11`. Three arrived after v0.6.3: `io.busy` (E0305,
v0.6.4) and the two result-reference codes E2001 and E2002 (v0.7). The generated
[errors reference](https://github.com/godspeed-you/ono-sendai/blob/main/docs/reference/errors.md)
in the repository carries the full help text of each one.

## Reading an error

```text
local://~ > get process | select cpy
ono: error: Ono-Sendai-E0202 type.unknown_field unknown field `cpy` on Process
  help: perhaps: cpu
```

The first line is the headline, and it carries four parts in this order. `error` is the
severity, as a word; colour, where there is any, only repeats it. `Ono-Sendai-E0202` is the code.
`type.unknown_field` is the name — the machine-readable selector that `try`/`catch` and
predicates over error values use, printed on the line itself since v0.6. The rest of the line is
the message.

Under the headline come only the parts the error carries, each labelled (since v0.7, ADR-1236):
`target:` names the object the error is about, one `caused by:` line per error it was raised
from, outermost first, and `help:` says what to do about it — usually the actual answer. An error
without help shows no help line; nothing is made up to fill a gap. v0.6 wrote the headline
without `error:` and the help unlabelled, so a script that matched the whole stderr line has to
follow; one that matches the code or the name is unaffected.

```text
local://~ > read file /no/such/file
ono: error: Ono-Sendai-E0301 io.not_found /no/such/file: No such file or directory (os error 2)
  target: /no/such/file
```

Between the headline and the labelled lines, a refusal prints the fields that decided it, one
`key: value` line each (since v0.6.3, ADR-0938) — the stage that refused, the ceiling and the
limit, what was consumed, the setting that holds the limit, and for a plugin or a link the control
or the reason that denied it. They are the same fields the error value carries in its `metadata`,
printed at a terminal and redirected alike:

```text
local://~ > set config limits.materialize_items = 10; get process | sort pid | count
ono: error: Ono-Sendai-E1101 resource.item_limit sort reached its 10 values budget after 11 values
  stage: sort
  ceiling: values
  limit: 10
  consumed: 11
  setting: limits.materialize_items
  help: narrow the input, or raise `limits.materialize_items` deliberately
```

When several values of a stream raise the same error, it is reported once, with a line counting
the others — `the same error for 293 more values` — and failures that say different things are
each reported (since v0.7). An instant in a message reads as the wall clock in the session's
zone, as the prompt and the tables read it; the message `catch` sees is unchanged.

A script reads them from the error, never from the text: `catch e { $e.metadata }`. Counting
stderr lines (`2>&1 | head -2`) reads a different part of a refusal since v0.6.3.

Match on the **name** when you can. Codes are stable too, but twice in the project's history a
specification numbered a family into a block that was already spent, and the names were kept
exactly while the numbers moved (ADR-0610, ADR-0801).

## The taxonomy

The set is closed and additive: codes are never renumbered, removed, or re-pointed at a
different meaning. Families are grouped by hundreds.

### Parse — `parse.*`, E0001–E0002

| Code | Name | Meaning |
|---|---|---|
| E0001 | `parse.syntax` | not valid Ono syntax; more typing will not fix it |
| E0002 | `parse.incomplete` | the input ended mid-construct — an open string, bracket or block |

The distinction exists so the line editor can tell "still typing" from "wrong".

### Resolution — `resolve.*`, E0101–E0104

| Code | Name | Meaning |
|---|---|---|
| E0101 | `resolve.command_not_found` | no keyword, function, native command or executable answers to this name |
| E0102 | `resolve.target_not_found` | the verb is known, the target is not |
| E0103 | `resolve.ambiguous` | two contributed commands claim one name; qualify it |
| E0104 | `resolve.not_in_build` | the command belongs to a tier this build was compiled without *(new in v0.6.2)* |

E0101 carries a help line that says where it looked:

```text
local://~ > nonesuch
ono: error: Ono-Sendai-E0101 resolve.command_not_found command not found: nonesuch
  help: no keyword, native command or executable on PATH answers to this name
local://~ > echo:emit
ono: error: Ono-Sendai-E0101 resolve.command_not_found unknown namespace `echo`
  help: the namespaces are `ono:`, `exec:`, `fn:` and a loaded package's name (ADR-0011, spec §31.22)
local://~ > get nonesuch
ono: error: Ono-Sendai-E0102 resolve.target_not_found `get` has no target `nonesuch`
  help: `help get` lists its targets
```

E0104 is the answer of the static **core build** (see [Install](Install)) to a command of a tier
it leaves out — `map`, `at`, `plan`, `adapt`, `link host`, `load plugin`. The refusal names the
tier, for example ``Ono-Sendai-E0104 resolve.not_in_build `map` belongs to the spatial systems
interface (spec v0.4), which this core build of ono does not include``, and the status is 126:
found, and not executable here. The full build never produces it.

`enter` is the one verb that never answers E0102: every `enter` is a navigation, so a failed one
answers `spatial.not_found` (E1001, below). An unknown target is E0102 inside a pipeline too
since v0.7: `get frobnicate | take 1` fails as `get frobnicate` does, where v0.6 reported
`adapter.required_for_structured_pipeline`. Over a link, since v0.7.1, an agent serves none of its
account's shell-session state: `get host`, `get job`, `get plugin`, `get audit` and the other
session targets find no provider inside a link frame and answer E0102.

### Type — `type.*`, E0201–E0203

| Code | Name | Meaning |
|---|---|---|
| E0201 | `type.mismatch` | a value was not the type the operation needs |
| E0202 | `type.unknown_field` | the schema has no such field |
| E0203 | `type.invalid_unit` | unknown unit, or two incompatible dimensions compared |

E0201 also answers an evaluated argument that does not fit its declaration (since v0.6.3,
ADR-0937) — `get command --verb ["get"]` used to drop the filter and list the whole registry —
and a background job that would change directory (ADR-0955):

```text
local://~ > get command --verb ["get"]
ono: error: Ono-Sendai-E0201 type.mismatch `--verb` of `get command` is declared `string`, and its value is a `list`
  help: give `--verb` a `string`; `help get command` lists what each parameter takes
local://~ > fn go() { cd /etc }
local://~ > go &
[%1]
local://~ > fg %1
ono: error: Ono-Sendai-E0201 type.mismatch a background job cannot change the working directory: `cd` would move the shell with it
  help: a job runs where it was started; `cd` before backgrounding it, or give the program its directory (`make -C <dir>`, `sh -c 'cd <dir> && …'`) (ADR-0955)
```

A value that fits behaves as the word would: `--verb ("get")`, or `--verb $verb` holding a string.
E0201 is also how `add`, `remove` and `set package` refuse a package name or version that is not
exactly one package (since v0.6.6, ADR-1084) — a name beginning with `-`, a glob or a provide on
an rpm host — and how `add client-key`, `set client-key --label` and host pinning refuse a label
that is not one word (since v0.7.1, ADR-1441).

E0202 also answers a setting that does not exist, and E0201 a setting given the wrong type, or a
command missing a value it needs:

```text
local://~ > set config no.such.key = 1
ono: error: Ono-Sendai-E0202 type.unknown_field there is no setting `no.such.key`
  help: `get config` lists every setting
local://~ > set config render.table.max_rows = "many"
ono: error: Ono-Sendai-E0201 type.mismatch `render.table.max_rows` is an int, and a string is not one
  help: `render.table.max_rows` is declared as int; the setting keeps its current value
local://~ > changes
ono: error: Ono-Sendai-E0201 type.mismatch `changes` needs `--since`, the instant to compare against
  help: `changes --since 10m` or `changes --since 12:00` (v0.5 §13.1)
```

### I/O and permission — `io.*`, E0301–E0305

| Code | Name | Meaning |
|---|---|---|
| E0301 | `io.not_found` | the path or resource does not exist |
| E0302 | `io.permission_denied` | the operating system refused |
| E0303 | `io.already_exists` | it exists and would have been overwritten |
| E0304 | `io.not_directory` | a path component is not a directory |
| E0305 | `io.busy` | another process holds the resource, so it cannot be used this way right now *(new in v0.6.4)* |

E0302 doubles as the fallback for an I/O failure with no more precise code, so the *kind* is
always "the system would not do this for me" — and the message carries the truth. `EMFILE` reads
as "too many open files".

E0305 keeps "something else holds it" apart from "you may not" (ADR-0962). Running a program that
is still open for writing answers it, with status 126:

```text
local://~/work > ./build.sh; echo $status
ono: error: Ono-Sendai-E0305 io.busy running /home/operator/work/./build.sh: Text file busy (os error 26)
126
```

It is also what an update of `trusted_hosts` or `authorized_clients` gets when another process
holds the store's lock for more than three seconds (since v0.6.6, ADR-1041), and what
`set terminal sane` answers where the terminal belongs to another process group (since v0.7).

A mutation that finds nothing to act on answers E0301 inside its result row, beside the rows that
did act. `remove container nonesuch` produces one `failed` row whose error reads:

```text
local://~ > remove container nonesuch | select error.code error.name error.message | to json
[{"code":"Ono-Sendai-E0301","name":"io.not_found","message":"DELETE /containers/nonesuch?force=false&v=false: No such container: nonesuch"}]
```

### Provider — `provider.*`, E0401–E0407

| Code | Name | Meaning |
|---|---|---|
| E0401 | `provider.unavailable` | the backing system is absent or not running here |
| E0402 | `provider.unsupported` | this provider does not implement that capability |
| E0403 | `provider.schema_violation` | a provider emitted a value outside its own schema — a defect, report it |
| E0404 | `provider.inconclusive` | the answer is empty or incomplete, and that establishes nothing about the system |
| E0405 | `provider.authentication_failed` | the external system did not accept the provider's credential |
| E0406 | `provider.authorization_denied` | the external system refused the operation to that identity |
| E0407 | `provider.rate_limited` | the external system asked the provider to slow down |

E0404–E0407 arrived in v0.4.2 for providers of external systems — a KUANG/11 package that talks
to an API keeps "nothing there" apart from "I could not tell", and "who are you?" apart from "you
may not".

### External — `external.*`, E0501–E0502

| Code | Name | Meaning |
|---|---|---|
| E0501 | `external.exit_nonzero` | an external process exited non-zero |
| E0502 | `external.signal` | an external process was killed by a signal |

A signalled process did not choose its status, so treat it differently from a non-zero exit.

### Remote — `remote.*`, E0601–E0605, E1201–E1204, E1501–E1502

| Code | Name | Meaning |
|---|---|---|
| E0601 | `remote.unreachable` | the link could not be established, or was lost |
| E0602 | `remote.protocol_mismatch` | the peer speaks an incompatible protocol version |
| E0603 | `remote.host_key_changed` | the host presented a different key |
| E0604 | `remote.identity_permissions` | this machine's identity file is readable or writable by someone other than its owner |
| E0605 | `remote.peer_unauthenticated` | the peer did not prove possession of a key |
| E1201 | `remote.unauthenticated` | the connecting client presented no key, so there is nobody to authorize |
| E1202 | `remote.unauthorized` | the client is authenticated and not listed in the agent's `authorized_clients` |
| E1203 | `remote.capability_denied` | the client is authorized, and not for the capability this request needs |
| E1204 | `remote.authorization_store_invalid` | the authorization store could not be loaded, so nothing is authorized |
| E1501 | `remote.connection_limit` | the listening agent already holds as many connections as it may |
| E1502 | `remote.handshake_timeout` | the peer did not complete TLS and negotiation in time |

E0603 is a refusal, not a warning. Do not override it because it is inconvenient: a changed key
is indistinguishable from an interception. Verify out of band, then record the new one on
purpose — `set host-key <host> --fingerprint sha256:…`, a deliberate command precisely so that
re-trusting is an act and never a keystroke. An **unpinned** host is refused before any of this,
with `Ono-Sendai-E0702 safety.policy_denied`: trusting a machine you have never seen is a policy
decision. `add host-key` is how you make it.

E1201–E1204 are the agent's side of the same idea, since v0.4.1. E1202 carries the client's
fingerprint, so the fix — `add client-key sha256:… --label <name>` on the agent's host — can be
read straight off the refusal. See [Remote Links](Remote-Links).

Since v0.6.6 a refusal says what its census row lets cross the wire (ADR-1056): E1202 carries
`peer_fingerprint` and `store_present`, E1501 `ceiling` and `limit`, E1502 `timeout_ms`, and each
its `denied_because`. E1501 and E1502 are
`retryable: true` at the client, and a refused peer is no longer told where the agent keeps its
store. Since
v0.7.1 an observing client asking for `read file`, `tail file` or `get env` over a link meets
E1203 with `denied_because=read_not_granted`, until the agent's operator grants `file.read` or
`env.read` by name (ADR-1416).

### Safety — `safety.*`, E0701–E0702

| Code | Name | Meaning |
|---|---|---|
| E0701 | `safety.confirmation_required` | this context cannot ask for the confirmation the operation needs |
| E0702 | `safety.policy_denied` | a configured policy forbids it |

```text
local://~ > get process | stop process
ono: error: Ono-Sendai-E0701 safety.confirmation_required `stop process` would act on 264 objects, which is more than the bulk threshold of 100
  help: nothing was changed. Write `--confirm` to act on all 264 (spec §17.4), or narrow the selection
```

The threshold is the setting `safety.confirm.bulk_threshold` (default 100). E0701 is also the
answer of a destructive command in a script (`stop socket` without `--confirm`), of
`install plugin` without `--confirm`, and of `protect`, `resume plan` or a gated `apply` outside a
terminal. Since v0.6.5 a contributed command declared `risk: destructive` needs `--confirm` on
every run, in a script and at a terminal alike, and is refused with E0701 before its package is
loaded (ADR-1001). E0702 is what a config file gets when it tries to run something, and what `load plugin`
gets for a package that `set plugin --enabled false` has disabled.

### Streams — `stream.*`, E0801–E0803

| Code | Name | Meaning |
|---|---|---|
| E0801 | `stream.unbounded_operation` | a bounded operation met an unbounded stream |
| E0802 | `stream.cancelled` | the stream was cancelled; values already delivered stay valid |
| E0803 | `stream.backpressure_timeout` | a consumer did not accept values in time |

Ctrl-C at a live view ends it without an error line since v0.7; the status stays 130, and a
`stream.cancelled` that is not your own Ctrl-C is reported as before. Since v0.6.5 a contributed
command whose package answers `cancelled` without having been cancelled ends with
`stream.cancelled` and status 1, after the values it sent (ADR-0992).

### Adapters — `adapter.*`, E0901–E0911

The v0.3 adapter layer, which turns the output of `ps`, `df`, `ss`, `git log`, `journalctl` and
friends into values by declared contract. Details:
[External Command Adapters](External-Command-Adapters).

| Code | Name | Meaning |
|---|---|---|
| E0901 | `adapter.not_available` | no adapter answers to this invocation, and structured output was required |
| E0902 | `adapter.disabled` | an adapter exists and is switched off in this context |
| E0903 | `adapter.unsupported_invocation` | the adapter knows the program, and not this combination of options |
| E0904 | `adapter.version_incompatible` | the program's version is outside the range the adapter was tested with |
| E0905 | `adapter.executable_mismatch` | the program that resolved is not the one the adapter's contract names |
| E0906 | `adapter.rewrite_failed` | the invocation could not be turned into its machine-oriented form |
| E0907 | `adapter.decode_failed` | the program's output was not what the decoder expects |
| E0908 | `adapter.schema_violation` | the adapter decoded a value outside its own schema |
| E0909 | `adapter.capability_denied` | the adapter's package may not run this program |
| E0910 | `adapter.conflict` | two adapters claim the invocation and nothing separates them |
| E0911 | `adapter.required_for_structured_pipeline` | a stage demanded objects and no adapter can give them |

The one you will meet is E0911, and its help line is the fix:

```text
local://~ > ls /nonexistent | count
ono: error: Ono-Sendai-E0911 adapter.required_for_structured_pipeline `count` is defined over objects, and no adapter can give `ls /nonexistent` structured output
  help: `raw ls /nonexistent` runs the program as typed; `ls /nonexistent | from <format>` decodes its output yourself; `get command ls` lists what adapts it
```

### Spatial — `spatial.*`, E1001–E1014, E1401

Navigation has its own family, because "it is gone" and "there is no such thing" are different
answers and a shell that gave you one for both would be lying about one of them.

| Code | Name | Meaning |
|---|---|---|
| E1001 | `spatial.not_found` | no place, object or alias answers to this selector |
| E1002 | `spatial.ambiguous_selector` | more than one does, and none of them is the obvious one |
| E1003 | `spatial.not_enterable` | the object exists and is not a place you can stand in |
| E1004 | `spatial.no_relation` | no relation of that name leaves this place |
| E1005 | `spatial.no_parent` | `up` from a place with no canonical parent — the root |
| E1006 | `spatial.history_empty` | `back` with nothing in the trail |
| E1007 | `spatial.destination_gone` | the place is a tombstone: it existed, you were there, it ended |
| E1008 | `spatial.permission_denied` | you may not see the objects or relations behind this place |
| E1009 | `spatial.unsupported` | no provider answers for it — or `spatial.enabled` is false |
| E1010 | `spatial.stale` | the index's answer is older than this operation accepts |
| E1011 | `spatial.remote_unavailable` | the remote host this place belongs to cannot be reached |
| E1012 | `spatial.scope_violation` | the movement would cross a boundary this session may not cross |
| E1013 | `spatial.map_too_large` | the map exceeds its node budget and cannot be drawn honestly |
| E1014 | `spatial.identity_conflict` | two observations claim to be one object and their identities disagree |
| E1401 | `spatial.cost_refused` | the planner estimated the query beyond the interactive budget and refused it |

The three you will actually meet:

```text
local://~ > follow compute
ono: error: Ono-Sendai-E1004 spatial.no_relation `compute` is a canonical child, not a relationship edge
  help: `enter COMPUTE` moves into it; `follow` traverses relationships only (spec v0.4 §6.4, §11.1)

local://~ > enter process/4000000
ono: error: Ono-Sendai-E1001 spatial.not_found no place is called `process/4000000`
  help: `find place <text>` searches the spatial index (spec v0.4 §6.8)

local/process/sleep://~ > follow children
ono: error: Ono-Sendai-E1007 spatial.destination_gone destination no longer exists: `sleep` ended 0s ago
  help: a tombstone keeps the place and its trail record; it does not accept actions that need the object to be there (spec v0.4 §10.3, §40)
```

**E1002 never opens a picker in a script.** Ambiguity is deterministic and fails, with the
candidates listed in the error's metadata. That is what makes a spatial pipeline in a cron job
behave the way it did at your terminal.

E1001 is also the answer of `why <target>` for a target that does not resolve (since v0.6.6,
ADR-1066): `why service nginx` on a host without nginx is refused, and at a past coordinate a
target the history does not hold is `temporal.not_recorded` (E1302).

### Resources — `resource.*`, E1101–E1103

| Code | Name | Meaning |
|---|---|---|
| E1101 | `resource.item_limit` | an operation reached the number of values it may retain |
| E1102 | `resource.byte_limit` | an operation reached the number of bytes it may retain |
| E1103 | `resource.materialization_limit` | an operation that must see its whole input may not materialize this one |

The limits are the `limits.*` settings ([Configuration](Configuration)); `inspect limits` shows
the effective values. A `sort` that meets more input than its budget stops with E1101 or E1102
once it has read past the limit. A budget of **zero** admits nothing, so since v0.6.3 a stage that
must hold its input refuses with E1103 before it reads anything (ADR-0934); `measure` holds
nothing and keeps working:

```text
local://~ > set config limits.materialize_items = 10; get process | sort pid | count
ono: error: Ono-Sendai-E1101 resource.item_limit sort reached its 10 values budget after 11 values
  stage: sort
  ceiling: values
  limit: 10
  consumed: 11
  setting: limits.materialize_items
  help: narrow the input, or raise `limits.materialize_items` deliberately
local://~ > set config limits.materialize_items = 0; get process | sort pid | count
ono: error: Ono-Sendai-E1103 resource.materialization_limit `sort` must hold its whole input, and its budget admits nothing: `limits.materialize_items` is 0 values
  stage: sort
  ceiling: values
  limit: 0
  setting: limits.materialize_items
  help: a budget of zero means no values permitted, not unlimited (v0.4.1 §22.2); raise `limits.materialize_items` deliberately, or leave `sort` out
```

An unbounded upstream is a different refusal, E0801 (`stream.unbounded_operation`); the shell
raises E1103 only for a budget of zero, and the generated reference now says so too.

The same two codes bound more than `sort`:

- `changes` refuses a window of more than 50,000 events with E1101 and status 1 (since v0.6.6,
  ADR-1067); its metadata names the stage, the limit and the window, and its help says to narrow
  `--since`/`--until` or name a target.
- `read file` reads at most 128 MiB into its one value, and refuses a larger file with E1102
  before it is opened; over a link the bound is one frame, 1 MiB (since v0.7.1, ADR-1425). A
  character or block device or a socket is `provider.unsupported` (E0402). `tail file` and
  `get file` reach larger files.
- A KUANG/11 instance may add 1,000 records with `audit.log` and 1,000 with `audit.event`, each
  at most 16 KiB; the next is E1101 or E1102 (since v0.7.1).

### Temporal — `temporal.*`, E1301–E1314 *(new in v0.5)*

v0.5 §34 numbers this family E1101–E1114, a block v0.4.1 had already spent; the names are kept and
the codes take E1301–E1314 (ADR-0610). Details: [Time and History](Time-and-History).

| Code | Name | Meaning |
|---|---|---|
| E1301 | `temporal.invalid_time` | the selector cannot resolve — a future instant, an unknown event reference |
| E1302 | `temporal.not_recorded` | no evidence source covers that time or scope |
| E1303 | `temporal.out_of_retention` | the history existed and retention removed it |
| E1304 | `temporal.read_only` | a mutation while the session observes the past |
| E1305 | `temporal.present_only` | an operation bound to the present, attempted in historical context |
| E1306 | `temporal.ambiguous_event` | a query resolves to more than one equally valid event |
| E1307 | `temporal.store_unavailable` | the temporal store cannot be accessed |
| E1308 | `temporal.store_corrupt` | the ledger failed its integrity check |
| E1309 | `temporal.permission_denied` | history exists and this session may not read it |
| E1310 | `temporal.unsupported_source` | the source cannot provide that temporal capability |
| E1311 | `temporal.coverage_gap` | the operation needs an interval with a material unsupported gap |
| E1312 | `temporal.clock_uncertain` | the strict ordering asked for cannot be established |
| E1313 | `temporal.recorder_not_running` | the operation needs a running recorder |
| E1314 | `temporal.recorder_already_running` | `start recorder` while it already runs |

```text
local://~ > at -10m
ono: error: Ono-Sendai-E1302 temporal.not_recorded nothing recorded 2026-12-06 13:31:35 +01:00 for host:example
  help: ono.session did not answer; ono.recorder did not answer (disabled)
```

The instant reads as the wall clock in the session's zone since v0.7. An event lookup —
`at event`, `inspect event`, `why event` — says what happened since v0.6.6 (ADR-1065): E1306
with the candidates when the reference fits several events, E1303 for an event this session
showed and the ledger has since dropped, E1307 when recording was asked for and could not
start, and the store's own refusal otherwise; v0.6.5 answered E1301 for all of them. Damage a
read meets in the ledger is E1308 (since v0.6.6, ADR-1068): the whole-file check runs in the
background of a recording shell, and a store that fails it is refused from then on until
`remove temporal-history` recovers it.

### KUANG/11 acquisition — `plugin.*`, E1601–E1607

| Code | Name | Meaning |
|---|---|---|
| E1601 | `plugin.not_found` | no installed package and no catalog entry answers to the reference |
| E1602 | `plugin.reference_ambiguous` | a short name resolves to more than one package |
| E1603 | `plugin.catalog_unavailable` | the catalog names a release whose artifact this build cannot reach |
| E1604 | `plugin.release_not_compatible` | no offered release can run on this host |
| E1605 | `plugin.source_conflict` | two sources offer the same version with different content; `--source` decides |
| E1606 | `plugin.transport_refused` | the artifact would travel over a transport policy does not allow |
| E1607 | `plugin.source_root_rejected` | a system source root is writable by ordinary users and was not searched |

```text
local://~ > load plugin dev.example.old
ono: error: Ono-Sendai-E1601 plugin.not_found no installed package answers to `dev.example.old`
  help: `get plugin` lists the installed set by id and name; `find plugin <word>` searches the catalogs (K11P §10)
```

### Change, recovery, transaction — E1701–E1729, E1801–E1820, E1901–E1902 *(new in v0.6)*

Fifty-one codes: the change family (`change.*`), the recovery family (`recovery.*`) and two
`transaction.*` refusals. The table in [Changing Things](Changing-Things#errors) lists the ones
you meet in ordinary use with what each means and what to type next; the whole list is in the
generated reference. The shape to remember:

| Codes | Names | What they cover |
|---|---|---|
| E1701–E1710 | `change.plan_not_sealed` … `change.plan_store_corrupt` | the plan as an object: sealed, expired, applying elsewhere, drifted, not found, ambiguous, store trouble |
| E1711–E1716 | `change.target_unresolved` … `change.precondition_failed` | what can be planned: a selector matching nothing, an opaque command, a plan made in the past |
| E1717–E1721 | `change.prepare_failed` … `change.verification_missing` | the run: protection failed (nothing mutated), an action failed, verification failed or unanswered |
| E1722–E1729 | `change.irreversible_not_accepted` … `change.resume_refused` | gates and authority: acknowledgements, bulk guard, remote state, privilege, capability, resume |
| E1801–E1820 | `recovery.provider_unavailable` … `recovery.plan_incomplete` | recovery points and restores: assets, coverage, newer-state conflicts, destructive history, offline and reboot, cleanup |
| E1901–E1902 | `transaction.atomicity_unavailable`, `transaction.cross_provider_not_atomic` | a transaction asked of something that cannot give one |

```text
local://~ > plan sh -c "rm -rf /nowhere"
ono: error: Ono-Sendai-E1714 change.opaque_action_forbidden `sh -c rm -rf /nowhere` cannot be planned, because Ono cannot reason about what it touches
  help: v0.6 §6.2: an arbitrary command has no declared target scope or side effects. §6.3's `opaque action` entry exists where an operator accepts that; it classifies impact and reversibility as unknown and earns no protection from a snapshot taken for something else
```

### Result references — `result.*`, E2001–E2002 *(new in v0.7)*

| Code | Name | Meaning |
|---|---|---|
| E2001 | `result.expired` | the result `@-N` names was retained once and has left the bounded result history |
| E2002 | `result.not_retained` | no retained result answers to the reference: none that far back, or the result was withheld because it held a secret |

A reference that no longer answers fails explicitly: never `null`, never another result's values,
never a re-run of the command. The metadata names the limit that evicted it —
`limits.history_results`, `limits.history_bytes_total` or `limits.history_result_age_ms`:

```text
local://~ > set config limits.history_results = 1; get process 1; get process 1; @-2
...
ono: error: Ono-Sendai-E2001 result.expired `@-2` names result 1 (1 Process value), which has expired: evicted to keep `limits.history_results`
  help: nothing was run again to answer it (v0.7 §17.3); run the command again for its current answer, or raise the limit deliberately

$ ono -c '@-1'
ono: error: Ono-Sendai-E2002 result.not_retained `@-1` names no result: this session has retained none yet
  help: `@-1` is the newest result that had values (v0.2 §20.2, ADR-1192)
```

v0.6 failed `resolve.target_not_found` at the head of
a pipeline and answered `null` inside a stage, so `where @-9 == null` passed; an `@N` past the end
of the current result is still `resolve.target_not_found`. See
[Output and Rendering](Output-and-Rendering#results-you-can-reuse).

### KUANG/11 runtime — `Ono-Sendai-K11NNN`

The extension runtime has its own prefix, grouped by hundreds:

| Range | Names | What they cover |
|---|---|---|
| K11001–K11005 | `package.invalid`, `package.incompatible`, `package.integrity_failed`, `package.signature_invalid`, `publisher.untrusted` | the package itself |
| K11101–K11105 | `load.capability_denied`, `load.dependency_missing`, `load.dependency_cycle`, `load.runtime_unavailable`, `load.component_not_compiled` | loading |
| K11201–K11207 | `runtime.trap`, `runtime.timeout`, `runtime.memory_limit`, `runtime.protocol_violation`, `runtime.schema_violation`, `runtime.backpressure_failure`, `runtime.concurrency_limit` | a running instance |
| K11301–K11303 | `capability.denied`, `capability.scope_violation`, `capability.lease_expired` | the broker |
| K11304–K11309 | `permission.required`, `permission.denied`, `permission.invalid_profile`, `permission.invalid_mapping`, `permission.scope_unavailable`, `permission.escalation_requires_confirmation` | the permission layer of v0.4.3 |
| K11401–K11402 | `state.quota_exceeded`, `state.migration_failed` | plugin state |
| K11501 | `view.protocol_error` | views |
| K11601–K11604 | `model.provider_unavailable`, `model.policy_denied`, `assistant.tool_invalid`, `assistant.context_denied` | models and assistants |
| K11701–K11702 | `remote.extension_unavailable`, `remote.policy_denied` | extensions across a link |
| K11801–K11803 | `plugin.confinement_failed`, `plugin.resource_limit_failed`, `plugin.no_new_privs_failed` | a confinement control that could not be installed; the plugin did not start |
| K11901 | `contribution.refused` | a contribution declined to act under a safety rule of its own |

The one you are most likely to meet since v0.6.2 is K11105, after placing a component package by
hand or after an upgrade that changes the WebAssembly engine — v0.6.4, v0.6.6 and v0.7.1 each
moved wasmtime, so each asked for it once. It names the command that fixes it:

```text
local://~ > load plugin dev.example.echo
ono: error: Ono-Sendai-K11105 load.component_not_compiled the component of `dev.example.echo` (/home/operator/.config/ono/plugins/dev.example.echo/runtime/echo.wasm) has not been compiled for this shell (no artifact in `/home/operator/.cache/ono/kuang/compiled` or `/usr/lib/ono-sendai/kuang-compiled`); run `kuang-compile /home/operator/.config/ono/plugins/dev.example.echo/runtime/echo.wasm`
  help: `kuang-compile` compiles a component once, for this engine release and this architecture (ADR-0914, ADR-0916); `install plugin` runs it, and an engine upgrade or a changed component needs it again
```

## Exit codes

| Status | Meaning |
|---|---|
| 0 | success |
| 1 | the command ran and failed |
| 2 | the command line could not be understood — usage or parse error, an unknown `--color` word included; also `ono deck` with `deck.fallback = exit` where the Deck cannot start |
| 126 | found but not executable — including a command of a tier the core build leaves out, and a program still open for writing (`io.busy`) |
| 127 | could not be resolved at all |
| 128+N | terminated by signal N |
| 74 | the interactive shell could not open or write its command history, with `history.strict_durability = true` *(new in v0.7)* |
| 130 | interrupted by Ctrl-C |
| 141 | the reader went away: a line whose redirected output nobody reads any more ends with it, and the shell carries on; the shell itself exits 141 when its own standard output is gone |

```text
local://~ > false ; echo $status
1
local://~ > /etc/hostname ; echo $status
ono: error: Ono-Sendai-E0302 io.permission_denied /etc/hostname: not executable
126
local://~ > nonesuch ; echo $status
ono: error: Ono-Sendai-E0101 resolve.command_not_found command not found: nonesuch
  help: no keyword, native command or executable on PATH answers to this name
127
```

An external program's own status passes through unchanged, including 126, 127 and 128+N when
the program chose them itself. Ono only originates those values when it is Ono that failed to
execute, or that observed the signal.

A pipeline's status is its last stage's — of a pipeline that *ran*. A pipeline that could not be
built runs nothing at all.

There is no `pipefail` mode. The full vector of per-stage statuses is kept on the history entry
as structured data, so a hidden global switch was never needed.

### A failed row is exit status 1

A mutation whose `ActionResult` has any `failed` row exits **1**:

```text
local://~ > get process 1 | stop process ; echo $status
TARGET                               OPERATION         STATUS  CHANGED  DURATION
ono.process/1[1, 2026-10-01T07:0...  ono.process.stop  failed  false         7ms
1
```

The rows are still there for a script that wants the detail — `where status == failed` works,
and dotted paths reach *into* the error:

```text
local://~ > stop process 4000000 | select error.code | to json
[{"code":"Ono-Sendai-E0301"}]
```

A `why` that ends in `cause unknown` is a successful answer and exits 0. So is a plan: `plan`
changes nothing and succeeds whatever protection it found.

## Handling errors as values

```text
try {
    read file /etc/shadow
} catch err {
    echo "could not read it"
}
```

`catch` binds the error, and a caught error is not printed: what reaches the terminal is what the
`catch` block chose to say. `echo $err` renders it as `io.permission_denied: /etc/shadow:
Permission denied (os error 13)`, and `$err | to json` gives the whole value — `code`, `name`,
`kind`, `message`, `target`, `help`, `retryable`, `metadata`. Reaching into its fields works too,
which is what makes branching on a configuration practical:

```text
local://~ > try { read file /etc/shadow } catch err { echo $err.code }
Ono-Sendai-E0302
local://~ > try { look } catch e { $e.name }     # `spatial.unsupported` if the layer is off
```

## Partial failure is never collapsed

97 successes and 3 failures is 100 rows, not one boolean. On the read side, a value that could
not be produced lands on the error channel *with its identity* while the stream keeps going:

```text
ono: error: Ono-Sendai-E0301 io.not_found /proc/3325274/stat: No such file or directory (os error 2)
  target: process 3325274
  help: the process was listed and then read; it exited in between
```

That is not a failure of the pipeline. That is a process exiting, which processes do.

An error inside a `where` predicate is raised once per value. Since v0.7 the report folds the
ones that say the same thing into one, so a broken predicate on a busy machine gives one error
and a count:

```text
local://~ > get process | where name.nope == 1 | take 1
ono: error: Ono-Sendai-E0201 type.mismatch cannot read field `nope` on a value of type string
  the same error for 293 more values
  target: ono.process/1 {pid: 1, started: 2026-12-05 15:18:54 +01:00}
```

A predicate that could not be *decided* on a value — a field that is `null` there — is a
different thing: that value is excluded, and the shell says how many with one note at the end:

```text
note: 45 values excluded because the condition could not be decided on them (spec §10.5)
```

---

Next: [Recipes](Recipes) or [Troubleshooting](Troubleshooting).
