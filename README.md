# Multi-Site Enterprise Network: VLSM Addressing and Static Routing

A three-site network (Los Angeles, New York, Miami) built with Cisco routers and Catalyst switches. A single /24 is subnetted with VLSM, static routing connects the sites, and ping tests from a PC at each site confirm end-to-end connectivity.

**Date:** 2026-12-01
**Tools:** Cisco IOS XE, Catalyst 9200L switches, Windows command line (`ipconfig`, `ping`), Excel

---

## My Role

Completed with three classmates. I took the lead on:

- Designing the VLSM addressing plan and building the Excel table
- Configuring [routers / switches / which sites]
- Writing the static routes
- Running connectivity tests and troubleshooting failed pings
- Compiling the final documentation
- 
## Overview

Each site needed a LAN sized for its host count, and the sites are linked by two point-to-point WAN links. The goal was to plan the addressing, configure the devices, and prove every site could reach every other site.

## Topology

```
   LA LAN              NY LAN              MIA LAN
 10.99.27.128/26     10.99.27.0/25      10.99.27.192/28
      |                   |                   |
   [LA-RTR] --------- [NY-RTR] --------- [MIA-RTR]
        LA-NY WAN           NY-MIA WAN
      10.99.27.208/30     10.99.27.212/30
```

New York is the middle site, so LA-to-Miami traffic passes through the NY router.

## Addressing Plan (VLSM)

Starting block: `10.99.27.0/24`. The largest subnet is allocated first so the blocks pack together without overlap.

| Subnet | Hosts needed | Block size | Network | Usable range | Broadcast | Mask |
|---|---|---|---|---|---|---|
| NY LAN | 67 | 128 | 10.99.27.0 | .1 - .126 | .127 | /25 |
| LA LAN | 35 | 64 | 10.99.27.128 | .129 - .190 | .191 | /26 |
| MIA LAN | 13 | 16 | 10.99.27.192 | .193 - .206 | .207 | /28 |
| LA-NY WAN | 2 | 4 | 10.99.27.208 | .209 - .210 | .211 | /30 |
| NY-MIA WAN | 2 | 4 | 10.99.27.212 | .213 - .214 | .215 | /30 |

Block size is the smallest power of 2 that covers the hosts plus the network and broadcast addresses.

## Device Configuration

| Device | Interface | IP address | Role |
|---|---|---|---|
| LA-RTR | Gi0/0/0 | 10.99.27.190/26 | LA LAN gateway |
| LA-RTR | Gi0/0/1 | 10.99.27.209/30 | WAN to NY |
| NY-RTR | Gi0/0/0 | 10.99.27.126/25 | NY LAN gateway |
| NY-RTR | Gi0/0/1 | 10.99.27.210/30 | WAN to LA |
| NY-RTR | Gi0/0/2 | 10.99.27.213/30 | WAN to MIA |
| MIA-RTR | Gi0/0/0 | 10.99.27.206/28 | MIA LAN gateway |
| MIA-RTR | Gi0/0/2 | 10.99.27.214/30 | WAN to NY |
| LA-SWI | Vlan1 | 10.99.27.189/26 | Management, gateway .190 |
| NY-SWI | Vlan1 | 10.99.27.125/25 | Management, gateway .126 |
| MIA-SWI | Vlan1 | 10.99.27.205/28 | Management, gateway .206 |

**Test PCs:** LA-PC `10.99.27.129`, NY-PC `10.99.27.1`, MIA-PC `10.99.27.193`

## Routing

Static routes on all three routers give every site a path to every subnet it isn't directly connected to (verified with `show ip route`):

| Router | Static routes to | Next hop direction |
|---|---|---|
| LA-RTR | NY LAN, MIA LAN, NY-MIA WAN | Toward NY |
| NY-RTR | LA LAN, MIA LAN | Toward LA / toward MIA |
| MIA-RTR | NY LAN, LA LAN, LA-NY WAN | Toward NY |

## Verification

From a PC at each site, I ran `ipconfig` and pinged every router interface, switch management address, and the other sites' PCs.

- Every target replied, with **0% packet loss on retests**
- The first ping to a new destination sometimes dropped a packet, which is normal while ARP entries populate
- TTL values in the replies matched the expected router hop counts, confirming LA-to-Miami traffic crosses New York

## Skills Demonstrated

- Subnetting and VLSM address planning
- Cisco router and switch configuration (interfaces, management IPs, default gateways)
- Static routing and reading routing tables
- Network testing and troubleshooting with `ping` and `ipconfig`
- Technical documentation and teamwork

## Files

| Folder | Contents |
|---|---|
| [docs](docs/) | VLSM spreadsheet |
| [configs](configs/) | Router routing tables and interface status, switch configs (trimmed for readability, passwords and certificates removed) |
| [tests](tests/) | `ipconfig` and `ping` output from each site's PC |

Quick links: [LA router](configs/LA-RTR.txt) | [NY router](configs/NY-RTR.txt) | [MIA router](configs/MIA-RTR.txt) | [LA switch](configs/LA-SWI.txt) | [NY switch](configs/NY-SWI.txt) | [MIA switch](configs/MIA-SWI.txt)
