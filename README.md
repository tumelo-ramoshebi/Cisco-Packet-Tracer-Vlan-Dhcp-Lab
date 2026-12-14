# Cisco Packet Tracer: VLAN Segmentation, Inter-VLAN Routing & DHCP Lab

## Project Overview
This project demonstrates the design, configuration, and verification of a segmented local area network (LAN) using **Cisco Packet Tracer**. The lab separates departmental traffic using Virtual LANs (VLANs), enables cross-subnet communication via a Router-on-a-Stick architecture, and automates IP address distribution through a central DHCP server.

### Core Network+ Skills Demonstrated
* **Network Segmentation:** Created and assigned dedicated VLANs (`VLAN 10` and `VLAN 20`) on a Layer 2 switch to isolate broadcast domains.
* **IEEE 802.1Q Trunking:** Configured a trunk link between the switch and router to carry tagged traffic across multiple VLANs.
* **Inter-VLAN Routing:** Configured router sub-interfaces (`dot1Q` encapsulation) to route packets between separate subnets.
* **Dynamic IP Management (DHCP):** Configured DHCP address pools with excluded gateway addresses to automate endpoint IP assignment.

---

## Network Topology
![Network Topology](screenshots/01-network-topology.png)

---

## IP Addressing & VLAN Plan

| VLAN ID | Department | Subnet / CIDR | Default Gateway | IP Assignment |
| :--- | :--- | :--- | :--- | :--- |
| **VLAN 10** | IT Department | `192.168.10.0/24` | `192.168.10.1` | Dynamic (DHCP) |
| **VLAN 20** | Marketing Department | `192.168.20.0/24` | `192.168.20.1` | Dynamic (DHCP) |

*(Note: Update the subnet column above if you used different private IP blocks in your lab.)*

---

## Key Configuration Summary

### Switch (`S1`)
* Created **VLAN 10 (IT)** and **VLAN 20 (Marketing)** and assigned host access ports using `switchport mode access`.
* Configured the uplink port to the router as a trunk (`switchport mode trunk`).

### Router (`R1`)
* Enabled the physical uplink interface (`no shutdown`) and created logical sub-interfaces (`Fa0/0.10` and `Fa0/0.20`) with `encapsulation dot1Q`.
* Configured dedicated DHCP pools for each VLAN and excluded the default gateway IP addresses (`ip dhcp excluded-address`) to prevent IP conflicts.

---

## Verification & Testing

### 1. VLAN & Trunk Verification
Confirmed active VLAN port assignments and 802.1Q trunk status on the switch via CLI (`show vlan brief`).
![VLAN Verification](screenshots/02-vlan-trunk-verification.png)

### 2. Automated DHCP Address Allocation
Verified that client workstations across both VLANs successfully lease valid IPv4 addresses, subnet masks, and default gateways from their respective DHCP pools.
![DHCP IP Assignment](screenshots/03-dhcp-ip-assignment.png)

### 3. End-to-End Inter-VLAN Connectivity
Verified successful ICMP reachability (`ping`) between workstations in **VLAN 10** and **VLAN 20** across the router sub-interfaces.
![Inter-VLAN Ping Test](screenshots/04-inter-vlan-ping-test.png)

---

## How to Run This Lab
1. Install **Cisco Packet Tracer** (version 8.0 or newer).
2. Download `vlan-intervlan-dhcp-lab.pkt` from this repository and open it.
3. Click **Fast Forward Time** (`Alt + D`) twice to allow Spanning Tree Protocol (STP) and DHCP leases to converge, then test connectivity between endpoints.
