# Multi-Building-Network-Design-Using-Cisco-Packet-Tracer
# Design and Implementation with Documentation


### Repository Contents (File & Directory)
README.md - Project overview, implementation summary and results 
Campus-Network.pkt - Completed Cisco Packet Tracer simulation 
Documentation - Network design, IP addressing, testing and troubleshooting documentation 
Screenshots - Supporting evidence of network design, configuration and testing 
Resources - Cisco CLI command 'cheat-sheet' developed during the project

*The CLI cheat sheet was created as a personal learning resource to consolidate configuration and verification commands for future networking projects.*

### Contents
1) Project Overview
2) Business Scenario
3) Project Objectives
4) Tools and Technologies
5) Network Design
6) IPv4 Addressing and Subnetting
7) Technical Implementation
8) Testing and Validation
9) Troubleshooting
10) Project Limitations and Future Developments
11) Running the Simulation
12) Skills Developed
13) Conclusion


## 1. Project Overview

This project demonstrates the design, configuration, testing and troubleshooting of a multi-building educational network using Cisco Packet Tracer.
The simulation is based on a fictional educational organisation requiring reliable network connectivity across three buildings. The project covers physical infrastructure analysis, logical network design, IPv4 addressing, subnetting, router and switch configuration, static routing, DHCP and network troubleshooting.
The completed simulation provides a foundation for future network expansion and the integration of server infrastructure, cloud services and security technologies.


## 2. Business Scenario

**Client:** Academy of Colourful Excellence (A.C.E)
The Academy of Colourful Excellence is a fictional educational organisation operating from a single campus consisting of three buildings, each containing two floors and dedicated areas for networking equipment. The academy currently relies on disconnected or inconsistently configured network equipment, making it difficult for staff to share resources, manage student devices and troubleshoot connectivity issues. Management has approved a network infrastructure project to establish a reliable campus network that supports the organisation's current operational requirements and future expansion. ACE has commissioned a private consulting company to produce physical infrastructure drawings of the campus. The network engineer is responsible for interpreting these drawings and developing a functional logical network.
Additionally, the academy also plans to expand its online learning services, with future developments potentially including locally hosted servers, virtual machines, containerised applications, cloud services and centralised security monitoring.

### Building Requirements
- Main Building:
Function: Administration, reception, management and central IT infrastructure.
Network Requirements: Central network connection, administrative workstations and capacity for future servers.
- East Building
Function: Teaching classrooms, tutoring offices and student workstations.
Network Requirements: Dedicated subnet and inter-building connectivity.
- West Building:
Function: Digital learning facilities, computer laboratories and online teaching staff.
Network Requirements: Dedicated subnet and connectivity to the wider campus network.


## 3. Project Objectives

- Interpret physical infrastructure drawings and identify suitable network equipment locations.
- Develop a logical network topology representing the three buildings.
- Plan and implement IPv4 addressing and subnet allocation.
- Configure Cisco routers, switches and end devices.
- Establish inter-building connectivity using static routing.
- Implement DHCP for automatic IP address allocation.
- Verify local and remote network connectivity.
- Identify, investigate and resolve network configuration faults.
- Produce technical documentation to support future maintenance and expansion.


## 4. Tools and Technologies

Cisco Packet Tracer |   Network design and simulation 
Cisco IOS CLI |   Network device configuration and diagnostics 
Cisco 2911 Routers |   Inter-building routing and DHCP services 
Cisco 2960 Switches |   Local area network connectivity 
IPv4 and Subnetting |   Network addressing and allocation 
Static Routing |   Communication between separate networks 
DHCP |   Automatic IP address allocation 
ICMP |   Network connectivity testing 
ARP |   IP-to-MAC address resolution and diagnostics 
Traceroute |   Routing path verification 
GitHub |   Project documentation and version control


## 5. Network Design

### Physical Infrastructure
The physical network design consists of three two-storey buildings connected through a central campus infrastructure.
The Main Distribution Frame (MDF) is located within the Main Building, with Intermediate Distribution Frames (IDFs) distributed across the campus.
Equipment placement was evaluated against the following considerations:

- Physical security and accessibility.
- Proximity to backbone and vertical cabling.
- Availability of electrical outlets.
- Environmental risks.
- Installation and maintenance costs.
- Capacity for future network expansion.

A hierarchical tree topology was selected for the proposed physical infrastructure due to its scalability, reduced cabling requirements and relative ease of maintenance.

### Logical Topology
The Packet Tracer simulation provides a simplified logical representation of the physical infrastructure rather than reproducing every individual IDF.
The simulated network consists of:

- 3 Cisco 2911 routers.
- 3 Cisco 2960 switches.
- 6 representative end devices.
- 3 building LANs.
- 3 point-to-point inter-router connections.

Each building contains a router, a switch and two representative workstations. An additional direct connection between the East and West routers creates a fully interconnected three-router backbone, allowing traffic to travel directly between these buildings without passing through the Main Router. The additional connection also provides the physical foundation for future routing redundancy.


## 6. IPv4 Addressing and Subnetting

Each building was assigned a separate /24 subnet, while /30 subnets were allocated to point-to-point router connections to reduce unnecessary address consumption.

### Building LANs
Building | Network Address | Subnet Mask   | Default Gateway 
Main     | 192.168.10.0/24 | 255.255.255.0 | 192.168.10.1 
East     | 192.168.20.0/24 | 255.255.255.0 | 192.168.20.1 
West     | 192.168.30.0/24 | 255.255.255.0 | 192.168.30.1 

### Inter-Router Networks
Connection  | Network Address | Interface Addresses 
Main – East | 10.0.0.0/30     | 10.0.0.1 – 10.0.0.2 
Main – West | 10.0.0.4/30     | 10.0.0.5 – 10.0.0.6 
East – West | 10.0.0.8/30     | 10.0.0.9 – 10.0.0.10 

Detailed device and interface addressing is available in the project documentation.


## 7. Technical Implementation

### Router and Switch Configuration
Cisco IOS CLI was used to configure router interfaces, assign IPv4 addresses and subnet masks, activate network interfaces and establish switch management connectivity. Each switch was assigned a management IP address and default gateway within its respective building subnet.

### Static Routing
Static routes were configured on all three routers to establish communication between the separate building LANs. Direct next-hop routes were selected to utilise all three inter-router connections, including the dedicated East–West connection. Routing tables and traceroute results were examined to verify the configured forwarding paths.

### DHCP Configuration
Each building's router was configured to provide DHCP services to its local LAN. Addresses ending in .1–.19 were excluded from DHCP allocation to reserve addresses for network infrastructure and statically configured devices.

Building | DHCP Allocation Range
Main     | 192.168.10.20 – 192.168.10.254 
East     | 192.168.20.20 – 192.168.20.254 
West     | 192.168.30.20 – 192.168.30.254 

One workstation in each building retained a static IP address, while the second workstation obtained its network configuration dynamically. This allowed connectivity to be tested between both statically and dynamically configured devices.


## 8. Testing and Validation

Network testing was conducted throughout the implementation to verify device configuration, address allocation and connectivity.
The following areas were tested:

- Router interface status and configuration.
- Local LAN connectivity.
- Inter-router connectivity.
- Static routing tables.
- DHCP address allocation and bindings.
- End-to-end communication between buildings.
- Routing paths using traceroute.

### Final End-to-End Connectivity Results

Src   | Destination   | Test Type              | Result 
MPC-1 | 192.168.10.20 | Local static > DHCP    | Pass 
MPC-1 | 192.168.20.10 | Remote static > static | Pass 
MPC-2 | 192.168.30.20 | Remote DHCP > DHCP     | Pass 
EPC-1 | 192.168.30.10 | Remote static > static | Pass 
EPC-2 | 192.168.10.20 | Remote DHCP > DHCP     | Pass 
WPC-1 | 192.168.20.20 | Remote static > DHCP   | Pass 
WPC-2 | 192.168.10.10 | Remote DHCP > static   | Pass 
WPC-2 | 192.168.30.10 | Local DHCP > static    | Pass 

**Final connectivity test result: 8/8 successful tests.**
Traceroute testing also confirmed that traffic between the East and West buildings utilised their direct inter-router connection.


## 9. Troubleshooting

Several configuration faults were encountered and resolved during the implementation. Troubleshooting involved examining interface configurations, VLAN membership, ARP caches, MAC address tables and routing tables. Connectivity was retested following configuration corrections.

1) Incorrect interface configuration:
Cause: Switch management configuration was mistakenly applied to the East Router.
Fix: Removed the unintended configuration and restored the correct interface settings.
2) East Building gateway connectivity failure:
Cause: Router LAN interface was configured with a /30 subnet mask instead of /24.
Fix: Identified the subnet mismatch through interface diagnostics and corrected the subnet mask.
3) Unintended static routing entry:
Cause: Two equal-cost static routes were configured for the same destination on the West Router.
Fix: Removed the unintended route and verified the routing table.

Detailed investigations and supporting screenshots are available in the testing and troubleshooting documentation.


## 10. Project Limitations and Future Developments

The current implementation focuses on foundational network infrastructure, routing, addressing and connectivity. Although the original scenario identifies additional security and infrastructure requirements, these are outside the scope of the completed simulation. These developments could extend the existing ACE network scenario into a wider enterprise infrastructure environment supporting the academy's online learning services. 
Potential future developments include:

### Network Infrastructure and Security
- VLAN segmentation for staff, students and administration.
- Inter-VLAN routing.
- Access Control Lists (ACLs).
- Dynamic routing using OSPF.
- Automatic routing failover and redundancy testing.
- Wireless network infrastructure.
- Internal DNS services.

### Server and Cloud Infrastructure
- Virtualised server infrastructure.
- Windows Server and Active Directory Domain Services.
- Centralised identity and access management.
- Containerised applications.
- Cloud and hybrid infrastructure.
- Centralised logging and security monitoring.

*To be potentially developed further in future projects*


## 11. Steps to Running the Simulation

1. Download the `Campus-Network.pkt` file from this repository.
2. Open the file using Cisco Packet Tracer.
3. Review the logical network topology.
4. Inspect router and switch configurations using the Cisco IOS CLI.
5. Verify DHCP allocation on dynamically configured workstations.
6. Perform ping and traceroute tests to verify inter-building connectivity.


## 12. Skills Developed

- Physical and logical network design.
- IPv4 addressing and subnetting.
- Cisco IOS router and switch configuration.
- Static routing and DHCP implementation.
- Network diagnostics and troubleshooting.


## 13. Conclusion

The project successfully established a functional simulated network connecting three buildings within the Academy of Colourful Excellence campus. The implementation demonstrated communication between separate LANs, automatic IP address allocation and successful end-to-end connectivity between statically and dynamically configured workstations. The completed network provides a foundation for future infrastructure, server and security projects.

*This project was developed as a practical networking portfolio exercise using a fictional educational organisation. The network is simulated using Cisco Packet Tracer and does not represent a live production environment.*
