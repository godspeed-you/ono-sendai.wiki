# Network

Sockets, interfaces, routes and neighbours, straight from netlink and `sock_diag`. No `ss`
output was parsed in the making of this page.

| Command | Status | Notes |
|---|---|---|
| `get socket` | works | with endpoints and owning process |
| `get connection` | works | the connection-oriented view |
| `get interface` | works | addresses, state, counters |
| `get route` | works | routing table entries |
| `get neighbor` | works | ARP / NDP |
| `watch socket` | works | live socket lifecycle |
| `trace socket` | works | socket → process → service |
| `trace connection` | works | |
| `watch interface`, `watch route` | declared | |
| `trace interface`, `trace route` | declared | |
| `enter interface`, `enter socket` | declared | |
| `resolve dns` | declared | use `dig` / `getent hosts` |
| `test port` | declared | use `nc -z` |
| `stop socket`, `set/add/remove interface`, `add/remove/set route` | declared | use `ip` |

## Sockets

```text
local://~ > get socket --listening | select local.port protocol state | take 5
PORT  PROTOCOL  STATE
631   tcp       listen
22    tcp       listen
8080  tcp       listen
8082  tcp       listen
6557  tcp       listen
```

Options: `--listening`, `--protocol <string>`, `--resolve` (reverse-resolve peer names — off by
default, because the result is derived data and resolution can block). The selector is a port.

An important rendering note: `local` and `remote` are `ref<ono.endpoint/1>` values, and a table
shows a ref as `ono.endpoint/1 {}` rather than as `:5432`. Reach through it in `select`:

```text
get socket --listening | select local.port protocol state
get socket --listening | select local.port protocol | sort port
```

### Two sharp edges around ports

**Filter with the selector, not with `where`.** Endpoint refs do not resolve reliably inside a
predicate — `get socket | where local.port == 22` answers 0 even when port 22 is listening. The
port selector does work:

```text
local://~ > get socket 22 | select local.port protocol state
PORT  PROTOCOL  STATE
22    tcp       listen
22    tcp       established
```

**A port is not an integer.** `port` is a semantic scalar, so comparing it to a number is a type
error rather than a silent coercion:

```text
local://~ > get socket --listening | select local.port | where port > 1000
ono: Ono-Sendai-E0201 cannot compare port and int
```

That is the type system being right and inconvenient at the same time. Use the selector, or
filter on something else — `protocol`, `state`, the owning process.

## Connections

```text
local://~ > get connection | where state == "established" | select {lport: local.port} {raddr: remote.address} {rport: remote.port} | take 4
LPORT  RADDR          RPORT
22     192.168.0.186  46692
59944  34.107.243.93  443
59958  34.107.243.93  443
38658  160.79.104.10  443
```

Two `.port` paths in one `select` collide on the field name `port`, which is why the record
literals are doing the renaming. See [Values and Types](Values-and-Types).

## Interfaces

```text
local://~ > get interface
NAME             STATE    ADDRESSES                     MTU  MAC
lo               unknown  [127.0.0.1/8, ::1/128]      65536  null
eth0             up       [192.168.0.167/24, fd3f:…]   1500  00:15:5d:00:2a:00
docker0          down     [172.17.0.1/16, fe80::24c…]  1500  26:c8:33:05:da:b9
```

Addresses are a list of `ipnetwork` values, not a string you have to split.

```text
get interface | where state == "up" | select name addresses
get interface | where name ~= /^veth/ | count
get interface | inspect            # counters, flags, everything netlink offered
```

## Routes and neighbours

```text
local://~ > get route | take 4
DESTINATION     GATEWAY      INTERFACE        METRIC  PROTOCOL
null            192.168.0.1  eth0                100  dhcp
172.17.0.0/16   null         docker0            null  kernel
192.168.0.0/24  null         eth0                100  kernel

local://~ > get neighbor | take 3
ADDRESS       MAC                INTERFACE  STATE
192.168.0.63  0e:37:0a:5a:f5:03  eth0       stale
192.168.0.1   1c:ed:6f:3f:75:12  eth0       reachable
```

A `null` destination is the default route. `get route` declares `--table` and `--family`;
like most provider options in v0.2.0 they are accepted and ignored, so filter with `where`.

```text
get route | where destination == null | select gateway interface
get neighbor | where state == "reachable" | select address mac interface
```

## Watching sockets

```text
watch socket
watch socket --every 1s | to json
```

Events carry `kind`, `at`, the socket and the changed fields, exactly like process events. See
[Live Watching](Live-Watching).

## Tracing

```text
local://~ > trace socket
tcp/127.0.0.1:631

local://~ > get socket | where local.port == 5432 | trace socket
```

`trace socket` and `trace connection` resolve a socket to its owning process, its service and
its peer. Both declare option filters — `--port` and `--remote` — and both **ignore them in
v0.2.0**, so feed the socket in through the pipeline instead of naming it in an option.

## What is missing, and what to use instead

```text
resolve dns example.com      →  dig +short example.com   /   getent hosts example.com
test port db.internal 5432   →  nc -z db.internal 5432
ip addr add …                →  ip addr add …            (Ono has no mutating network verbs)
```

`get host` and the whole host-probing family belong to [Remote Links](Remote-Links) and are
also declared-only in this build.

## Recipes

```text
# what is listening, and on what
get socket --listening | select local.port protocol state | sort port

# is anything on the port I want
get socket 8080 | count

# who am I talking to right now
get connection | where state == "established" | select {peer: remote.address} | group peer

# interfaces that are up and have a v4 address
get interface | where state == "up" | select name addresses

# the default gateway
get route | where destination == null | select gateway interface
```

---

Next: [Services](Services).
