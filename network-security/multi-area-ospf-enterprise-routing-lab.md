# Multi-Area OSPF Enterprise Routing Lab

## 1. Objective

To design, configure, and validate a hierarchical multi-area OSPF environment by:

- Establishing Area 0 as the OSPF backbone connecting two non-backbone areas through Area Border Routers (ABRs).
- Simulating enterprise-style routing between a server network and a branch network.
- Demonstrating route propagation, OSPF adjacency formation, and inter-area communication.
- Verifying convergence and reachability through structured CLI verification.
- Reflecting how enterprise networks scale routing operations by separating segments into multiple OSPF areas while maintaining centralized backbone connectivity through Area 0.

## 2. Business Problem

A single-area OSPF deployment scales poorly as the network grows. As more routers and links join Area 0:

- The link-state database (LSDB) grows on every router, consuming memory and CPU.
- Any topology change triggers full SPF recalculation across all routers.
- Operational boundaries between sites become blurred, making troubleshooting harder.
- There is no natural place to summarize routes or contain instability.

Multi-area OSPF addresses these issues by partitioning the routing domain into smaller, isolated SPF domains connected through a backbone, allowing the design to scale cleanly across enterprise sites.

## 3. Network Design Overview

### 3.1 Components

- Three Cisco routers (R1, R2, R3) running OSPFv2 on Cisco IOS
- Two Layer 3 switches (SW1, SW2) for LAN segments
- One server (SRV1) in the Server LAN
- One workstation (PC1) in the Branch LAN
- Two `/30` transit links between R1 and the ABRs

### 3.2 Interface Mapping

| Device | Interface | IP Address | Purpose |
|---|---|---|---|
| R1 | G0/0 | `10.0.12.1/30` | Link to R3 |
| R1 | G0/1 | `10.0.13.1/30` | Link to R2 |
| R1 | Lo0 | `1.1.1.1/32` | OSPF Router ID |
| R3 | G0/0 | `10.0.12.2/30` | Link to R1 |
| R3 | G0/2 | `192.168.10.1/24` | Server LAN gateway (Area 100) |
| R3 | Lo0 | `3.3.3.3/32` | OSPF Router ID |
| R2 | G0/1 | `10.0.13.2/30` | Link to R1 |
| R2 | G0/2 | `192.168.20.1/24` | Branch LAN gateway (Area 200) |
| R2 | Lo0 | `2.2.2.2/32` | OSPF Router ID |
| SRV1 | NIC | `192.168.10.2/24` | Server (GW `192.168.10.1`) |
| PC1 | NIC | `192.168.20.10/24` | Branch host (GW `192.168.20.1`) |

Loopbacks were configured on all three routers to provide deterministic OSPF router IDs.

### 3.3 Logical Topology

Traffic flows through three OSPF areas, each terminated on a dedicated ABR for the non-backbone areas:

![Multi-area OSPF topology](assets/ospf/logical-topology.png)

*Figure 1: Multi-area OSPF topology with R1 as the Area 0 backbone router, R3 as Server ABR (Area 100), and R2 as Branch ABR (Area 200).*

## 4. Configuration Summary

Configurations are shown by router. Each section follows the same order: hostname, physical interfaces, loopback, then OSPF process.

### 4.1 R1 - Backbone Router

```cisco
hostname R1
!
interface GigabitEthernet0/0
 description Link to R3 (Area 0)
 ip address 10.0.12.1 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/1
 description Link to R2 (Area 0)
 ip address 10.0.13.1 255.255.255.252
 no shutdown
!
interface Loopback0
 ip address 1.1.1.1 255.255.255.255
!
router ospf 1
 router-id 1.1.1.1
 network 10.0.12.0 0.0.0.3 area 0
 network 10.0.13.0 0.0.0.3 area 0
 network 1.1.1.1 0.0.0.0 area 0
```

### 4.2 R2 - Branch ABR

```cisco
hostname R2
!
interface GigabitEthernet0/1
 description Link to R1 (Area 0)
 ip address 10.0.13.2 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/2
 description Branch LAN (Area 200)
 ip address 192.168.20.1 255.255.255.0
 no shutdown
!
interface Loopback0
 ip address 2.2.2.2 255.255.255.255
!
router ospf 1
 router-id 2.2.2.2
 passive-interface GigabitEthernet0/2
 network 10.0.13.0 0.0.0.3 area 0
 network 192.168.20.0 0.0.0.255 area 200
 network 2.2.2.2 0.0.0.0 area 0
```

### 4.3 R3 - Server ABR

```cisco
hostname R3
!
interface GigabitEthernet0/0
 description Link to R1 (Area 0)
 ip address 10.0.12.2 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/2
 description Server LAN (Area 100)
 ip address 192.168.10.1 255.255.255.0
 no shutdown
!
interface Loopback0
 ip address 3.3.3.3 255.255.255.255
!
router ospf 1
 router-id 3.3.3.3
 passive-interface GigabitEthernet0/2
 network 10.0.12.0 0.0.0.3 area 0
 network 192.168.10.0 0.0.0.255 area 100
 network 3.3.3.3 0.0.0.0 area 0
```

## 5. OSPF Design Decisions

The design follows standard hierarchical OSPF principles. Each decision below was made for a specific operational reason rather than as a default.

### 5.1 Why Area 0 Exists

OSPF requires a backbone area (Area 0) that all non-backbone areas must touch, either directly or through a virtual link. R1 was placed in Area 0 exclusively so that both ABRs have a clean, single-hop path into the backbone.

### 5.2 Role of the ABRs

R2 and R3 each carry one interface in Area 0 and one in their respective LAN area. This makes them Area Border Routers responsible for propagating inter-area (`O IA`) routes between the backbone and their attached areas.

### 5.3 Why Passive Interfaces Were Used

LAN-facing interfaces (R3 G0/2 and R2 G0/2) were configured as passive. This prevents OSPF hello packets from being sent toward end-host segments where no OSPF neighbor exists, reducing unnecessary multicast traffic and limiting the attack surface, while still advertising those subnets into the OSPF domain.

### 5.4 Why Loopbacks Were Configured

Loopback interfaces were configured on every router to provide stable, deterministic OSPF Router IDs that do not depend on the up/down state of any physical interface. They also give each router a permanently reachable management address.

## 6. Initial Problems Encountered

After basic interface configuration, the following symptoms were observed during initial testing:

- `show ip ospf neighbor` returned no entries on R1.
- R2 and R3 LAN subnets were missing from R1's routing table.
- Debug output showed hello packets being transmitted but no adjacency progressing past INIT.
- End-to-end ping from PC1 to SRV1 failed with 100% packet loss.

## 7. Root Cause Analysis

OSPF requires the `network` statement under the routing process to match the interface address using a correctly sized wildcard mask. The original configuration on R2 used an incorrect wildcard mask, with two direct consequences:

- The G0/1 interface was never enrolled in the OSPF process for Area 0.
- Without an enrolled interface, R2 sent no hello packets and the R1-to-R2 adjacency could not progress past INIT.

Because the R1-to-R2 adjacency never formed, the Branch LAN (`192.168.20.0/24`) was never advertised into Area 0, which is why R1 and R3 had no route to it.

## 8. Solution Implementation

### 8.1 Wildcard Mask Correction on R2

```text
R2(config)# router ospf 1
R2(config-router)# no network 10.0.12.0 0.0.0.255 area 0
R2(config-router)# network 10.0.13.0 0.0.0.3 area 0
R2(config-router)# end
R2# clear ip ospf process
Reset ALL OSPF processes? [no]: yes
```

### 8.2 Outcome

The R1-to-R2 adjacency moved through EXSTART, EXCHANGE, and LOADING to FULL within seconds. Inter-area routes appeared in all three routing tables, and PC1-to-SRV1 reachability was restored.

### 8.3 Design Lesson

Wildcard masks under OSPF network statements must match the actual interface subnet. A mask that is too broad can incorrectly enrol unintended interfaces, while a mask that does not match the interface address at all will silently exclude it from the process.

## 9. Verification Results

Each control-plane state and data-plane flow was validated using standard OSPF verification commands and end-to-end ping. Representative outputs follow.

### 9.1 Neighbor Adjacencies

![show ip ospf neighbor on R1](assets/ospf/r1-neighbors.png)

*Figure 2: `show ip ospf neighbor` on R1, confirming FULL state with both ABRs.*

Both neighbor adjacencies reached the FULL state. R1 sees R2 (`2.2.2.2`) on G0/1 across the `10.0.13.0/30` link, and R3 (`3.3.3.3`) on G0/0 across the `10.0.12.0/30` link. FULL state confirms that hello/dead timers, area IDs, and MTU values all matched between neighbors.

### 9.2 Routing Table on R1

![show ip route ospf on R1](assets/ospf/r1-ospf-routes.png)

*Figure 3: `show ip route ospf` on R1, showing inter-area (`O IA`) routes to both LAN subnets.*

The `O IA` designator confirms inter-area route propagation. R1 has learned the Server LAN (`192.168.10.0/24`) via R3 on G0/0, and the Branch LAN (`192.168.20.0/24`) via R2 on G0/1. The `/32` entries for `2.2.2.2` and `3.3.3.3` confirm that the loopbacks are advertised into Area 0 as expected.

### 9.3 Routing Table on R3

![show ip route ospf on R3](assets/ospf/r3-ospf-routes.jpg)

*Figure 4: `show ip route ospf` on R3, with the Branch LAN reachable as an inter-area route through R1.*

R3 successfully learned the Branch LAN subnet (`192.168.20.0/24`) as an inter-area (`O IA`) route via R1 at `10.0.12.1`, confirming proper route propagation from R2 through the backbone. R3 also sees R2's loopback (`2.2.2.2`) as an intra-Area-0 route.

### 9.4 Routing Table on R2

![show ip route ospf on R2](assets/ospf/r2-ospf-routes.png)

*Figure 5: `show ip route ospf` on R2, with the Server LAN reachable as an inter-area route through R1.*

R2 successfully learned the Server LAN subnet (`192.168.10.0/24`) as an inter-area (`O IA`) route via R1 at `10.0.13.1`, confirming successful inter-area communication between Area 100 and Area 200. R2 also sees R3's loopback (`3.3.3.3`) as an intra-Area-0 route.

### 9.5 OSPF Protocol Status

![show ip protocols on R2](assets/ospf/r2-ip-protocols.png)

*Figure 6: `show ip protocols` on R2, confirming ABR role and passive LAN interface.*

R2 explicitly identifies itself as an Area Border Router participating in two areas (Area 0 and Area 200). The LAN-facing interface GigabitEthernet0/2 is correctly listed as passive, and the routing information sources show all three router IDs (`1.1.1.1`, `2.2.2.2`, `3.3.3.3`) exchanging updates.

### 9.6 End-to-End Reachability

![Ping from PC1 to SRV1](assets/ospf/end-to-end-ping.png)

*Figure 7: Ping from PC1 (Area 200) to SRV1 (Area 100) across the Area 0 backbone.*

PC1 in Area 200 successfully reached SRV1 (`192.168.10.2`) in Area 100 across the Area 0 backbone, confirming full inter-area connectivity. The first packet was lost while ARP resolution and adjacency caches populated, which is expected behaviour on a cold path. Subsequent replies returned with TTL 125, consistent with the three-hop path PC1 to R2 to R1 to R3 to SRV1.

### 9.7 Result Summary

- OSPF adjacencies reached FULL state on both R1-R2 and R1-R3 links.
- R1 learned both LAN subnets as inter-area (`O IA`) routes from the correct ABRs.
- Both ABRs learned the opposite LAN as an inter-area route through the backbone.
- All three loopback addresses were advertised and reachable across the OSPF domain.
- End-to-end inter-area reachability between PC1 and SRV1 was confirmed via ping.

## 10. Operational Commands Used

The following commands were used throughout configuration, validation, and troubleshooting:

```text
show ip ospf neighbor
show ip route ospf
show ip protocols
show ip ospf interface brief
show ip interface brief
ping
traceroute
clear ip ospf process
```

These commands were used to validate adjacency formation, confirm inter-area route propagation, verify interface participation, and troubleshoot routing inconsistencies.

## 11. Final Architecture Outcome

### 11.1 Areas Established

- **Area 0** - Backbone, hosted on R1 with `/30` transit links to both ABRs.
- **Area 100** - Server LAN (`192.168.10.0/24`), attached through R3.
- **Area 200** - Branch LAN (`192.168.20.0/24`), attached through R2.

### 11.2 Capabilities Delivered

- Hierarchical OSPF design with a dedicated backbone area.
- Area Border Router behaviour and inter-area (`O IA`) route propagation.
- Passive interface implementation on LAN-facing segments.
- Loopback advertisement for stable Router IDs and management reachability.
- Systematic verification using `show ip ospf neighbor`, `show ip route`, and `show ip protocols`.
- Documented troubleshooting workflow for wildcard mask misconfiguration.

### 11.3 Production Hardening - Next Steps

The current build is functional for a lab topology. The following refinements would be applied before promoting this design to a production environment:

- Configure OSPF authentication (MD5 or HMAC-SHA) on all adjacencies to prevent spoofed LSAs.
- Implement route summarization at the ABRs to reduce LSDB size in non-backbone areas.
- Consider stub or totally stub area types for Area 100 and Area 200 if external routes are not required.
- Add explicit OSPF hello/dead timer tuning where faster convergence is required.
- Configure BFD on transit links for sub-second failure detection.
- Forward OSPF and interface state changes to a syslog server for long-term auditability.
- Apply consistent loopback addressing and reserve a management VRF for out-of-band access.
