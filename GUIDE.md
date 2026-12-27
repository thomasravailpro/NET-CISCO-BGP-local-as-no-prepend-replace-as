# Guide: moving a router to a new AS without touching the customer

- [Context](#context)
- [local-as](#1-local-as-keep-the-old-as-for-one-neighbor)
- [no-prepend](#2-no-prepend-add-nothing-to-received-routes)
- [replace-as](#3-replace-as-hide-the-real-as-in-sent-routes)
- [Other commands](#other-commands)
- [Summary](#summary)
- [Load and verify](#load-and-verify)

## Context

NOVA (AS 65100) has acquired ALPES (AS 65200). R2, an ALPES router, moves to NOVA's AS. R3 stays in AS 65200 for now.

The customer (AS 65300) connects to R2 over its primary link, and to an ISP (AS 65400) over a backup link billed by volume. Neither the customer nor the ISP changes its configuration: for R5, neighbor 10.0.25.1 is still in AS 65200.

![Topology](images/topology.svg)

| Router | AS | Router ID | Advertised network |
| --- | --- | --- | --- |
| R1-NOVA | 65100 | 11.11.11.11 | 10.1.0.0/24 |
| R2-ALPES | 65100 (previously 65200) | 22.22.22.22 | 10.2.0.0/24 |
| R3-ALPES | 65200 | 33.33.33.33 | 10.3.0.0/24 |
| R4-ISP | 65400 | 4.4.4.4 | none, transit only |
| R5-CUSTOMER | 65300 | 55.55.55.55 | 10.5.0.0/24 |

The three commands below are applied on R2, to its session with R5. The tables are simplified extracts of `show ip bgp`.

## 1. local-as: keep the old AS for one neighbor

```
router bgp 65100
 neighbor 10.0.25.2 local-as 65200
```

**Problem.** R5 expects AS 65200, but R2 now identifies itself as 65100. R5 refuses the session: `2/2 (peer in wrong AS)`.

**Effect.** R2 identifies itself as 65200 to R5 only. R1 and R3 see it in AS 65100.

| On R5 | Session to R2 | Paths to 10.2.0.0/24 (AS path) | Installed route |
| --- | --- | --- | --- |
| Before | Idle | ISP: `65400 65100` | via 10.0.45.1 (ISP) |
| After | Established | R2: `65200 65100`<br>ISP: `65400 65100` | via 10.0.45.1 (ISP) |

**Side effect.** R2 also adds 65200 to the AS paths of this session, both when receiving and when sending. Each of the next two options fixes one direction.

## 2. no-prepend: add nothing to received routes

```
router bgp 65100
 neighbor 10.0.25.2 local-as 65200 no-prepend
```

**Problem.** R2 adds 65200 to the routes it receives from R5. R3, which is in AS 65200, finds its own AS in the path, treats it as a loop and rejects the route. It can no longer reach the customer.

**Effect.** R2 keeps the AS path exactly as R5 sent it.

| 10.5.0.0/24 | On R2 | Received by R3 | R3 routing table |
| --- | --- | --- | --- |
| Before | `65200 65300` | `65100 65200 65300`, rejected | no route |
| After | `65300` | `65100 65300`, accepted | via 10.0.23.1 |

This option does not change the routes that R2 sends to R5.

## 3. replace-as: hide the real AS in sent routes

```
router bgp 65100
 neighbor 10.0.25.2 local-as 65200 no-prepend replace-as
```

**Problem.** R2 sends R5 both ASes, 65200 and 65100. The path through R2 is therefore as long as the path through the ISP. On a tie, R5 picks the lowest router ID, which is the ISP's, and traffic takes the billed link.

**Effect.** R2 adds only 65200 towards R5. The path through R2 is the shortest again.

| 10.2.0.0/24 on R5 | Through R2 | Through the ISP | Installed route |
| --- | --- | --- | --- |
| Before | `65200 65100` | `65400 65100` | via 10.0.45.1 (ISP) |
| After | `65200` | `65400 65100` | via 10.0.25.1 (R2) |

`replace-as` is typed after `no-prepend`.

## Other commands

| Command | Where | Purpose |
| --- | --- | --- |
| `next-hop-self` | R1 and R2, on their iBGP session | iBGP does not change the next hop of routes learned over eBGP. Without this command, the next hop stays on a link the other router does not know, and the route is marked `inaccessible`. |
| `bgp bestpath compare-routerid` | R5 | Between two equivalent eBGP routes, compares router IDs instead of keeping the oldest route. The choice no longer depends on the order of arrival. |
| `filter-list 1 out` | R5 | Advertises only the customer's own networks, so that it does not become a transit between R2 and the ISP. |

## Summary

| Option | Direction, seen from R2 | Effect |
| --- | --- | --- |
| `local-as 65200` | Received and sent | R2 identifies itself as 65200 to R5, and adds 65200 in both directions |
| `no-prepend` | Received from R5 | 65200 is no longer added |
| `replace-as` | Sent to R5 | 65100 is no longer added |

## Load and verify

Paste each file from `configs/` in configuration mode on a blank router. The files contain the lines this lab needs, without the IOS XE defaults. The topology uses interfaces Ethernet0/0 to 0/2; adapt their names to your platform.

On R5, once BGP has converged:

```
R5-CUSTOMER# show ip bgp
     Network          Next Hop            Path
 *>  10.1.0.0/24      10.0.25.1           65200 i
 *                    10.0.45.1           65400 65100 i
 *>  10.2.0.0/24      10.0.25.1           65200 i
 *                    10.0.45.1           65400 65100 i
 *>  10.3.0.0/24      10.0.25.1           65200 65200 i
 *                    10.0.45.1           65400 65100 65200 i
 *>  10.5.0.0/24      0.0.0.0             i
```

Useful checks:

```
R5-CUSTOMER# traceroute 10.3.0.1 source Loopback0 numeric
R3-ALPES#    ping 10.5.0.1 source Loopback0
R1-NOVA#     show ip bgp 10.5.0.0
```

The first hop of the traceroute must be 10.0.25.1, the ping must succeed, and R1 must prefer the path through 10.0.12.2.
