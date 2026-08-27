# Context and Navigation

The prompt is a location URI, and it is not decoration. `local://~ >` says *where commands run*
and *where you are standing*, and every frame that changes either of those shows up there.

```text
local://~ >                        home, local machine
local:///etc >                     inside /etc
local://service/nginx >            inside a service
prod-db://~ >                      on another host
```

## The context stack

`enter` pushes a frame. `leave` pops one.

```text
local://~ > enter dir /etc
local:///etc > get dir | count
local:///etc > leave
local://~ >
```

```text
local://~ > get context
DEPTH  KIND    TARGET   IDENTITY     SELECTOR
0      local   null     null         null
1      object  service  ssh.service  --service ssh.service
```

A frame may contribute exactly three things:

1. **an implicit selector**, which narrows a query;
2. **an execution location**, which decides where a provider call or an external process runs;
3. **an environment overlay**, visible in `$env` and inherited by child processes.

And that is the whole list. A frame may **not** change which command a name resolves to, alter
a command's semantics, or swap one provider for another. `get process` means the same thing in
every context, which is why you never have to check where you are standing to know what a
command does.

## Object contexts

```text
local://~ > enter service ssh.service
local://service/ssh.service > get process | select pid name
PID    NAME
18118  sshd
```

Inside the frame, `get process` asks for that service's processes. It is *exactly*
`get process --service ssh.service` — `explain` prints the explicit form when you ask about the
narrowed one, and `get context` shows the selector in its own column. Nothing a context does
could fail to be written out longhand, which is the mechanical definition of "not magic".

### An unsupported command is an error, never a widening

If a command has no meaning inside the frame you are in, it fails and names the frame. It does
**not** quietly run against the whole machine. That single rule is the entire safety argument
for object contexts: a command that sometimes acts on one service and sometimes on everything,
depending on state you cannot see, is the failure mode `sudo` taught everyone to fear.

### What works in v0.2.0

`enter dir`, `enter service` and `enter link` work. Every other `enter` target — process, file,
user, group, mount, socket, interface — is declared and refuses honestly:

```text
local://~ > enter process 1
ono: Ono-Sendai-E0102 `enter process` is declared but not delivered (planned)
```

`leave` at the bottom of the stack is a no-op with a note, not an error:

```text
local://~ > leave
ono: nothing to leave: the session stands on its ground context
```

A stack you can pop past its base is a stack somebody will pop past its base.

## Frames are session state

The stack lives in the session and is not inherited by children. An external command gets the
environment overlay — that is what an overlay is for — and knows nothing about the object
context, because a process has no way to honour one.

## Pointing at what is on screen

Every row of the last shown result is numbered by its position:

```text
local://~ > get process | sort memory desc | take 5
local://~ > @1 | inspect
local://~ > @3 | stop process
local://~ > @-1 | where memory > 1GiB
```

| Token | Means |
|---|---|
| `@N` | row N of the last shown result |
| `@-1` | the previous result as a whole |
| `@` | the row picked in a `view`, or the item bound by an enclosing block |

The catch is in the words *last shown*: each command replaces it. After
`@-1 | count`, the last result is the count — one row — so `@2` now reports "no item 2 in the
current result". Refer to what you can actually see.

```text
local://~ > @9
ono: Ono-Sendai-E0102 no item 9 in the current result at 0..2
  `@N` names row N of the last shown result (spec §6.4)
```

## The cursor

```text
local://~ > get process | sort memory desc | view table
```

Arrows move, Enter toggles a pane with the selected object's fields, and leaving the view keeps
the picked row as bare `@`:

```text
local://~ > @ | inspect
local://~ > @ | stop process
```

Selection never changes pipeline data — the view consumes a stream that has already been
produced, and acting on a selection is always a command you typed. `view tree` does the same
for graph values from `trace`.

## Remote frames

```text
local://~ > link host prod-db
linked prod-db (ssh): process file dir user group env mount filesystem …
local://~ > enter link prod-db
prod-db://~ > get process | take 2
prod-db://~ > leave
local://~ >
```

The link frame decides where provider calls happen. Same command, same schema, different
machine — and the prompt says so the whole time. See [Remote Links](Remote-Links).

## History

Every command you run is recorded with its context, not just its text:

```text
~/.local/state/ono/history.jsonl
{"id":"01a042c2-…","at":"2026-08-27T10:27:04Z","command":"get process | take 2",
 "cwd":"/tmp/onosbx","status":0,"duration_ms":14,"session":"01a042c2-…"}
```

JSON Lines, appended, with the working directory, exit status, duration and session id. It is
not read at startup — only when you reach for it — which is part of how the shell reaches a
prompt in under 100 ms.

---

Next: [Live Watching](Live-Watching).
