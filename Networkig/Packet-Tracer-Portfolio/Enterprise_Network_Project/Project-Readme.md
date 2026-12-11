# NexaTech Solutions – Three-Branch Enterprise Network

## Project Overview

Designed, configured and tested a simulated enterprise network for **NexaTech Solutions**, a fictional company operating across three locations: Johannesburg (Head Office), Cape Town and Durban.

The project demonstrates practical networking and network administration skills using Cisco Packet Tracer. It simulates a multi-branch business environment with departmental network segmentation, centralised DNS, dynamic routing, secure remote router management, network access controls and outbound connectivity.

The project was completed as part of my independent practical IT and networking training to develop hands-on skills relevant to IT Support, Helpdesk and Junior Network Support roles.

## Project Objectives

- Design a multi-branch enterprise network.
- Separate departments using VLANs.
- Configure inter-VLAN routing.
- Implement DHCP for automatic IP address allocation.
- Configure centralised DNS services.
- Establish communication between branches using OSPF.
- Configure NAT/PAT for simulated external connectivity.
- Restrict guest network access using ACLs.
- Secure router administration using SSH.
- Monitor network devices and troubleshoot connectivity issues.

## Network Topology

The simulated network consists of:

| Location | Router | Switch | Departments |
|---|---|---|---|
| Johannesburg HQ | HQ-R1 | HQ-SW1 | HR, Finance, IT, Guest |
| Cape Town | CPT-R1 | CT-SW1 | HR, Finance, IT, Guest |
| Durban | DBN-R1 | DBN-SW1 | HR, Finance, IT, Guest |
| ISP Network | ISP-R1 | — | Simulated external network |

Each branch connects to the ISP router through a WAN connection. The Johannesburg headquarters hosts the central DNS server.

## Technologies and Tools

- Cisco Packet Tracer
- Cisco 2911 Routers
- Cisco 2960 Switches
- VLANs and IEEE 802.1Q Trunking
- Router-on-a-Stick
- IPv4 Addressing and Subnetting
- DHCP
- DNS
- OSPF Dynamic Routing
- NAT/PAT (Port Address Translation)
- Extended Access Control Lists (ACLs)
- SSH Version 2
- Network Monitoring and Troubleshooting

## IP Addressing and VLAN Design

Each branch uses four departmental VLANs.

| Department | HQ VLAN | Cape Town VLAN | Durban VLAN |
|---|---|---|---|
| HR | VLAN 10 | VLAN 10 | VLAN 10 |
| Finance | VLAN 20 | VLAN 20 | VLAN 20 |
| IT | VLAN 30 | VLAN 30 | VLAN 30 |
| Guest | VLAN 40 | VLAN 40 | VLAN 40 |

### Headquarters – Johannesburg

| VLAN | Network | Default Gateway |
|---|---|---|
| HR | 192.168.10.0/24 | 192.168.10.1 |
| Finance | 192.168.20.0/24 | 192.168.20.1 |
| IT | 192.168.30.0/24 | 192.168.30.1 |
| Guest | 192.168.40.0/24 | 192.168.40.1 |

### Cape Town Branch

| VLAN | Network | Default Gateway |
|---|---|---|
| HR | 192.168.110.0/24 | 192.168.110.1 |
| Finance | 192.168.120.0/24 | 192.168.120.1 |
| IT | 192.168.130.0/24 | 192.168.130.1 |
| Guest | 192.168.140.0/24 | 192.168.140.1 |

### Durban Branch

| VLAN | Network | Default Gateway |
|---|---|---|
| HR | 192.168.210.0/24 | 192.168.210.1 |
| Finance | 192.168.220.0/24 | 192.168.220.1 |
| IT | 192.168.230.0/24 | 192.168.230.1 |
| Guest | 192.168.240.0/24 | 192.168.240.1 |

### WAN Addressing

| Connection | IP Address |
|---|---|
| ISP-R1 G0/0 | 10.0.0.1/30 |
| HQ-R1 G0/1 | 10.0.0.2/30 |
| ISP-R1 G0/1 | 10.0.0.5/30 |
| CPT-R1 G0/1 | 10.0.0.6/30 |
| ISP-R1 G0/2 | 10.0.0.9/30 |
| DBN-R1 G0/1 | 10.0.0.10/30 |

## Implementation

### 1. VLAN Configuration and Network Segmentation

Created four VLANs at each branch:

- VLAN 10 – HR
- VLAN 20 – Finance
- VLAN 30 – IT
- VLAN 40 – Guest

Assigned switch access ports to their respective departments and configured 802.1Q trunk links between switches and routers.

### 2. Inter-VLAN Routing

Configured router-on-a-stick using router subinterfaces to enable communication between authorised departmental networks.

### 3. DHCP Configuration

Configured DHCP pools on each branch router to automatically assign IP addresses to client devices.

Configured excluded address ranges to reserve infrastructure addresses and assigned the central DNS server address to DHCP clients.

### 4. Centralised DNS

Configured a central DNS server at Johannesburg headquarters.

- DNS Server: 192.168.30.10
- DNS Record: server.company.local
- DNS Address: 192.168.30.10

Verified DNS resolution from remote branch clients.

### 5. OSPF Dynamic Routing

Configured OSPF Process 1 across the WAN network.

Router IDs:

- HQ-R1: 1.1.1.1
- CPT-R1: 2.2.2.2
- DBN-R1: 3.3.3.3
- ISP-R1: 4.4.4.4

Verified OSPF neighbour relationships and confirmed that remote departmental networks were learned through dynamic routing.

### 6. NAT/PAT Configuration

Configured NAT overload on all three branch routers to translate private internal IP addresses into their respective WAN interface addresses.

Implemented NAT exemption ACLs to prevent inter-branch traffic from being translated while preserving outbound NAT/PAT for simulated external traffic.

Verified NAT translations on all three branch routers.

### 7. Guest Network Security

Configured extended ACLs on the guest VLAN interfaces to:

- Permit DHCP traffic.
- Permit DNS queries to the central DNS server.
- Permit access to the local guest gateway.
- Deny access to specified internal private network ranges.
- Permit other IP traffic according to the lab's ACL rules.

Tested guest network connectivity and confirmed that guest clients could not reach internal staff PCs.

### 8. Secure Remote Management Using SSH

Configured SSH Version 2 on HQ-R1, CPT-R1 and DBN-R1.

Implemented:

- Local administrator authentication.
- RSA 1024-bit keys.
- SSH Version 2.
- VTY line access restrictions.
- Management ACLs permitting SSH access only from each branch's IT VLAN.
- Five-minute idle session timeout.

Successfully tested SSH access from authorised IT workstations and verified that HR and Finance workstations were denied access.

**Note:** SSH provides secure remote device administration; it is not a site-to-site VPN.

### 9. Network Monitoring and Troubleshooting

Used Cisco IOS show commands to inspect network operation and troubleshoot connectivity.

Commands included:

```text
show ip interface brief
show interfaces gigabitEthernet 0/0
show ip route
show ip ospf neighbor
show ip protocols
show ip nat statistics
show ip nat translations
show access-lists
show ip dhcp binding
show users
show logging
show interfaces trunk
show vlan brief
```

Identified and corrected an issue where inter-branch traffic was incorrectly being translated by NAT.

Implemented NAT exemption rules and retested communication between branches.

## Testing and Verification Results

The following tests were successfully completed:

| Test | Result |
|---|---|
| DHCP address allocation across all branches | Passed |
| DNS resolution for server.company.local | Passed |
| Inter-VLAN routing | Passed |
| OSPF neighbour relationships | Passed |
| Remote branch network reachability | Passed |
| Guest VLAN isolation | Passed |
| SSH access from authorised IT workstations | Passed |
| SSH restrictions for non-IT workstations | Passed |
| Inter-branch HR connectivity tests | Passed |
| NAT/PAT translation at HQ | Passed |
| NAT/PAT translation at Cape Town | Passed |
| NAT/PAT translation at Durban | Passed |
| Simulated external connectivity from all branches | Passed |

### Inter-Branch Connectivity Evidence

The following HR workstation connectivity tests achieved 4/4 successful replies and 0% packet loss:

- Johannesburg to Cape Town.
- Cape Town to Johannesburg.
- Cape Town to Durban.
- Durban to Cape Town.
- Johannesburg to Durban.
- Durban to Johannesburg.

### NAT/PAT Verification

Verified that private client addresses were translated to branch WAN addresses:

| Branch | Inside Local | Inside Global |
|---|---|---|
| Johannesburg | 192.168.10.31 | 10.0.0.2 |
| Cape Town | 192.168.110.31 | 10.0.0.6 |
| Durban | 192.168.210.31 | 10.0.0.10 |

All three branches successfully reached the simulated external test destination `203.0.113.1`.

**Important:** The external connectivity test uses an ISP router loopback address inside Packet Tracer. It does not represent a connection to the real internet.

## Skills Demonstrated

Through this project, I developed practical experience in:

- Network device configuration and administration.
- VLAN creation and departmental network segmentation.
- Switch port configuration and trunking.
- Inter-VLAN routing.
- IPv4 addressing and subnetting.
- DHCP and DNS configuration.
- OSPF dynamic routing.
- NAT/PAT configuration and verification.
- Extended ACL configuration and network access restrictions.
- SSH remote administration.
- Network monitoring and troubleshooting.
- Connectivity testing using ping and other diagnostic commands.
- Technical documentation and problem-solving.

## Project Files and Evidence

The repository will contain:

- Cisco Packet Tracer project file (`.pkt`).
- Network topology screenshots.
- Router and switch configuration examples.
- IP addressing and VLAN tables.
- Connectivity testing screenshots.
- NAT/PAT verification screenshots.
- SSH verification screenshots.
- Network troubleshooting documentation.

## Project Status

**Completed and tested in Cisco Packet Tracer.**

This is an independent educational networking project created to demonstrate practical technical skills. It is a simulated environment and not a production enterprise deployment.

## Author

**Lebogang Mashinini**

Diploma in Information Communication and Technology

Interested in IT Support, Helpdesk Support, Network Support and Junior IT Technician opportunities.


