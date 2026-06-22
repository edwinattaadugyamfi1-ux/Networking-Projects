# Networking-Projects
Networking &amp; Infrastructure Analyst | Cisco CCNA Candidate. Building secure, zero-trust enterprise network architectures 
# Cady Inc. – Finance Division Network Design
### Phase 1: Enterprise Network Infrastructure & Secure Segmentation

This repository contains the complete Cisco Packet Tracer configuration file (`.pkt`) and architecture design documentation for the hardened network infrastructure built for Cady Inc.'s Finance Division.

## 📋 Project Overview
Designed a highly secure, segmented network layer supporting 85 operations endpoints, dedicated database servers, and print peripherals. The architecture enforces structural departmental isolation, mitigation of lateral movement threats, and resilient spanning-tree configurations.

## 🛠️ Security & Architecture Highlights
- **Zero-Trust Logic:** Logical VLAN microsegmentation boundaries coupled with Layer 3 Extended Access Control Lists (ACLs) to block lateral inter-VLAN cross-talk.
- **Strict Management Boundaries:** Implementation of an isolated Management VLAN 99. Remote shell infrastructure (SSH v2) is explicitly restricted to designated executive management nodes via VTY line standard ACL maps.
- **Layer 2 Hardening:** 100% switchport coverage utilizing Sticky MAC port security rules to prevent physical interface spoofing.
- **Topology Resilience:** Global active enforcement of Rapid-PVST+, BPDU Guard, and Root Guard across all user access ports to completely eliminate bridge loops and spanning-tree manipulation.
- **Rogue Mitigation:** Active deployment of DHCP Snooping rules to enforce trusted interface pathways.

## 🧮 Subnet Allocation Layout

| VLAN ID | VLAN Name | Operational Intent | Subnet Mask | Maximum Hosts |
| :--- | :--- | :--- | :--- | :--- |
| **10** | FINANCE_USERS | Corporate Staff Units | /24 (255.255.255.0) | 254 |
| **20** | FINANCE_SERVERS | Database Infrastructure | /28 (255.255.255.240)| 14 |
| **30** | FINANCE_PRINTERS | Departmental Printers | /28 (255.255.255.240)| 14 |
| **99** | MANAGEMENT | Admin Control Access | /28 (255.255.255.240)| 14 |

## 📂 Repository Contents
- `cady_finance_design.pkt` - The primary production lab simulation file for Cisco Packet Tracer.
- `/images` - Screenshots detailing both the logical topology layout and the physical server rack assignments.

## 🚀 How to Run the Project
1. Clone this repository locally.
2. Ensure you have **Cisco Packet Tracer** installed.
3. Open the `.pkt` file to review live interface configurations, access lists, and routing schemes.
