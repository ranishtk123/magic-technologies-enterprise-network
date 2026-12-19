# Magic Technologies – Enterprise Network Design

## Project Overview

This project demonstrates the design and implementation of a secure, scalable enterprise network using Cisco Packet Tracer.

The network connects the company's headquarters with two branch offices and provides inter-VLAN communication, dynamic routing, network redundancy, centralized DHCP services, internet connectivity, and multiple network security features.

The project was developed as a practical networking lab to demonstrate enterprise networking concepts and hands-on Cisco configuration skills.

## Network Architecture

- Headquarters with redundant multilayer switches.
- Four departmental VLANs.
- Four access switches.
- Two branch office networks.
- Centralized DHCP server.
- ISP connectivity and simulated internet access.
- ## Network Topology

![Enterprise Network Topology](enterprise-topology.png)


## Technologies and Features

### Switching
- VLAN configuration
- Inter-VLAN routing
- IEEE 802.1Q trunking
- EtherChannel using LACP
- Rapid-PVST spanning tree

### Routing and Redundancy
- OSPF dynamic routing
- Static routing
- HSRP gateway redundancy
- Default route configuration

### Network Services
- DHCP server and DHCP relay
- NAT/PAT for internet connectivity
- 
## Network Verification and Testing

The following tests were performed successfully in Cisco Packet Tracer:

| Test | Result |
|---|---|
| Inter-VLAN connectivity | Passed |
| HQ to Branch 1 connectivity | Passed |
| HQ to Branch 2 connectivity | Passed |
| OSPF neighbor adjacency | FULL |
| HSRP gateway redundancy | Verified |
| EtherChannel using LACP | Verified |
| DHCP address allocation | Passed |
| NAT/PAT internet connectivity | Passed |
| Extended ACL traffic filtering | Verified |
| DHCP Snooping | Verified |
| Dynamic ARP Inspection | Verified |
| Switch Port Security | Verified |


### Network Security
- Extended Access Control Lists (ACLs)
- DHCP Snooping
- Dynamic ARP Inspection (DAI)
- Switch Port Security

## VLAN and IP Addressing

| VLAN | Department | Network | Gateway |
|---|---|---|---|
| 10 | HR and Admin | 192.168.10.0/24 | 192.168.10.1 |
| 20 | Finance | 192.168.20.0/24 | 192.168.20.1 |
| 30 | IT and Server | 192.168.30.0/24 | 192.168.30.1 |
| 40 | Sales | 192.168.40.0/24 | 192.168.40.1 |

## Branch Networks

- Branch 1: 192.168.50.0/24
- Branch 2: 192.168.60.0/24

## Verification and Testing

The following connectivity and configuration tests were performed:

- Inter-VLAN connectivity.
- HQ-to-branch communication.
- Branch-to-branch communication.
- HSRP redundancy verification.
- EtherChannel verification.
- DHCP address allocation.
- NAT/PAT internet connectivity.
- ACL traffic filtering.
- DHCP Snooping and DAI verification.
- Port Security verification.

## Tools Used

- Cisco Packet Tracer
- Cisco IOS CLI
- GitHub

## Project Objective

To gain practical experience in designing, configuring, securing, and troubleshooting an enterprise network using Cisco networking technologies.

**Project Status:** Implementation and major verification completed. Documentation and portfolio preparation in progress.


## Skills Demonstrated

- Cisco IOS command-line configuration
- Enterprise network design
- VLAN and subnetting
- Inter-VLAN routing
- OSPF dynamic routing
- HSRP gateway redundancy
- EtherChannel and STP
- DHCP and NAT/PAT
- Network access control using ACLs
- DHCP Snooping and Dynamic ARP Inspection
- Switch Port Security
- Network troubleshooting and verification


## Conclusion

This project provided hands-on experience in designing, implementing, securing, and troubleshooting an enterprise network using Cisco Packet Tracer.

It strengthened my practical understanding of enterprise switching, routing, network redundancy, network services, and security technologies.

I will continue expanding this project as I develop my skills in enterprise networking.
