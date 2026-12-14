
# Site-to-Site IPsec VPN | Palo Alto Networks

## Project Overview

This project was developed as part of a collaborative team effort during our cybersecurity training.

The objective was to design and implement a secure Site-to-Site IPsec VPN using Palo Alto Networks firewalls, connecting two simulated networks representing Saudi Arabia and London.

The project focused on secure network communication, firewall configuration, VPN technologies, routing, and troubleshooting.

## Technologies & Tools

- Palo Alto Networks Firewalls (PAN-OS)
- GNS3
- VMware Workstation
- IKE / IPsec VPN
- Static Routing
- Security Policies
- ICMP (Ping)

## Network Architecture

The virtual lab consists of two simulated sites, each with a Palo Alto firewall and a local network.

A transit router provides WAN connectivity between the firewalls, while an IPsec VPN tunnel secures communication between the two LANs.

### Network Topology

![Network Topology](images/network-topology.png)

## Implementation

### 1. Network Setup
- Designed the network topology using GNS3.
- Deployed two Palo Alto virtual firewalls using VMware Workstation.
- Configured LAN and WAN interfaces.
- Assigned interfaces to appropriate Security Zones.

### 2. VPN Configuration
- Configured IKE Gateway settings.
- Implemented IKE and IPsec cryptographic profiles.
- Created IPsec VPN tunnels between the two sites.
- Configured tunnel interfaces on both firewalls.

### 3. Routing Configuration
- Configured Static Routing on both firewalls.
- Directed traffic for remote networks through the VPN tunnel.
- Verified routing configurations on both sites.

### 4. Security Policies
Configured firewall security policies to control communication between the sites.

**LAN-VPN-Traffic**
- Allows permitted traffic between LAN and VPN security zones.

**IKE-WAN**
- Allows the required IKE/IPsec communication between VPN peers.

**Default Security Rules**
- Control traffic that does not match an explicitly configured rule.

## Testing & Results

Connectivity tests were conducted using ICMP (Ping) to verify communication between both simulated networks.

Initial Ping requests experienced timeouts, but subsequent tests successfully established communication in both directions.

### London to Saudi Arabia

![London to Saudi Arabia](images/london-to-saudi.png)

### Saudi Arabia to London

![Saudi Arabia to London](images/saudi-to-london.png)

### Final Result

**Both connectivity tests passed.**

Successfully established bidirectional connectivity between the two simulated networks through the configured Site-to-Site IPsec VPN.

## Challenges & Lessons Learned

During testing, initial connectivity issues required troubleshooting and verification of the VPN configuration.

This project demonstrated that establishing a successful VPN connection requires more than encryption alone.

Proper routing, firewall security policies, network interfaces, and compatible IKE/IPsec configurations must work together.

The experience strengthened our practical understanding of network security, firewall administration, and troubleshooting.

## Technical Documentation

The complete technical report includes:

- Network topology and architecture
- Firewall interface configurations
- IKE and IPsec configuration
- Routing and security policies
- Connectivity testing and results
- Troubleshooting and recommendations

[View Full Technical Report](Site-to-Site-IPsec-VPN.pdf)

### Documentation Note

The network topology summary in the original report contains an IP addressing inconsistency.

The final validated LAN networks are:

- Saudi Arabia: 192.168.20.0/24
- London: 192.168.30.0/24

These addresses are consistent with the documented firewall configurations and connectivity tests.

## Project Team

- Rasil Ahmed Alharbi
- Asaeyl Mamun Wali
- Alhnouf Yasser Almatrafi
- Renad Ghassan Baqbaq
- Esraa Sultan Alsaedi

## Acknowledgments

Special thanks to Eng. Mohamed Mostafa for his valuable guidance and support throughout the project.

---

**Note:** This project was implemented in a virtual lab environment for educational and practical training purposes.

