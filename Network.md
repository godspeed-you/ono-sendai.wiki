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
| `watch interface`, `watch route` | works | rtnetlink subscription, snapshots and changes |
| `trace interface`, `trace route` | works | routes, neighbours, bound sockets; via |
| `enter interface`, `enter socket` | works | object contexts |
| `resolve dns` | works | the system resolver (`--server` is refused) |
| `test port` | works | a TCP probe with timing and error |
| `stop socket`, `set/add/remove interface`, `start/stop interface`, `add/remove/set route` | works | over rtnetlink / sock_diag; need `CAP_NET_ADMIN` |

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

### Ports in predicates

Both spellings work — the port selector and a predicate over the endpoint:

```text
local://~ > get socket 22 | select local.port protocol state
PORT  PROTOCOL  STATE
22    tcp       listen
22    tcp       listen

local://~ > get socket | where local.port == 22 | select local.port protocol state
PORT  PROTOCOL  STATE
22    tcp       listen
22    tcp       listen
```

`port` is a semantic scalar, and it compares against an integer — `where port > 1000` and
`where local.port == 22` are ordinary comparisons, not type errors. A field the endpoint does
not have is still refused before anything is enumerated.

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

A `null` destination is the default route. `get route --table <name>` reads another routing
table (`local`, `main`, …), `--family inet|inet6` restricts the address family, and
`--interface <name>` is what `enter interface` fills in — all three are honoured.

```text
get route | where destination == null | select gateway interface
get route --table local | count
get route --family inet6 | count
get neighbor | where state == "reachable" | select address mac interface
```

## Names and reachability

```text
local://~ > resolve dns localhost
NAME       TYPE  ADDRESS
localhost  A     127.0.0.1

local://~ > resolve dns 127.0.0.1 | select type name address | to json
[{"address":"127.0.0.1","name":"localhost","type":"PTR"}]

local://~ > test port 127.0.0.1 22
HOST       PORT  PROTOCOL  REACHABLE  DURATION  ERROR
127.0.0.1    22  tcp       true          143us  null

local://~ > test port 127.0.0.1 1
HOST       PORT  PROTOCOL  REACHABLE  DURATION  ERROR
127.0.0.1     1  tcp       false          74us  Connection refused (os error ...
```

`resolve dns <name|address> [--type A|AAAA|…]` asks the resolver every program on this machine
uses — `resolv.conf` and NSS — and an address performs a reverse lookup. `--server <ip>` is
declared and refused honestly as `provider.unsupported` (E0402): a DNS client that talks to a
particular nameserver is on the board, not in this build. A name nothing answers to is a
structured error, not an empty list.

`test port <host> <port> [--timeout] [--protocol]` is a TCP connect with timing. A closed port
is `reachable: false` with the error text in the row and exit status **0** — the probe answered;
it is the port that did not.

## Changing the network

```text
local://~ > add route 10.99.0.0/24 --gateway 127.0.0.1 --interface lo | to json
[{"changed":false,"error":{"code":"Ono-Sendai-E0302","help":"NETLINK_ROUTE needs CAP_NET_ADMIN
for this; `explain` reports the privilege a command needs before it runs", …,
"name":"io.permission_denied", …},"operation":"ono.route.add","status":"failed",
"target":"ono.route/1[10.99.0.0/24]"}]
```

`add/remove/set route`, `add/remove/set interface`, `start/stop interface` and `stop socket`
are real requests over rtnetlink and `sock_diag`. Unprivileged, the kernel refuses each with
`EPERM`, which arrives as one `failed` row per target with `io.permission_denied` and exit
status 1 — nothing is changed, and `get route` afterwards proves it. That refusal is what the
acceptance suite proves; the privileged success paths are not exercised there. `set interface`
without a property is refused before anything is resolved (`name what should change: --mtu,
--up`), and `stop socket` is destructive, so in a script it needs `--confirm`:

```text
local://~ > get socket --listening | take 1 | stop socket
ono: Ono-Sendai-E0701 `stop socket` is destructive and was not confirmed
  nothing was changed. Write `stop socket --confirm` to act (spec §17.4)
```

## Watching

```text
watch socket
watch socket --every 1s | to json
watch interface | take 1 | to json
watch route | take 1 | select kind source | to json
```

Events carry `kind`, `at`, the object (`socket`, `interface`, `route`) and the changed fields,
exactly like process events, and every one says how it was obtained. Since v0.4 `watch
interface` and `watch route` say `source: subscription` — they listen on the rtnetlink multicast
groups — while `watch socket` still says `poll`. Neither of the netlink pair takes `--every`;
there is no interval to set when the kernel is doing the telling. See
[Live Watching](Live-Watching).

## Tracing

```text
local://~ > trace socket --port 22
tcp/:22

local://~ > get connection | where state == "established" | take 1 | trace connection
tcp/192.168.0.167:34352
+-- owner -> process/8233 claude
|   +-- parent -> process/8063 bash

local://~ > trace interface lo
lo
+-- route -> route/local
|   +-- via -> lo (already shown)
+-- neighbor -> neighbor/0.0.0.0

local://~ > trace route 127.0.0.0/8
route/local
+-- via -> lo
```

`trace socket` and `trace connection` resolve a socket to its owning process, its service and
its peer; `trace socket --port <n>` is honoured. A socket owned by another user shows the node
and no `owner` edge — `/proc/<pid>/fd` is not yours to read, and the graph records that under
`ono.graph.failures` instead of guessing. `trace interface` draws the routes, neighbours and
bound sockets of an interface; `trace route <destination>` the interface it goes via. The
route selector is a network, so the default route (destination `null`) is reached through the
pipeline: `get route | where destination == null | take 1 | trace route`. One rough edge:
`trace connection --remote <ip>` without a piped connection answers "no connection answers to
``" instead of finding the connections to that peer.

## Standing inside an interface or a socket

```text
local://~ > enter interface lo
local://interface/lo > get route | count
VALUE
4
local://interface/lo > leave
local://~ > enter socket 22
local://socket/0.0.0.0:22 > get socket | select local | to json
[{"local":{"address":"0.0.0.0","host":null,"path":null,"port":22}},{"local":{"address":"::","host":null,"path":null,"port":22}}]
```

`get route` inside an interface frame is `get route --interface lo`. A command the frame cannot
narrow — `get socket` inside `enter interface lo` — is refused rather than widened. See
[Context and Navigation](Context-and-Navigation). `get host` and the host-probing family belong
to [Remote Links](Remote-Links).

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

# is the database reachable from here, and how fast
test port db.internal 5432 --timeout 2s

# what does this name resolve to
resolve dns example.com --type A
```

## The network as a place

`enter network` stands you in the domain, and its exits are counted — including the ones nothing
on this build can answer for, which stay visible rather than disappearing:

```text
local://~ > enter network; look
NETWORK / PC12-Ubuntu   local/network

 exits
   interfaces     13
   addresses      unsupported — no provider answers for addresses
   routes         63
   neighbors      81
   listeners      98
   connections    785
   namespaces     unsupported — no provider answers for namespaces

 landmarks
   0.0.0.0:22     public listener — listening on 0.0.0.0:22
```

`find place --where local.port == 8080` finds a listener without your knowing what serves it,
and `follow` walks from there to the process, the service and the files it holds open. See
[Spatial Navigation](Spatial-Navigation).

---

Next: [Services](Services).
