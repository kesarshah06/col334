# COL334: Assignment 4 — Make the Network Find Its Way

A comprehensive study and comparative analysis of **Static Routing**, **RIPv2 (Distance-Vector)**, and **OSPF (Link-State)** routing protocols using Cisco Packet Tracer. The project explores path selection algorithms, Equal-Cost Multi-Path (ECMP) routing, cost metric tuning, and protocol convergence behavior under link failure conditions.

---


## 🌐 Network Topology & Addressing Plan

The network consists of a diamond topology of four Cisco 2911 routers (`R1`–`R4`) and four local area networks (`LAN A`–`LAN D`), each hosting a PC client (`PC-A`–`PC-D`).

```
                    [ PC-B ]
                       |
                   (LAN B: 192.168.2.0/24)
                       |
                     [ R2 ]
                    /  |   \
        10.0.12.0/30   |    10.0.24.0/30
                 /     |     \
               /    10.0.23.0/30 (Serial DCE)
             /         |         \
   [ PC-A ]-LAN A---[ R1 ]     [ R4 ]---LAN D-[ PC-D ]
   (192.168.1.0/24)    \         /   (192.168.4.0/24)
                        \       /
                    10.0.13.0/30 10.0.34.0/30
                          \   /
                          [ R3 ]
                            |
                   (LAN C: 192.168.3.0/24)
                            |
                         [ PC-C ]
```

### IP Subnet Allocations

| Link / Network | Subnet | Interface / Device Endpoints |
| :--- | :--- | :--- |
| **LAN A** | `192.168.1.0/24` | PC-A (`.10`), R1 `Gi0/0` (`.1`) |
| **LAN B** | `192.168.2.0/24` | PC-B (`.10`), R2 `Gi0/0` (`.1`) |
| **LAN C** | `192.168.3.0/24` | PC-C (`.10`), R3 `Gi0/0` (`.1`) |
| **LAN D** | `192.168.4.0/24` | PC-D (`.10`), R4 `Gi0/0` (`.1`) |
| **R1 – R2** | `10.0.12.0/30` | R1 `Gi0/1` (`.1`), R2 `Gi0/1` (`.2`) |
| **R1 – R3** | `10.0.13.0/30` | R1 `Gi0/2` (`.1`), R3 `Gi0/1` (`.2`) |
| **R2 – R4** | `10.0.24.0/30` | R2 `Gi0/2` (`.1`), R4 `Gi0/1` (`.2`) |
| **R3 – R4** | `10.0.34.0/30` | R3 `Gi0/2` (`.1`), R4 `Gi0/2` (`.2`) |
| **R2 – R3 (Serial)** | `10.0.23.0/30` | R2 `Se0/0/0` (`.1`, DCE), R3 `Se0/0/0` (`.2`) |

---

## 🔬 Experimental Phases

### 1. Base Topology (`base.pkt`)
* Configures base router interface addresses, PC gateways, hostnames, and message-of-the-day (MOTD) banners.
* Installed `HWIC-2T` serial modules on R2 and R3; configured clock rate of 128,000 bps on R2 (DCE).
* Baseline reachability tested with zero routing protocols configured.

### 2. Part A: Static Routing (`partA_static.pkt`)
* Configured exactly three explicit static routes (`ip route <dest> <mask> <next-hop>`) per router.
* Remote paths from R1 to LAN D and R4 to LAN A route deterministically via R2.
* Verified end-to-end traceroute path: `PC-A -> R1 -> R2 -> R4 -> PC-D`.

### 3. Part B: RIPv2 Dynamic Routing (`partB_rip.pkt`)
* Distance-vector routing configured using RIPv2 (`no auto-summary`).
* Demonstrated **Equal-Cost Multi-Path (ECMP)**: R1 discovers two parallel paths to LAN D (via R2 and R3) with identical hop counts of 2, load-balancing traffic across both neighbors.

### 4. Part C: OSPF & Link Cost Engineering (`partC_ospf_planA.pkt` & `partC_ospf_planB.pkt`)
* Single-area OSPF (Area 0) deployed with explicit wildcard network statements.
* **Plan A**: Interface costs tuned (R1-R2 = 1, R2-R4 = 1, R1-R3 = 5, R3-R4 = 5). R1 selects `R1-R2-R4` with a cumulative metric of 3 ($1 + 1 + 1$).
* **Plan B**: Link costs on R1-R2 and R2-R4 increased to 10. Dijkstra's Shortest Path First (SPF) algorithm automatically reroutes traffic to `R1-R3-R4` (metric 11 vs 21).

### 5. Part D: Link Failure & Resilience Analysis (`partD_ospf_linkdown.pkt` & `partD_rip_linkdown.pkt`)
* Administratively severed link R2–R4 (`shutdown` on R2 `Gi0/2`) to evaluate protocol failover dynamics:
  * **OSPF**: Event-triggered Link State Advertisements (LSAs) immediately flooded; sub-second recalculation reroutes traffic through the serial link (`R1-R2-R3-R4`, metric 8). Upon restoration (`no shutdown`), preemption restores the metric to 3 within milliseconds.
  * **RIPv2**: Relies on a 180-second hold-down timer before invalidating the route through R2, eventually converging to the surviving 2-hop route via R3.

---

## 📊 Protocol Comparison Summary

| Property | Static Routing | RIPv2 | OSPF |
| :--- | :--- | :--- | :--- |
| **How are routes obtained?** | Manually entered by administrator on each router. | Dynamically exchanged via distance-vector periodic multicast updates (Bellman-Ford). | Dynamically calculated using Dijkstra's Link-State SPF algorithm from flooded LSAs. |
| **Adapts automatically to link failure?** | **No** (traffic drops until manual reconfiguration). | **Yes**, but slowly (waits for timeout / 180s hold-down timer). | **Yes**, rapidly (event-triggered LSAs cause sub-second SPF recalculation). |
| **Path Selection Metric** | Administrative configuration / distance. | Hop count (lowest router hops, max 15 hops). | Cumulative link cost based on interface bandwidth. |
| **Administrative Configuration** | Every remote subnet and next-hop on every router. | RIP process, version 2, disable auto-summary, network statements. | OSPF process, Area 0, wildcard network statements, interface costs (`ip ospf cost`). |

---

## 📁 Repository Directory Structure

```text
.
├── README.md                      # Project documentation and summary
├── answers.txt                    # Automated grading test answers
├── report.pdf                     # Generated PDF report with screenshots and analysis
├── report.tex                     # Complete LaTeX source code of the report
├── COL334_2601_Assignment4.pdf    # Assignment specification sheet
│
├── base.pkt                       # Base topology (no routing)
├── partA_static.pkt               # Static routing implementation
├── partB_rip.pkt                  # RIPv2 implementation
├── partC_ospf_planA.pkt           # OSPF with Plan A costs
├── partC_ospf_planB.pkt           # OSPF with Plan B costs
├── partD_ospf_linkdown.pkt        # OSPF during R2-R4 link failure
├── partD_rip_linkdown.pkt         # RIPv2 during R2-R4 link failure
│
├── configs/                       # Cisco IOS running-config files (28 files)
│   ├── base/                      # R1.txt - R4.txt
│   ├── partA_static/              # R1.txt - R4.txt
│   ├── partB_rip/                 # R1.txt - R4.txt
│   ├── partC_ospf_planA/          # R1.txt - R4.txt
│   ├── partC_ospf_planB/          # R1.txt - R4.txt
│   ├── partD_ospf_linkdown/       # R1.txt - R4.txt
│   └── partD_rip_linkdown/        # R1.txt - R4.txt
│
└── screenshots/                   # Verification captures & test output
    ├── partA/                     # ICMP pings, traceroute, R1 routing table
    ├── partC_A/                   # Plan A traceroute & routing table
    ├── partC_B/                   # Plan B traceroute & routing table
    ├── partD_ospf/                # OSPF link failure & restoration captures
    ├── partD_rip/                 # RIPv2 link failure & convergence captures
    └── Evidences/                 # Consolidated evidence captures
```

---

## 🛠️ Requirements & Tools
* **Simulator**: Cisco Packet Tracer $\ge 8.2$ (Tested on Version `9.0.1` macOS)
* **Report Compilation**: Python 3 (`reportlab`) or LaTeX (`pdflatex`)

---


