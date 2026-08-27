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

E0101 is also what you get for a command that exists in the registry and not in this build:

```text
ono: Ono-Sendai-E0101 `ono.file.read` is declared but this build implements nothing for it
  `help` lists what this shell can do; the rest is scheduled, not hidden
```

### Type

| Code | Selector | Meaning |
|---|---|---|
| E0201 | `type.mismatch` | a value was not the type the operation needs |
| E0202 | `type.unknown_field` | the schema has no such field |
| E0203 | `type.invalid_unit` | unknown unit, or two incompatible dimensions compared |

```text
cannot compare bytesize and duration: incompatible units
cannot compare port and int
`get process` produces objects, and the next stage is a program that reads bytes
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
purpose.

### Safety

| Code | Selector | Meaning |
|---|---|---|
| E0701 | `safety.confirmation_required` | this context cannot ask for the confirmation the operation needs |
| E0702 | `safety.policy_denied` | a configured policy forbids it |

```text
local://~ > get process | stop process
ono: Ono-Sendai-E0701 `stop process` would act on 461 objects, which is more than the bulk
  threshold of 10
  nothing was changed. Write `--confirm` to act on all 461, or narrow the selection
```

E0702 is also what a config file gets when it tries to run something.

### Streams

| Code | Selector | Meaning |
|---|---|---|
| E0801 | `stream.unbounded_operation` | a bounded operation met an unbounded stream |
| E0802 | `stream.cancelled` | the stream was cancelled; values already delivered stay valid |
| E0803 | `stream.backpressure_timeout` | a consumer did not accept values in time |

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

### The one exit-code caveat in v0.2.0

A mutation whose `ActionResult` says `failed` still exits **0**:

```text
local://~ > get process 1 | stop process
TARGET                                     OPERATION  STATUS  CHANGED  DURATION
ono.process/1[1, 2026-08-20T14:55:06.25Z]  stop       failed  false       492us
local://~ > echo $status
0
```

The contract says 1, the build says 0. Until that is fixed, check the rows:

```text
get service | where state == "failed" | restart service | where status == failed | count
```

## Handling errors as values

```text
try {
    get file /etc/shadow
} catch err {
    echo "could not read it"
}
```

`catch` binds the error; `$err` renders as `code: message`. Reaching into its fields is
unreliable in v0.2.0. The error is also reported on stderr even when caught.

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
