# Multi-Area OSPF Routing Project | GNS3 & Linux
<img width="1917" height="866" alt="Screenshot 2026-12-17 161705" src="https://github.com/user-attachments/assets/63667ed1-b795-45a9-b521-ba85b05e19f6" />

##  Project Overview

This project was developed as a **Final Project for the Computer Networks course** at university.

The objective was to design and implement a multi-area OSPF network using **GNS3**, focusing on dynamic routing, network redundancy, routing convergence, and network monitoring.

The project consists of 9 routers distributed across 3 OSPF areas, with each router connected to its own LAN. Additional Linux integration was implemented to simulate a more realistic network management and monitoring environment.

##  Network Topology

The network consists of:

- **9 Cisco Routers** distributed across 3 OSPF areas.
- **Area 0:** Backbone Area.
- **Area 1:** First non-backbone area.
- **Area 2:** Second non-backbone area.
- Each area contains 3 routers connected in a triangular topology.
- Each router has its own LAN.
- Point-to-point WAN connections using `/30` subnets.
- Loopback interfaces used for OSPF Router ID assignment.
- A shared Ethernet segment for DR/BDR election.

## ⚙️ Routing & Network Configuration

### OSPFv2 Configuration
- Implemented Multi-Area OSPF.
- Configured OSPF Neighbor Relationships.
- Assigned Router IDs using Loopback Interfaces.
- Configured Area Border Routers (ABRs).
- Analyzed OSPF routing tables and route metrics.
- Examined the OSPF Link-State Database (LSDB).

### DR/BDR Election
- Configured a shared Ethernet segment to demonstrate OSPF DR/BDR elections.
- Identified DR, BDR, and DROther routers.
- Explored OSPF interface priority and its impact on the election process.

### Network Redundancy & Convergence
- Tested alternative routing paths between routers.
- Simulated WAN link failures.
- Observed OSPF convergence and routing table updates.
- Verified end-to-end connectivity between LAN networks.

## 🐧 Linux Integration & Network Monitoring

An Ubuntu Linux machine was integrated into the GNS3 topology to extend the project beyond basic router configuration.

Implemented tasks include:

- Configured SSH access to Cisco routers for remote management.
- Used PuTTY to establish and manage SSH sessions.
- Used Wireshark to capture and analyze network traffic.
- Practiced essential Linux networking commands.
- Performed basic network troubleshooting and connectivity testing.

## 🔍 Verification & Testing

The following commands were used to verify OSPF operation and network connectivity:

| Command | Purpose |
|---|---|
| `show ip ospf neighbor` | Verify OSPF neighbor relationships |
| `show ip route ospf` | Display OSPF-learned routes |
| `show ip ospf interface brief` | Inspect OSPF-enabled interfaces |
| `show ip protocols` | Verify routing protocol configuration |
| `show ip ospf database` | Examine the OSPF LSDB |
| `ping` | Test end-to-end connectivity |

## 🛠️ Tools & Technologies

- **GNS3** – Network simulation and topology design.
- **Cisco IOS** – Router configuration and routing.
- **OSPFv2** – Dynamic routing protocol.
- **Ubuntu Linux** – Network management and troubleshooting.
- **SSH / PuTTY** – Secure remote router access.
- **Wireshark** – Network traffic analysis.
- **TCP/IP** – Network communication and addressing.

##  Key Learning Outcomes

Through this project, I gained practical experience in:

- Designing and implementing multi-area enterprise routing topologies.
- Understanding OSPF neighbor formation and route selection.
- Working with DR/BDR elections in broadcast networks.
- Understanding network redundancy and dynamic routing convergence.
- Managing network devices remotely using SSH.
- Using Linux tools for network troubleshooting and monitoring.
- Analyzing network traffic using Wireshark.

##  Project Collaboration

**Team Members:**
- Adam Shaker
- Ahmed Hassan

---

**Academic Project – Computer Networks | 2026**

