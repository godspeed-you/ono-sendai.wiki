# Changing Things

A shell sits unusually close to mutations. It is where files get deleted, services restarted,
routes changed and packages installed, and in every other shell the command line is the point of
commitment. v0.6 puts a layer between the two:

```text
INTENT  ->  PLAN  ->  IMPACT  ->  PROTECT  ->  APPLY  ->  VERIFY  ->  (RECOVER)
```

One rule governs it, and it is worth reading twice before the commands:

> **Ono does not invent the future or recoverability.** Where a provider can prove an effect, Ono
> states it. Where it cannot, the answer is *unknown*. Where a recovery point genuinely covers
> something, Ono says what it covers — and, in the same breath, what it does not.

Nothing on this page is required. A shell that never types `plan` behaves exactly as it did
before v0.6, and `remove file x` still removes `x`. This page describes the change layer as of
Ono 0.6.3; the repository's own guide, `docs/guides/change.md`, goes deeper.

| Command | What it does |
|---|---|
| `plan …` | describe a proposed change as an object, and change nothing |
| `get plan`, `inspect plan` | the plans this shell holds; everything one plan knows |
| `impact` | what a plan could touch, directly and indirectly, and where Ono stops knowing |
| `protect` | create a plan's recovery points ahead of the change window |
| `apply` | carry out a sealed plan, protection first |
| `verify` | ask the world whether the plan achieved what it intended |
| `recover` | plan the way back; nothing is restored until that plan is applied |
| `rebase plan`, `resume plan` | resolve a plan again against today's world; continue an interrupted run |
| `get recovery`, `inspect recovery`, `remove recovery` | the recovery points, what each holds, and their cleanup |

## A plan changes nothing

```text
local://~ > plan remove file /home/william/.cache/wiki-work/a1/tree/x
PLAN / 32a6  rev 1  sealed

intent
  remove file /home/william/.cache/wiki-work/a1/tree/x

targets
  /home/william/.cache/wiki-work/a1/tree/x

planned
   1  − remove file /home/william/.cache/wiki-work/a1/tree/x
   2    copy /home/william/.cache/wiki-work/a1/tree/x into the Ono recovery s...

impact
  direct        /home/william/.cache/wiki-work/a1/tree/x
  unknown       ? its `openers`

protection
  PROTECTED ↔  byte-consistent

  by domain
    filesystem-persistent  preserve-exact    PROTECTED      ↔

  not covered
    metadata coverage - Appendix C.7: a restore from this archive does not pu...

not recoverable
  nothing was recorded as irreversible

risk
  UNKNOWN
    unknown-impact - the impact graph ends at 1 boundary/boundaries Ono canno...

reboot
  no

verification
  file /home/william/.cache/wiki-work/a1/tree/x exists == false

approval
  none required

PLAN NOT EXECUTED
```

`PLAN NOT EXECUTED` at the bottom is a statement of fact: creating or reading a plan touches
nothing on the target system. A dry run prints what it would do; a plan is a typed value — an
identity (`32a6`), a revision, frozen targets, an ordered list of actions, impact, a protection
matrix, verification checks and a risk class. It survives the end of the shell, `to json`
serialises it, and the next command can take it from the pipe:

```text
local://~ > plan restart service nginx | apply
local://~ > get service | where state == failed | plan restart service | impact
```

The second form makes **one** plan whose targets are the services that matched *at that moment*.
A service that starts failing after you read the plan does not join it: a plan you read is the
plan you apply. `--one-per-object` makes one plan per input instead.

Several actions in order are a block, and a `verify` line inside it is a check the plan runs
afterwards:

```text
plan {
    copy file new.conf app.conf --overwrite
    verify file app.conf exists
}
```

The block describes actions. It has no loops, no functions and no background jobs, and it will
not grow them; where you want those, you want a program.

### What cannot be planned

Ono cannot reason about what an arbitrary command touches, so it does not pretend to:

```text
local://~ > plan sh -c "rm -rf /nowhere"
ono: Ono-Sendai-E1714 change.opaque_action_forbidden `sh -c rm -rf /nowhere` cannot be planned, because Ono cannot reason about what it touches
  v0.6 §6.2: an arbitrary command has no declared target scope or side effects. §6.3's `opaque action` entry exists where an operator accepts that; it classifies impact and reversibility as unknown and earns no protection from a snapshot taken for something else
local://~ > plan validate config nginx
ono: Ono-Sendai-E1713 change.action_not_plannable `validate config nginx` cannot be planned
  v0.6 §6.1 requires a provider contract that declares target schema, mutation semantics, capabilities, preconditions, effects, execution method, idempotency class, recovery semantics and verification options. §6.1: `validate` resolves to no command contract and to no program on `PATH`, so nothing declares what it would change.
local://~ > plan restart service nonesuch-unit
ono: Ono-Sendai-E1711 change.target_unresolved `nonesuch-unit` does not resolve to an object this plan could freeze
  v0.6 §4.3 freezes identities, not selectors, so a selector matching nothing cannot become a plan. §4.3 freezes the objects that match now, and no service manager on this host serves a unit by that name.
```

An operation becomes plannable when a provider contract declares its targets, effects,
preconditions, idempotency, recovery and verification — forty-six operations in this build.
`plan --opaque` is the escape for an operator who accepts the uncertainty, allowed only where
`change.allow_opaque_actions` is set; such a plan's impact and reversibility are unknown, and it
can never be `PROTECTED`. A plan made while the session stands in the past is refused
(`change.historical_context_read_only`): a change is resolved against the world it would change.

## Protection is a matrix, never a badge

The single most important thing v0.6 does is refuse to answer "is this reversible?" with a
boolean. Protection is computed per **mutation domain** — persistent files, application state,
the process runtime, the network runtime — and composed into one word that can never be set on
its own:

| Word | Means |
|---|---|
| `PROTECTED` | every persistent change the plan requires has a validated way back |
| `PARTIALLY_PROTECTED` | some important effects are covered and others are not |
| `COMPENSATABLE` | no prior state image exists; inverse actions can restore an acceptable semantic state |
| `TRANSACTIONAL` | one provider guarantees atomic commit and rollback for the whole scope |
| `UNPROTECTED` | nothing covers the persistent effects the plan requires |
| `UNKNOWN` | the recovery properties could not be established |

The word is always printed with what it does *not* cover. In the plan above, `PROTECTED` sits
beside "a restore from this archive does not put back" the file's owner and labels. Stopping a
process is another matter:

```text
local://~ > plan stop process 912727
…
protection
  UNPROTECTED !

  by domain
    application-persistent  preserve-exact        UNPROTECTED    !
    process-runtime         restore-semantic      UNPROTECTED    !
    network-runtime         no-recovery-required  UNPROTECTED    !
…
not recoverable
  ! sleep

risk
  HIGH
    irreversibility - 2 effect(s) cannot be undone by any recovery asset: the...
…
approval
  --accept-risk           risk.irreversibility.effect: 2 effect(s) cannot be...
  --accept-irreversible   risk.irreversibility.effect: 2 effect(s) cannot be...
```

**Risk and recoverability are separate axes**, and a plan shows both. A plan can be `PROTECTED`
and still be the most dangerous thing you do that week: restoring a root snapshot is protected,
needs a reboot, and discards everything since.

Three facts a reasonable person might assume otherwise:

- **A snapshot is not a backup.** A ZFS or Btrfs snapshot lives on the storage it protects; if
  the pool is lost, so is the recovery point. The plan says `shares the failure domain of what it
  protects`.
- **A snapshot of a parent does not cover a child.** `/` on one dataset and `/data` on another
  are two recovery boundaries, however the paths nest. `inspect plan <id> --resolution` shows
  which object holds each target. A Btrfs snapshot is not recursive across nested subvolumes,
  and Ono creates one asset per subvolume a plan needs.
- **Runtime and external effects are never covered by storage.** A killed process, a served
  request, a dropped connection stay in `not covered` after any snapshot.

```text
local://~ > inspect plan 217b --resolution
PERSISTENCE RESOLUTION

  /home/william/.cache/wiki-work/a1/tree/app.conf
    mount / (ext4) on /dev/sda2
    filesystem root /, object /dev/sda2 (filesystem)
    recovery boundary unknown
```

On ext4 there is no snapshot provider, so the file provider protects by copying the bytes into
Ono's own store. Three providers make recovery points in this build:

| Provider | Covers | Notes |
|---|---|---|
| ZFS | datasets | a rollback that would destroy newer snapshots, bookmarks or clones is enumerated and gated; selective restore out of `.zfs/snapshot` is preferred |
| Btrfs | subvolumes | no generic in-place rollback; the plan names which of three workflows it would run and whether it needs the filesystem offline or a reboot |
| files | single files and configuration | `byte-consistent`, nothing wider; copies under `~/.local/share/ono/change/recovery/`, unreadable to other users; restore through temp file, fsync and rename |

## Impact

`impact` draws what a plan could touch, and where Ono's knowledge ends:

```text
local://~ > impact 32a6
blast radius
  1 direct target
  1 direct effect
  1 external boundary

direct-target
  /home/william/.cache/wiki-work/a1/tree/x @PC12-Ubuntu

direct-effect
  /home/william/.cache/wiki-work/a1/tree/x

unknown boundary
  /home/william/.cache/wiki-work/a1/tree/x ──▸ its `openers`
                                               ? beyond Ono visibility
                                                 the `openers` exit answered...
```

An unknown boundary raises the risk to `UNKNOWN`; it never lowers anything.

## Applying

```text
local://~ > apply 32a6
note: PREPARE  1/1
note: APPLY    1/1
note: VERIFY   1/1
TARGET                     OPERATION                  STATUS   CHANGED  DURATION
/home/william/.cache/w...  remove file /home/will...  success  true           0s
/home/william/.cache/w...  copy /home/william/.ca...  success  true           0s
```

The progress lines go to standard error and the results to standard output, so
`apply 32a6 | to json` is one result per action and nothing else. Four things happen in a fixed
order:

- **Preparation runs immediately before the first mutation**, so the recovery point holds the
  state about to change. If a required protection fails, nothing is mutated: the plan is
  `PREPARE_FAILED`, a different fact from `APPLY_FAILED`, which means what ran, ran. `protect`
  creates the recovery points ahead of time instead (it needs `--confirm` outside a terminal); a
  point older than the current state is named stale, and `--accept-stale-protection` uses it
  knowingly.
- **Drift stops the apply.** The preconditions the plan froze are checked again first — a file
  whose hash moved, a service replaced, a package at another version — and the refusal
  (`change.plan_drift_detected`) names what changed and mutates nothing. `rebase plan <id>`
  resolves the plan again as a new revision; `get plan <id> --revision 1` still reads the old one.
- **A sealed plan applies once.** The state each step reaches is written as it is reached:

  ```text
  local://~ > apply 9886
  ono: Ono-Sendai-E1701 change.plan_not_sealed plan 9886 is verified, and only a sealed plan can be applied
    v0.6 §2.7: a sealed plan applies once, and this one already did. `inspect plan` shows what it did and `recover` plans the way back. Nothing was changed.
  ```

- **Verification is a separate question from success.** A command that exited zero has proved
  that it exited zero. Whether the state you asked for exists is asked of the world afterwards —
  a copy is checked by its bytes. A plan whose actions succeeded and whose required check failed
  is `FAILED`, and keeps its recovery points. `verify <id>` asks again later:

  ```text
  local://~ > verify 32a6
  CLASS     SUBJECT                                        STATUS  OBSERVED
  required  file /home/william/.cache/wiki-work/a1/tree/x  passed  false
  ```

A run cut off in the middle is found in the state it stopped in. `resume plan <id> --confirm`
re-checks the world, re-establishes the protection, and continues from the first action that did
not settle; an action whose outcome is unknown is rerun only where its idempotency class allows.

### Gates

For an ordinary plan, `apply` is the commitment and there is no prompt. A gate adds one, and
says what is actually risky: `--accept-irreversible` for an irreversible action,
`--accept-risk` for a HIGH or CRITICAL plan (unless `change.high_risk_requires_ack` /
`change.critical_risk_requires_ack` is `false`), `--accept-service-outage` when no healthy member
of a group would remain. A script supplies the acknowledgements as flags plus `--confirm`, and
never waits for a prompt; a gate it cannot satisfy is a structured error.

## Plans and recovery points, listed

```text
local://~ > get plan
ID             REVISION  STATE          PROTECTION_...  RISK      INTENT
af66a580ef...         1  recovery-v...  unprotected     moderate  restore /ho...
98860169ef...         1  verified       protected       unknown   copy file n...
45e5b04019...         1  sealed         unprotected     moderate  restore /ho...
32a689d42b...         1  verified       protected       unknown   remove file...
local://~ > get recovery
ID             TYPE          PLAN  AGE  COST  EXPIRES  STATUS
recovery/c0e0  file-archive  af66  0s   12 B  24h      ready
recovery/8776  file-archive  9886  3s   12 B  23h59m   ready
recovery/454e  file-archive  32a6  19s  4 B   23h59m   ready
```

Plans live in `~/.local/share/ono/change/plans.sqlite3`. A recovery point is kept for
`recovery.retention` (24 hours) after its plan verified; the points of a `FAILED`, `DEGRADED` or
`RECOVERY_FAILED` plan are kept until you decide otherwise. A snapshot's cost is printed with `~`
where copy-on-write accounting makes it an estimate. `inspect recovery <id>` says what one holds,
what it excludes and what restoring from it would need:

```text
local://~ > inspect recovery recovery/8776
RECOVERY ASSET
  type          file-archive
  scope         /home/william/.cache/wiki-work/a1/tree/app.conf
  reference     /home/william/.cache/wiki-work/a1/data/ono/change/recovery/1f...
  consistency   byte-consistent
  state         ready
  restore       selective-file-restore
  retained      24h after verification
  covers        /home/william/.cache/wiki-work/a1/tree/app.conf
                ! shares the failure domain of what it protects

excluded
  metadata coverage Appendix C.7: a restore from this archive does not put ba...
```

Cleanup never outruns recovery. Removing a point a retained plan still depends on is refused by
name (`recovery.cleanup_blocked`); `--dry-run` shows the same answer and removes nothing:

```text
local://~ > remove recovery recovery/454e --dry-run
CLEANUP PREVIEW / recovery/454e
  /home/william/.cache/wiki-work/a1/data/ono/change/recovery/a03b0434e190a8b3

recovery capability
  removing recovery/454e would make 1 plan unrecoverable
  ! plan/32a6

NOTHING REMOVED
TARGET                     OPERATION            STATUS   CHANGED  DURATION
{asset: 454e83614c2e302c}  ono.recovery.remove  skipped  false          0s
```

`--confirm --force` removes it anyway, as an explicit act.

## Recovering

`recover` **plans** recovery. It restores nothing:

```text
local://~ > recover 9886
RECOVERY PLAN / af66

NEWER STATE AT RISK
  0 objects changed after the recovery point
  0 of them would be left alone by this method

RESTORE TARGET
  /home/william/.cache/wiki-work/a1/tree/app.conf

source
  plan 9886
  recovery asset recovery/8776
  state /home/william/.cache/wiki-work/a1/data/ono/change/recovery/1ff36f9159...

method
  selective-file-restore
  restore-changed-objects
  keep-extra-files

methods not chosen
  no other method was offered
…
metadata not restored
  ? owner/group
  ? file capabilities
  ? SELinux labels
  ? hard-link relationships

risk
  MODERATE

RECOVERY NOT EXECUTED
```

The extra step exists because recovery can destroy things. Between your change and now, other
things happened; a rollback that ignores them is a data-loss event with a friendly name. So the
newer state comes **first**, above the restore detail, and the method chosen is the one that loses
the least — a provider's own restore, then selective restore out of the recovery point, then a
clone, compensation, subvolume replacement, a full rollback, and last an offline or next-boot
recovery. Then you apply the recovery plan like any other:

```text
local://~ > apply af66
note: PREPARE  none
note: APPLY    1/1
note: VERIFY   1/1
note: RECOVERY VERIFICATION / af66
note:
note: persistent state
note:   file /home/william/.cache/wiki-work/a1/tree/app.conf sha256 == 37107a4e5ea8...
note:
note: runtime
note:   nothing was observed in this domain
note:
note: external side effects
note:   nothing was observed in this domain
note:
note: result
note:   PERSISTENT STATE VERIFIED
note:   FULL WORLD EQUIVALENCE NOT CLAIMED
TARGET                     OPERATION                  STATUS   CHANGED  DURATION
/home/william/.cache/w...  restore /home/william/...  success  true           0s
```

Ono will not tell you a rollback "succeeded", because that is not a thing that can be true of a
whole machine. It tells you which domains came back.

A restore that would discard something written after the recovery point refuses until you accept
that loss, and `apply` checks again, because hours may have passed since `recover`:

```text
local://~ > apply 45e5
ono: Ono-Sendai-E1809 recovery.newer_state_conflict recovery would discard changes made to 1 object(s) after the recovery point
  v0.6 Appendix C.4: the object the recovery would restore has changed again since. `inspect recovery` shows what each available method would preserve
local://~ > apply 45e5 --accept-newer-state-loss --confirm
```

An acceptance covers the losses you were shown and no others. A rollback that would destroy
newer snapshots, bookmarks or clones names every one of them (`recovery.destructive_history_not_accepted`),
and Ono never adds a destructive flag on your behalf. (In 0.6.2 and 0.6.3 the recovery of a plan that
*removed* a file, as `45e5` above recovers `32a6`, also asks for `--accept-newer-state-loss` and
names the file it restores as the object it would discard — see
[What Is Not Built Yet](What-Is-Not-Built-Yet).)

## Changes over a remote link

Inside `enter link`, `plan` freezes its targets through the link's providers. Such a plan
applies only inside that link — anywhere else it is refused with `change.precondition_failed`,
naming the host — and its protection says that no recovery provider of this build runs on the far
side. Details and a real refusal are on [Remote Links](Remote-Links).

## Policy

Settings are ordinary configuration lines, listed with their defaults on
[Configuration](Configuration). The ones that matter first:

```text
set config change.default_protection = prefer      # off | prefer | require | maximize
set config recovery.retention = 72h
set config recovery.min_filesystem_free = 10%
set config change.profile = cautious               # interactive | cautious | fleet | scripted
```

`prefer` is the default: discover cheap protection, include it, create it during preparation,
and stop before mutating if it fails. `require` refuses to apply when a required domain cannot
reach protection. `off` creates nothing and still tells you what was available. `maximize` adds
every non-conflicting mechanism inside the configured cost limits. A profile only tightens, and
`get config --profile` shows what it changes. **The strictest requirement in force applies**,
whichever of configuration, profile or plan states it: `plan … --protection require` under an
`off` default is kept as `require`, and never the other way round.

Automatic recovery after a failed verification is off: `plan --auto-recover` is accepted as a
declaration and rejected at seal, naming the conditions this build cannot meet.

## What this is not

A safe, prospective interface for changes made through Ono and its providers. It is not a
configuration-management system, a deployment language, a workflow engine, a distributed
transaction manager, a backup product, or an undo button for the world. Where an effect cannot be
undone, Ono says so; where a change spans several providers, it is a change set and is not called
a transaction; and where Ono does not know, it says that too.

## Errors

The families are E1701–E1729 (change), E1801–E1820 (recovery) and E1901–E1902 (transaction);
[Errors and Exit Codes](Errors-and-Exit-Codes) has the overview. The ones you meet:

| Code | Name | Means | Next |
|---|---|---|---|
| E1701 | `change.plan_not_sealed` | the plan already ran, or is not ready | `inspect plan`; `recover` |
| E1703 | `change.plan_expired` | the plan's `--expires` window closed | `rebase plan` |
| E1704 | `change.plan_already_applying` | another session holds the apply claim, named in the refusal | wait; a claim whose process exited is taken over |
| E1705 | `change.plan_drift_detected` | the world moved after the seal; nothing changed | `rebase plan <id>` |
| E1711 | `change.target_unresolved` | the selector matched nothing to freeze | check the name |
| E1713 | `change.action_not_plannable` | no provider contract declares the operation | run it unplanned, or not at all |
| E1714 | `change.opaque_action_forbidden` | an arbitrary command | `--opaque` where policy allows |
| E1715 | `change.historical_context_read_only` | planning in the past | `now` |
| E1716 | `change.precondition_failed` | a precondition did not hold — e.g. a link plan outside its link | `enter link <host>` |
| E1717 | `change.prepare_failed` | protection could not be made; **nothing was mutated** | the help names a usable older point and `--accept-stale-protection` |
| E1718 | `change.apply_failed` | an action failed; some of it ran | `inspect plan <id>`; `recover <id>` |
| E1719 | `change.verification_failed` | the actions succeeded and the state you asked for does not exist | `recover <id>` |
| E1722 | `change.irreversible_not_accepted` | an irreversible action, unacknowledged | `--accept-irreversible` |
| E1723 | `change.risk_not_accepted` | HIGH or CRITICAL risk, unacknowledged | `--accept-risk` |
| E1724 | `change.bulk_guard_failed` | no healthy member of a group would remain | `--accept-service-outage` |
| E1726 | `change.auto_recovery_rejected` | `--auto-recover` was declared | drop it |
| E1729 | `change.resume_refused` | an action's outcome is unknown and may not be rerun blind | `recover` or `rebase` |
| E1807 | `recovery.coverage_insufficient` | `require` policy, and a domain has no validated way back | the matrix says which |
| E1809 | `recovery.newer_state_conflict` | the restore would discard a later edit | `--accept-newer-state-loss`, or `recover` again |
| E1810 | `recovery.destructive_history_not_accepted` | a rollback would destroy newer snapshots, each named | `--accept-newer-state-loss` |
| E1811 / E1812 | `recovery.requires_offline` / `requires_reboot` | the method needs downtime | plan the window |
| E1815 | `recovery.cleanup_blocked` | a retained plan still depends on the point | `--confirm --force`, deliberately |
| E1816 | `recovery.storage_pressure` | a snapshot would push free space under the floor | `recovery.min_filesystem_free` |
| E1820 | `recovery.plan_incomplete` | a fact the recovery needed could not be established | the recovery is blocked until the fact is known |

---

Back to [Home](Home), or on to [Errors and Exit Codes](Errors-and-Exit-Codes).
