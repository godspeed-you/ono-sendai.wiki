# Errors and Exit Codes

Errors in Ono are values with stable codes. The code never changes meaning, so a script may
match on it, and the human message may improve without breaking anything.

## Reading an error

```text
ono: Ono-Sendai-E0202 unknown field `cpy` on Process
  perhaps: cpu
```

`Ono-Sendai-E0202` is the code. `type.unknown_field` is the machine-readable selector — the name
`try`/`catch` and predicates over error values use. The indented line is help, and it is usually
the actual answer.

## The taxonomy

The set is closed and additive: codes are never renumbered, removed, or re-pointed at a
different meaning.

### Parse

| Code | Selector | Meaning |
|---|---|---|
| E0001 | `parse.syntax` | not valid Ono syntax; more typing will not fix it |
| E0002 | `parse.incomplete` | the input ended mid-construct — an open string, bracket or block |

The distinction exists so the line editor can tell "still typing" from "wrong".

### Resolution

| Code | Selector | Meaning |
|---|---|---|
| E0101 | `resolve.command_not_found` | nothing answers to this name |
| E0102 | `resolve.target_not_found` | the verb is known, the target is not |
| E0103 | `resolve.ambiguous` | two contributed commands claim one name; qualify it |

E0101 also names a namespace nothing answers to (`echo:emit` before `load plugin`), and E0102
is the answer of a family whose target is known but whose object is not — `remove container
nonesuch` says `no container answers to `name nonesuch``. Since v0.4 `enter` is the exception:
every `enter` is a navigation, so a failed one answers `spatial.not_found` instead (E1001,
below). Nothing in the registry answers "declared but not implemented"; every command runs, and
the codes here are what it runs into.

### Type

| Code | Selector | Meaning |
|---|---|---|
| E0201 | `type.mismatch` | a value was not the type the operation needs |
| E0202 | `type.unknown_field` | the schema has no such field |
| E0203 | `type.invalid_unit` | unknown unit, or two incompatible dimensions compared |

```text
cannot compare bytesize and duration: incompatible units
`get process` produces objects, and the next stage is a program that reads bytes
`set service` needs a property to set, and none was given
```

E0202 also answers a setting that does not exist, and E0201 a setting given the wrong type:

```text
local://~ > set config no.such.key = 1
ono: Ono-Sendai-E0202 there is no setting `no.such.key`
  `get config` lists every setting
local://~ > set config render.table.max_rows = "many"
ono: Ono-Sendai-E0201 `render.table.max_rows` is an int, and a string is not one
```

### I/O and permission

| Code | Selector | Meaning |
|---|---|---|
| E0301 | `io.not_found` | the path or resource does not exist |
| E0302 | `io.permission_denied` | the operating system refused |
| E0303 | `io.already_exists` | it exists and would have been overwritten |
| E0304 | `io.not_directory` | a path component is not a directory |

E0302 doubles as the fallback for an I/O failure with no more precise code, so the *kind* is
always "the system would not do this for me" — but the message carries the truth. `EMFILE`
reads as "too many open files", not as "permission denied".

### Provider

| Code | Selector | Meaning |
|---|---|---|
| E0401 | `provider.unavailable` | the backing system is absent or not running here |
| E0402 | `provider.unsupported` | this provider does not implement that capability |
| E0403 | `provider.schema_violation` | a provider emitted a value outside its own schema — a defect, report it |

### External

| Code | Selector | Meaning |
|---|---|---|
| E0501 | `external.exit_nonzero` | an external process exited non-zero |
| E0502 | `external.signal` | an external process was killed by a signal |

A signalled process did not choose its status, so treat it differently from a non-zero exit.

### Remote

| Code | Selector | Meaning |
|---|---|---|
| E0601 | `remote.unreachable` | the link could not be established, or was lost |
| E0602 | `remote.protocol_mismatch` | the peer speaks an incompatible protocol version |
| E0603 | `remote.host_key_changed` | the host presented a different key |

E0603 is a refusal, not a warning. Do not override it because it is inconvenient: a changed key
is indistinguishable from an interception. Verify out of band, then record the new one on
purpose — `set host-key <host> --fingerprint sha256:…`, which is a deliberate command precisely
so that re-trusting is an act rather than a keystroke.

Since v0.4 an **unpinned** host is refused too, before any of this: `Ono-Sendai-E0702
safety.policy_denied`, because trusting a machine you have never seen is a policy decision, not
a transport failure. `add host-key` is how you make it. See [Remote Links](Remote-Links).

### Spatial *(new in v0.4)*

Navigation has its own family, because "it is gone" and "there is no such thing" are different
answers and a shell that gave you one for both would be lying about one of them.

| Code | Selector | Meaning |
|---|---|---|
| E1001 | `spatial.not_found` | no place, object or alias answers to this selector |
| E1002 | `spatial.ambiguous_selector` | more than one does, and none of them is the obvious one |
| E1003 | `spatial.not_enterable` | the object exists, but it is not a place you can stand in |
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

The three you will actually meet:

```text
local://~ > follow compute
ono: Ono-Sendai-E1004 spatial.no_relation `compute` is a canonical child, not a relationship edge
  `enter COMPUTE` moves into it; `follow` traverses relationships only (spec v0.4 §6.4, §11.1)

local://~ > enter process/4000000
ono: Ono-Sendai-E1001 spatial.not_found no place is called `process/4000000`
  `find place <text>` searches the spatial index (spec v0.4 §6.8)

local/process/sleep://~ > follow children
ono: Ono-Sendai-E1007 spatial.destination_gone destination no longer exists: `sleep` ended 0s ago
  a tombstone keeps the place and its trail record; it does not accept actions that need the
  object to be there (spec v0.4 §10.3, §40)
```

**E1002 never opens a picker in a script.** Ambiguity is deterministic and fails, with the
candidates listed in the error's metadata. That is what makes a spatial pipeline in a cron job
behave the way it did at your terminal.

**One change from v0.3:** a failed `enter` is `spatial.not_found` whichever grammar you used,
including `enter user nobody` (ADR-0191). `resolve.target_not_found` keeps every other job it
had. If you have a script catching E0102 around an `enter`, catch E1001 instead.

### Safety

| Code | Selector | Meaning |
|---|---|---|
| E0701 | `safety.confirmation_required` | this context cannot ask for the confirmation the operation needs |
| E0702 | `safety.policy_denied` | a configured policy forbids it |

```text
local://~ > get process | stop process
ono: Ono-Sendai-E0701 `stop process` would act on 387 objects, which is more than the bulk threshold of 100
  nothing was changed. Write `--confirm` to act on all 387 (spec §17.4), or narrow the selection
```

The threshold is the setting `safety.confirm.bulk_threshold` (default 100). E0701 is also the
answer of a destructive command in a script (`stop socket` without `--confirm`) and of
`install plugin` without `--confirm`. E0702 is what a config file gets when it tries to run
something, and what `load plugin` gets for a package that `set plugin --enabled false` has
disabled.

### Streams

| Code | Selector | Meaning |
|---|---|---|
| E0801 | `stream.unbounded_operation` | a bounded operation met an unbounded stream |
| E0802 | `stream.cancelled` | the stream was cancelled; values already delivered stay valid |
| E0803 | `stream.backpressure_timeout` | a consumer did not accept values in time |

### KUANG/11

The extension runtime has its own family, `Ono-Sendai-K11NNN`, grouped by hundreds:

| Range | Selectors | What they cover |
|---|---|---|
| K11001–K11005 | `package.invalid`, `package.incompatible`, `package.integrity_failed`, `package.signature_invalid`, `publisher.untrusted` | the package itself |
| K11101–K11104 | `load.capability_denied`, `load.dependency_missing`, `load.dependency_cycle`, `load.runtime_unavailable` | loading |
| K11201–K11206 | `runtime.trap`, `runtime.timeout`, `runtime.memory_limit`, `runtime.protocol_violation`, `runtime.schema_violation`, `runtime.backpressure_failure` | a running instance |
| K11301–K11303 | `capability.denied`, `capability.scope_violation`, `capability.lease_expired` | the broker |
| K11401–K11402 | `state.quota_exceeded`, `state.migration_failed` | plugin state |
| K11501 | `view.protocol_error` | views |
| K11601–K11604 | `model.provider_unavailable`, `model.policy_denied`, `assistant.tool_invalid`, `assistant.context_denied` | models and assistants |
| K11701–K11702 | `remote.extension_unavailable`, `remote.policy_denied` | extensions across a link |

Two you will actually meet:

```text
local://~ > load plugin dev.example.old
ono: Ono-Sendai-K11002 the package requires kuang-host `>=99`, this host is `11.1`
local://~ > echo:clock
ono: Ono-Sendai-K11301 `clock.read` is not granted: no grant covers it; deny by default (spec §31.19)
  `get capability --plugin <id>` shows what the package holds
```

## Exit codes

| Status | Meaning |
|---|---|
| 0 | success |
| 1 | the command ran and failed |
| 2 | the command line could not be understood — usage or parse error |
| 126 | found but not executable |
| 127 | could not be resolved at all |
| 128+N | terminated by signal N |
| 130 | interrupted by Ctrl-C |

```text
local://~ > false ; echo $status
1
local://~ > /etc/hostname ; echo $status
126
local://~ > nonesuch ; echo $status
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

A mutation whose `ActionResult` has any `failed` row exits **1**, as the contract says:

```text
local://~ > get process 1 | stop process
TARGET                               OPERATION         STATUS  CHANGED  DURATION
ono.process/1[1, 2026-08-27T13:3...  ono.process.stop  failed  false       979us
local://~ > echo $status
1
```

The rows are still there for a script that wants the detail — `where status == failed` works,
and dotted paths now reach *into* the error, which they did not in v0.3:

```text
local://~ > stop process 4000000 | select error.code | to json
[{"code":"Ono-Sendai-E0301"}]
```

## Handling errors as values

```text
try {
    read file /etc/shadow
} catch err {
    echo "could not read it"
}
```

`catch` binds the error; `echo $err` renders it as `io.permission_denied: /etc/shadow:
Permission denied (os error 13)`, and `$err | to json` gives the whole value — `code`, `name`,
`kind`, `message`, `help`, `target`. Reaching into its fields works too, which is what makes
branching on a configuration practical:

```text
local://~ > try { read file /etc/shadow } catch err { echo $err.code }
Ono-Sendai-E0302
local://~ > try { look } catch e { $e.name }     # `spatial.unsupported` if the layer is off
```

The error is also reported on stderr even when caught.

## Partial failure is never collapsed

97 successes and 3 failures is 100 rows, not one boolean. On the read side, a value that could
not be produced lands on the error channel *with its identity* while the stream keeps going:

```text
ono: Ono-Sendai-E0301 /proc/3325274/stat: No such file or directory
  the process was listed and then read; it exited in between
```

That is not a failure of the pipeline. That is a process exiting, which processes do.

One consequence to expect: an error inside a `where` predicate is reported **once per value**,
so a broken predicate on a busy machine produces a wall of identical lines. Read the first one.

---

Next: [Recipes](Recipes) or [Troubleshooting](Troubleshooting).
