# ⚡ Cisco Lab: EIGRP Multi-AS Enterprise Network

> **Tools:** Cisco Packet Tracer · EIGRP AS 1 · AS 2 · AS 3 · AS 4 · AS 5 · Redistribution · D EX Routes · Router-on-a-Stick · 8 VLANs · DHCP Server · HTTP Server · SERVER-ROOM · ISP-1 · ISP-2

---

## 📌 Project Overview

**Project** is the most advanced EIGRP lab in this series — implementing **EIGRP Multi-AS (Multiple Autonomous Systems)** with **route redistribution** between 5 separate EIGRP processes on a single hub router. Four branch routers (BRANCH-A, BRANCH-B, BRANCH-C, BRANCH-D) each run their own EIGRP AS, and a central hub router (Router4, EIGRP-AS-5) connects everything — redistributing routes between all autonomous systems so every branch can reach every other branch and all servers.

The result: `D EX` (EIGRP External) routes appear in branch routing tables — routes that crossed an AS boundary via redistribution, carrying AD 170 instead of 90. This is a concept you'll see in real enterprise networks where mergers, acquisitions, or departmental separation create isolated EIGRP domains that must still communicate.

---

## 🗺️ Network Topology — 5 EIGRP Autonomous Systems

![Network topology](screenshots/topology-5as.png)

```
                         SERVER-ROOM
                    ┌──────────────────────────────────┐
                    │  DHCP-SERVER (10.1.1.2/24)       │
                    │  HTTP-SERVER (20.1.1.2/24)       │
                    │      Server1 ── Server0          │
                    └──────────────┬───────────────────┘
                                   │ FastEthernet 0/0 (10.1.1.0/24)
                                   │ FastEthernet 1/0 (20.1.1.0/24)
                    ┌──────────────┴───────────────────┐
                    │      Router4 — EIGRP-AS-5        │
                    │  HUB ROUTER — REDISTRIBUTOR      │
                    └──┬──────┬──────┬──────┬──────┬───┘
                 Se2/0  Se3/0  Se4/0  Se5/0  Se6/0  Se7/0
               1.1.1.0 2.1.1.0 3.1.1.0 4.1.1.0 5.1.1.0 6.1.1.0
               EIGRP1  EIGRP2  EIGRP3  EIGRP4  EIGRP5  EIGRP5
                  │       │       │       │       │       │
               Router0  Router1  Router2  Router3  ISP-1  ISP-2
              BRANCH-A BRANCH-B BRANCH-C BRANCH-D (5.1.1.0)(6.1.1.0)
             EIGRP-AS1 EIGRP-AS2 EIGRP-AS3 EIGRP-AS4
                  │       │       │       │
              Switch0  Switch1  Switch2  Switch3
             /    \   /    \   /    \   /    \
           PC0   PC1 PC2  PC3 PC4  PC5 PC6  PC7

BRANCH-A (AS 1): VLAN 10 (192.168.1.0/24) · VLAN 20 (192.168.2.0/24)
BRANCH-B (AS 2): VLAN 30 (192.168.3.0/24) · VLAN 40 (192.168.4.0/24)
BRANCH-C (AS 3): VLAN 50 (192.168.5.0/24) · VLAN 60 (192.168.6.0/24)
BRANCH-D (AS 4): VLAN 70 (192.168.7.0/24) · VLAN 80 (192.168.8.0/24)
HUB AS 5:        ISP-1 (5.1.1.0/24) · ISP-2 (6.1.1.0/24)
                 DHCP-SERVER (10.1.1.0/24) · HTTP-SERVER (20.1.1.0/24)
```

### Device & AS Role Summary

| Device   | Hostname   | EIGRP AS | Role |
|----------|-----------|----------|------|
| Router4  | Hub/EIGRP-AS-5 | **1, 2, 3, 4, 5** | Hub — runs ALL 5 AS processes + redistribution |
| Router0  | BRANCH-A  | AS 1     | Branch — VLAN 10, 20 |
| Router1  | BRANCH-B  | AS 2     | Branch — VLAN 30, 40 |
| Router2  | BRANCH-C  | AS 3     | Branch — VLAN 50, 60 |
| Router3  | BRANCH-D  | AS 4     | Branch — VLAN 70, 80 |
| Router5  | ISP-1     | AS 5     | ISP uplink — 5.1.1.0/24 |
| Router6  | ISP-2     | AS 5     | ISP uplink — 6.1.1.0/24 |

---

## ⚡ EIGRP Multi-AS Deep Dive

### What is EIGRP Multi-AS?

In standard EIGRP, all routers share one AS number and exchange routes freely. In **Multi-AS EIGRP**, different parts of the network run separate EIGRP processes with different AS numbers. Routes do NOT automatically cross AS boundaries — they must be **redistributed** between processes.

| | Single EIGRP AS | EIGRP Multi-AS (This Lab) |
|---|---|---|
| AS numbers | One (e.g., AS 100) | Multiple (AS 1, 2, 3, 4, 5) |
| Route sharing | Automatic within AS | Requires redistribution |
| Route type | D (AD 90) | D EX (AD 170) after redistribution |
| Use case | Single enterprise | Mergers, segmented orgs, multi-vendor |
| Hub router | Not needed | **Mandatory** — must redistribute between AS |

---

### Why D EX Routes? — EIGRP External Routes

When a route is redistributed from one EIGRP AS into another, it becomes an **External EIGRP route** with:
- Prefix `D EX` in routing table
- **Admin Distance = 170** (vs internal EIGRP = 90)
- **Metric [170/3328000]** — higher than internal [90/2816000]

This higher AD/metric tells the router: "this route was NOT originally learned within my EIGRP domain — it came from outside." This distinction allows policy-based path selection when both internal and external routes exist for the same prefix.

**In this lab — from BRANCH-A (Router0) `show ip route`:**
```
D EX  2.1.1.0  [170/3328000] via 1.1.1.1  ← BRANCH-B WAN (came via redistribution)
D EX  192.168.3.0 [170/3328000] via 1.1.1.1 ← BRANCH-B VLAN 30
D EX  192.168.5.0 [170/3328000] via 1.1.1.1 ← BRANCH-C VLAN 50
D EX  192.168.7.0 [170/3328000] via 1.1.1.1 ← BRANCH-D VLAN 70
```

All routes from other branches arrive as `D EX` [170/3328000] — they crossed an AS boundary at Router4.

**Hub Router4 `show ip route` — both D internal and D EX:**
```
D EX  192.168.1.0 [90/2816000] via 1.1.1.2  ← BRANCH-A VLAN 10 (internal to AS1 from Router4's view)
D EX  192.168.3.0 [90/2816000] via 2.1.1.2  ← BRANCH-B VLAN 30
D EX  192.168.5.0 [90/2816000] via 3.1.1.2  ← BRANCH-C VLAN 50
D EX  192.168.7.0 [90/2816000] via 4.1.1.2  ← BRANCH-D VLAN 70
```

Router4 sees branch VLANs as `D EX [90/2816000]` — external from its perspective since they came from a different AS.

---

### EIGRP Multi-AS Hub-and-Spoke Design

Router4 is the **redistribution hub**. It runs 5 EIGRP processes simultaneously:

```
Router4 EIGRP processes:
  Process 1 → Serial2/0 ↔ BRANCH-A (AS 1)
  Process 2 → Serial3/0 ↔ BRANCH-B (AS 2)
  Process 3 → Serial4/0 ↔ BRANCH-C (AS 3)
  Process 4 → Serial5/0 ↔ BRANCH-D (AS 4)
  Process 5 → Serial6/0 ↔ ISP-1 (5.1.1.0)
             → Serial7/0 ↔ ISP-2 (6.1.1.0)
             → FastEthernet0/0 (DHCP 10.1.1.0)
             → FastEthernet1/0 (HTTP 20.1.1.0)
```

**Redistribution commands on Router4:**
```cisco
! Redistribute AS1 into AS2, AS3, AS4, AS5
router eigrp 1
 redistribute eigrp 2 metric 10000 100 255 1 1500
 redistribute eigrp 3 metric 10000 100 255 1 1500
 redistribute eigrp 4 metric 10000 100 255 1 1500
 redistribute eigrp 5 metric 10000 100 255 1 1500

router eigrp 2
 redistribute eigrp 1 metric 10000 100 255 1 1500
 redistribute eigrp 3 metric 10000 100 255 1 1500
 ...and so on for all 5 processes
```

The `metric` keyword provides the seed metric (BW, Delay, Reliability, Load, MTU) since external routes don't carry the original EIGRP metric across the AS boundary.

---

## ⚙️ Full Configuration

### Router4 (Hub) — 5 EIGRP Processes

```cisco
! EIGRP AS 1 — connects to BRANCH-A
router eigrp 1
 network 1.1.1.0 0.0.0.255
 redistribute eigrp 2 metric 10000 100 255 1 1500
 redistribute eigrp 3 metric 10000 100 255 1 1500
 redistribute eigrp 4 metric 10000 100 255 1 1500
 redistribute eigrp 5 metric 10000 100 255 1 1500

! EIGRP AS 2 — connects to BRANCH-B
router eigrp 2
 network 2.1.1.0 0.0.0.255
 redistribute eigrp 1 metric 10000 100 255 1 1500
 redistribute eigrp 3 metric 10000 100 255 1 1500
 redistribute eigrp 4 metric 10000 100 255 1 1500
 redistribute eigrp 5 metric 10000 100 255 1 1500

! EIGRP AS 3 — connects to BRANCH-C
router eigrp 3
 network 3.1.1.0 0.0.0.255
 redistribute eigrp 1 metric 10000 100 255 1 1500
 redistribute eigrp 2 metric 10000 100 255 1 1500
 redistribute eigrp 4 metric 10000 100 255 1 1500
 redistribute eigrp 5 metric 10000 100 255 1 1500

! EIGRP AS 4 — connects to BRANCH-D
router eigrp 4
 network 4.1.1.0 0.0.0.255
 redistribute eigrp 1 metric 10000 100 255 1 1500
 redistribute eigrp 2 metric 10000 100 255 1 1500
 redistribute eigrp 3 metric 10000 100 255 1 1500
 redistribute eigrp 5 metric 10000 100 255 1 1500

! EIGRP AS 5 — SERVER-ROOM + ISP links
router eigrp 5
 network 5.1.1.0 0.0.0.255
 network 6.1.1.0 0.0.0.255
 network 10.1.1.0 0.0.0.255
 network 20.1.1.0 0.0.0.255
 redistribute eigrp 1 metric 10000 100 255 1 1500
 redistribute eigrp 2 metric 10000 100 255 1 1500
 redistribute eigrp 3 metric 10000 100 255 1 1500
 redistribute eigrp 4 metric 10000 100 255 1 1500
```

### BRANCH-A (Router0) — EIGRP AS 1

```cisco
router eigrp 1
 network 192.168.1.0 0.0.0.255
 network 192.168.2.0 0.0.0.255
 network 1.1.1.0 0.0.0.255
 no auto-summary
```

Router-on-a-Stick subinterfaces:
```cisco
interface fastEthernet 0/0.10
 encapsulation dot1Q 10
 ip address 192.168.1.1 255.255.255.0
 ip helper-address 10.1.1.2

interface fastEthernet 0/0.20
 encapsulation dot1Q 20
 ip address 192.168.2.1 255.255.255.0
 ip helper-address 10.1.1.2
```

Same pattern for BRANCH-B (AS 2), BRANCH-C (AS 3), BRANCH-D (AS 4).

---

## 📊 EIGRP Multi-AS Verification — Deep Analysis

### BRANCH-A (Router0) `show ip route` — D EX Routes

```
D    1.0.0.0/8 is a summary, Null0            ← Auto-summary
C    1.1.1.0 directly connected, Serial2/0
C    192.168.1.0 directly connected, Fa0/0.10
C    192.168.2.0 directly connected, Fa0/0.20

D EX  2.1.1.0  [170/3328000] via 1.1.1.1, Serial2/0  ← BRANCH-B WAN
D EX  3.1.1.0  [170/3328000] via 1.1.1.1, Serial2/0  ← BRANCH-C WAN
D EX  4.1.1.0  [170/3328000] via 1.1.1.1, Serial2/0  ← BRANCH-D WAN
D EX  5.1.1.0  [170/3328000] via 1.1.1.1, Serial2/0  ← ISP-1
D EX  6.1.1.0  [170/3328000] via 1.1.1.1, Serial2/0  ← ISP-2
D EX  10.1.1.0 [170/3328000] via 1.1.1.1, Serial2/0  ← DHCP Server
D EX  20.1.1.0 [170/3328000] via 1.1.1.1, Serial2/0  ← HTTP Server

D EX  192.168.3.0/24 [170/3328000] via 1.1.1.1  ← BRANCH-B VLAN 30
D EX  192.168.4.0/24 [170/3328000] via 1.1.1.1  ← BRANCH-B VLAN 40
D EX  192.168.5.0/24 [170/3328000] via 1.1.1.1  ← BRANCH-C VLAN 50
D EX  192.168.6.0/24 [170/3328000] via 1.1.1.1  ← BRANCH-C VLAN 60
D EX  192.168.7.0/24 [170/3328000] via 1.1.1.1  ← BRANCH-D VLAN 70
D EX  192.168.8.0/24 [170/3328000] via 1.1.1.1  ← BRANCH-D VLAN 80
```

> Every remote route = `D EX [170/3328000]`
> All pointing to 1.1.1.1 (Router4's Serial2/0) — the redistribution hub ✅

### Router4 (Hub) `show ip route` — All Branches Visible

```
C    1.1.1.0  directly connected, Serial2/0
C    2.1.1.0  directly connected, Serial3/0
C    3.1.1.0  directly connected, Serial4/0
C    4.1.1.0  directly connected, Serial5/0
C    5.1.1.0  directly connected, Serial6/0
C    6.1.1.0  directly connected, Serial7/0
C    10.1.1.0 directly connected, FastEthernet0/0
C    20.1.1.0 directly connected, FastEthernet1/0

D EX  192.168.1.0/24 [90/2816000] via 1.1.1.2, Serial2/0   ← BRANCH-A
D EX  192.168.2.0/24 [90/2816000] via 1.1.1.2, Serial2/0
D EX  192.168.3.0/24 [90/2816000] via 2.1.1.2, Serial3/0   ← BRANCH-B
D EX  192.168.4.0/24 [90/2816000] via 2.1.1.2, Serial3/0
D EX  192.168.5.0/24 [90/2816000] via 3.1.1.2, Serial4/0   ← BRANCH-C
D EX  192.168.6.0/24 [90/2816000] via 3.1.1.2, Serial4/0
D EX  192.168.7.0/24 [90/2816000] via 4.1.1.2, Serial5/0   ← BRANCH-D
D EX  192.168.8.0/24 [90/2816000] via 4.1.1.2, Serial5/0
```

Router4 sees branch VLANs as `D EX [90/2816000]` — external because received from a different AS, but metric [90] because Router4 itself is the redistribution point (one hop away on its own serial).

### Router4 `show ip eigrp neighbors` — All 6 Neighbors

```
IP-EIGRP neighbors for process 1
H    Address    Interface   Hold  Uptime     SRTT  RTO    Q   Seq
0    1.1.1.2    Se2/0       13    00:18:05   40    1000   0   28

IP-EIGRP neighbors for process 2
H    Address    Interface   Hold  Uptime     SRTT  RTO    Q   Seq
0    2.1.1.2    Se3/0       13    00:17:01   40    1000   0   33

IP-EIGRP neighbors for process 3
H    Address    Interface   Hold  Uptime     SRTT  RTO    Q   Seq
0    3.1.1.2    Se4/0       14    00:15:19   40    1000   0   40

IP-EIGRP neighbors for process 4
H    Address    Interface   Hold  Uptime     SRTT  RTO    Q   Seq
0    4.1.1.2    Se5/0       12    00:14:33   40    1000   0   40

IP-EIGRP neighbors for process 5
H    Address    Interface   Hold  Uptime     SRTT  RTO    Q   Seq
0    5.1.1.2    Se6/0       10    00:12:36   40    1000   0   54
1    6.1.1.2    Se7/0       11    00:11:39   40    1000   0   31
```

**6 EIGRP neighbors across 5 processes — all active, Q=0 (no queued packets).** ✅
Router4 is the only router in the network that maintains neighbors in multiple EIGRP processes simultaneously.

### Router4 `show ip eigrp traffic` — 5 Processes Active

```
IP-EIGRP Traffic Statistics for process 1:
  Hellos sent/received: 246/245
  Updates sent/received: 28/15
  Queries sent/received: 1/0
  Replies sent/received: 0/0
  Acks sent/received: 11/22
  SIA-Queries/Replies: 0/0

IP-EIGRP Traffic Statistics for process 2:
  Hellos sent/received: 242/232
  Updates sent/received: 40/17
  Queries sent/received: 1/0
  Replies sent/received: 0/0
  Acks sent/received: 7/28

IP-EIGRP Traffic Statistics for process 3:
  Hellos sent/received: 240/211
  Updates sent/received: 55/20
  Queries sent/received: 4/1
  Replies sent/received: 1/3
  Acks sent/received: 15/34

IP-EIGRP Traffic Statistics for process 4:
  Hellos sent/received: 236/200
  ...
```

246 hellos sent by process 1 — active keepalive traffic showing all sessions healthy. Updates show redistribution is actively happening across all 5 processes. SIA-Queries = 0 — no stuck-in-active routes, network stable. ✅

---

## 🌐 DHCP Server (10.1.1.2) — 8 VLANs, All AS

Centralized DHCP at 10.1.1.2 in the SERVER-ROOM serves all 8 VLANs across all 4 branch EIGRP ASes. DHCP relay (`ip helper-address 10.1.1.2`) on every branch router subinterface sends requests across AS boundaries via redistributed D EX routes to reach the server.

| Pool | Default Gateway | DNS Server | Start IP | Area |
|---|---|---|---|---|
| VLAN 10 | 192.168.1.1 | 8.8.8.8 | 192.168.1.1 | AS 1 |
| VLAN 20 | 192.168.2.1 | 8.8.8.8 | 192.168.2.1 | AS 1 |
| VLAN 30 | 192.168.3.1 | 8.8.8.8 | 192.168.3.1 | AS 2 |
| VLAN 40 | 192.168.4.1 | 8.8.8.8 | 192.168.4.1 | AS 2 |
| VLAN 50 | 192.168.5.1 | 8.8.8.8 | 192.168.5.1 | AS 3 |
| VLAN 60 | 192.168.6.1 | 8.8.8.8 | 192.168.6.1 | AS 3 |
| VLAN 70 | 192.168.7.1 | 8.8.8.8 | 192.168.7.1 | AS 4 |
| VLAN 80 | 192.168.8.1 | 8.8.8.8 | 192.168.8.1 | AS 4 |

DHCP unicast relay crosses EIGRP AS boundaries via redistributed routes — proving redistribution works end-to-end for real traffic, not just pings.

---

## 🖥️ HTTP Server (20.1.1.2) — "EIGRP MULTI AS"

HTTP server in the SERVER-ROOM hosts the web page titled **"EIGRP MULTI AS"**. Verified from PC6 (VLAN 70, BRANCH-D, AS 4):

```
URL: http://20.1.1.2
Page Title: EIGRP MULTI AS ✅
```

Route from PC6 to HTTP server:
```
PC6 → Switch3 → BRANCH-D (Fa0/0.70) → Serial5/0 → Router4 (hub) → Fa1/0 → HTTP-SERVER
```

PC6 uses a D EX route to reach 20.1.1.0/24 — the route was redistributed from AS 5 into AS 4 at Router4. ✅

---

## ✅ End-to-End Verification

### Cross-AS Pings — from PC0 (VLAN 10, BRANCH-A, AS 1)

```
ping 192.168.2.2  → PC1 VLAN 20 same AS 1 — 25% loss (ARP) ✅
ping 192.168.4.2  → PC3 VLAN 40 BRANCH-B AS 2 — 25% loss ✅
ping 192.168.6.2  → PC5 VLAN 60 BRANCH-C AS 3 — 25% loss ✅
```

### HTTP from PC6 (VLAN 70, BRANCH-D, AS 4)
```
http://20.1.1.2  →  "EIGRP MULTI AS" page loaded ✅
```

---

## 🧠 Key Concepts Summary

| Feature | Detail |
|---|---|
| EIGRP Multi-AS | 5 separate EIGRP processes (AS 1–5) on Router4 simultaneously |
| Redistribution | Every AS redistributes into every other AS at the hub |
| D EX Routes | AD 170 — external EIGRP routes (crossed AS boundary) |
| D Internal | AD 90 — native EIGRP routes within same AS |
| Metric [170/3328000] | External metric — seed metric provided at redistribution point |
| Metric [90/2816000] | Router4's view of branch VLANs — one serial hop |
| Auto-Summary | `1.0.0.0/8 via Null0` — EIGRP auto-summarizes classful boundaries |
| 6 EIGRP Neighbors | Router4 maintains neighbors in 5 separate processes — industry-rare design |
| SIA-Queries = 0 | No Stuck-in-Active routes — network fully stable ✅ |
| DHCP Cross-AS | DHCP relay crosses AS boundaries via redistributed D EX routes |
| HTTP Server | "EIGRP MULTI AS" at 20.1.1.2 — reachable from all 4 branch ASes |
| Q Count = 0 | All 6 neighbors have no queued packets — healthy convergence |

---

## 🔍 EIGRP Multi-AS Verification Commands

```cisco
show ip route                     ! Full table — D=internal, D EX=external, C=connected
show ip route eigrp               ! EIGRP routes only (D and D EX)
show ip eigrp neighbors           ! All neighbors — shows per-process
show ip eigrp traffic             ! Per-process stats — hellos, updates, queries
show ip eigrp topology            ! DUAL table — FD, RD, successors per process
show ip eigrp interfaces          ! Which interfaces run which EIGRP process
show ip protocols                 ! All routing protocols — EIGRP AS numbers, networks
```

---

## 📁 Repository Structure

```
📦 Project-122-EIGRP-MultiAS/
├── 📄 README.md
├── 📁 screenshots/
│   ├── topology-5as.png
│   ├── branch-a-show-ip-route-dex.png
│   ├── cross-as-ping.png
│   ├── dhcp-server-8vlans.png
│   ├── http-eigrp-multi-as.png
│   ├── router4-eigrp-neighbors-5process.png
│   ├── router4-eigrp-traffic-5process.png
│   └── router4-show-ip-route.png
└── 📄 Project122.pkt
```

---

## 📸 Screenshots

**Branch a show IP route dex**

![Branch a show IP route dex](screenshots/branch-a-show-ip-route-dex.png)

**Cross as ping**

![Cross as ping](screenshots/cross-as-ping.png)

**DHCP server 8vlans**

![DHCP server 8vlans](screenshots/dhcp-server-8vlans.png)

**HTTP EIGRP multi as**

![HTTP EIGRP multi as](screenshots/http-eigrp-multi-as.png)

**Router4 EIGRP neighbors 5process**

![Router4 EIGRP neighbors 5process](screenshots/router4-eigrp-neighbors-5process.png)

**Router4 EIGRP traffic 5process**

![Router4 EIGRP traffic 5process](screenshots/router4-eigrp-traffic-5process.png)

**Router4 show IP route**

![Router4 show IP route](screenshots/router4-show-ip-route.png)

---

## 👤 Author

**Maaz Khan**
CCNA Certified · Network Engineer · NOC Engineer
📍 Lower Dir, KPK, Pakistan
🔗 [LinkedIn](https://linkedin.com/in/maazkhanms) 

---

> *"EIGRP Multi-AS: when one autonomous system isn't enough, you redistribute your way through all of them."*
