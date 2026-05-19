# PulseNet Enterprise Network Infrastructure

## Project Overview

PulseNet Enterprise is a highly available and fault-tolerant enterprise network designed and simulated using Cisco Packet Tracer. The project follows the Three-Tier Hierarchical Network Model, consisting of Core, Distribution, and Access layers to ensure scalability, redundancy, and efficient traffic management across the organization.

The infrastructure was built to eliminate single points of failure while maintaining secure communication boundaries between departments. Both Layer 2 and Layer 3 redundancy mechanisms were implemented to provide a stable, secure, and enterprise-grade networking environment.

---

# Architecture & Topology

The network topology was designed according to the following enterprise standards:

### Redundancy Design

* Dual edge routers connected to a redundant multilayer distribution switching environment.
* Redundant interconnections between core and distribution devices to maximize uptime.

### Multi-Homed WAN Connectivity

* The enterprise network connects to two separate Internet Service Providers (ISPs) for improved resilience and failover support.

### Wireless Infrastructure

* Each department operates its own wireless network segment inside its corresponding VLAN for better isolation and security.

### Routing Protocol

* Internal routing is dynamically managed using Single-Area OSPFv2 (Area 0).
* Core routers and multilayer switches automatically advertise and learn internal routes across the organization.

---

# IP Addressing & VLAN Segmentation

The internal enterprise network uses the private address range **172.16.1.0/24** with Variable Length Subnet Masking (VLSM) to optimize address utilization and reduce broadcast traffic.

Public WAN addressing is assigned from the **195.136.17.0/30** network block.

| Department / Domain | VLAN ID | Network Address | Default Gateway | Address Assignment |
| ------------------- | ------- | --------------- | --------------- | ------------------ |
| Sales & Marketing   | VLAN 10 | 172.16.1.0/25   | 172.16.1.1      | DHCP               |
| HR & Logistics      | VLAN 20 | 172.16.1.128/25 | 172.16.1.129    | DHCP               |
| Finance & Accounts  | VLAN 30 | 172.16.2.0/25   | 172.16.2.1      | DHCP               |
| Administration      | VLAN 40 | 172.16.2.128/25 | 172.16.2.129    | DHCP               |
| ICT Operations      | VLAN 50 | 172.16.3.0/25   | 172.16.3.1      | DHCP               |
| Server Room         | VLAN 60 | 172.16.3.128/26 | 172.16.3.129    | Static             |
| Management / Native | VLAN 99 | 172.16.3.192/29 | 172.16.3.193    | Static             |

---

# Security Implementations

## Perimeter Security & ACLs

* Standard and Extended Access Control Lists (ACLs) were configured to protect sensitive departments and regulate traffic flow between network segments.

## NAT & PAT

* Edge routers implement NAT Overload (PAT) to translate private RFC1918 addresses into valid public IP addresses through WAN serial interfaces.

## Layer 2 Security

### VLAN Trunking

* Inter-switch links operate using IEEE 802.1Q trunking.
* Native VLAN consistency was enforced using VLAN 99 to prevent STP PVID mismatch errors.

### Port Security

* High-security access ports, especially within the Finance department, use Sticky MAC Addressing.
* Unauthorized MAC address changes automatically place the port into an err-disabled shutdown state.

---

# Device Hardening & Security Baseline

The following hardening procedures were applied across all network devices:

* Structured hostnames based on device hierarchy and function.
* Encrypted console and privileged EXEC passwords.
* Secure enable secret configuration.
* MOTD warning banners deployed on all devices.
* DNS lookup disabled using:

  ```bash
  no ip domain-lookup
  ```
* Remote management restricted to encrypted SSH access only.
* Telnet access disabled across all VTY lines.

---

# Network Services

## Centralized DHCP Services

A centralized DHCP server located inside the Server Room VLAN (VLAN 60) distributes:

* IP addresses
* Subnet masks
* Default gateways
* Network parameters

DHCP relay forwarding is implemented using:

```bash
ip helper-address
```

on Layer 3 interfaces to forward DHCP broadcasts toward the server.

---

# Verification & Testing

The following tests were completed successfully to validate network stability and functionality:

## End-to-End Connectivity

* Successful ICMP ping tests between departmental devices and external gateways.

## Secure Remote Access

* SSH connectivity verified between administrative hosts and core infrastructure devices.

## VLAN & STP Stability

* Native VLAN mismatches resolved across trunk links.
* Stable Spanning Tree forwarding states achieved throughout the network.

## DHCP Validation

* Devices across all VLANs successfully obtained:

  * Dynamic IP addresses
  * Default gateways
  * Proper subnet configurations

---

# Key Technologies Used

* VLAN Segmentation
* Inter-VLAN Routing
* OSPFv2
* NAT/PAT
* DHCP Relay
* SSH
* ACLs
* Port Security
* STP
* EtherChannel
* Redundant WAN Architecture
* Wireless VLAN Integration

---

# Project Goals Achieved

✅ High Availability
✅ Fault Tolerance
✅ Secure Segmentation
✅ Dynamic Routing
✅ Enterprise Scalability
✅ Centralized Network Services
✅ Secure Remote Administration
✅ Layer 2 & Layer 3 Redundancy
