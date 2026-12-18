# 002 – Second Data Subnet

**Project status:** Completed  
**Environment:** Cisco Packet Tracer  
**Project type:** VLAN and subnet expansion

## 1. Project Overview

This guided NGT Academy lab expands an existing enterprise network by adding a second data subnet for a new workstation (User C). The implementation creates VLAN 220 on two Cisco switches, assigns an access port to the new VLAN, and configures a router subinterface and DHCP pool. Existing routing, NAT/PAT, and firewall inspection services are used to provide and verify simulated external connectivity.

## 2. Objectives and Technologies

- Create VLAN 220 (DATA220) on FSNA-SW1 and FSNA-SW2.
- Connect User C to FSNA-SW2 Fa0/3 and assign it to the new data VLAN.
- Configure router-on-a-stick using IEEE 802.1Q encapsulation.
- Configure DHCP addressing, the default gateway, and DNS for the new subnet.
- Verify VLAN forwarding, DHCP, ICMP, web connectivity, NAT/PAT, and firewall inspection.

Tools and technologies: Cisco Packet Tracer, Cisco IOS, Catalyst 3560 and 2960 switches, Cisco 2911 router, VLANs, 802.1Q, EtherChannel, DHCP, NAT/PAT, CBAC firewall inspection, Windows PowerShell, and Git.

## 3. Initial Network Topology

The original network contains management, voice, and data VLANs. VLAN 220 is absent, and Fa0/3 on FSNA-SW2 is assigned to data VLAN 200.

![Initial network topology](diagrams/01-initial-topology.png)

| VLAN | Purpose | Subnet |
|---|---|---|
| 100 | Management | 192.168.100.0/24 |
| 150 | Voice | 192.168.150.0/24 |
| 200 | Data | 192.168.200.0/24 |

Baseline evidence: [SW1 VLAN table](screenshots/FSNA-SW1-pre-vlan-verification.png) · [SW2 VLAN table](screenshots/FSNA-SW2-pre-vlan-verification.png).

## 4. Implementation

### VLAN and access port configuration

VLAN 220 was created on both switches and named DATA220.

```cisco
vlan 220
 name DATA220
```

On FSNA-SW2, Fa0/3 was reassigned from data VLAN 200 to VLAN 220 and explicitly set to access mode. The existing PortFast and voice VLAN 150 settings were retained.

```cisco
interface FastEthernet0/3
 switchport mode access
 switchport access vlan 220
 spanning-tree portfast
```

User C was connected to Fa0/3 and configured to obtain an IP address through DHCP.

### Router subinterface

The existing router-on-a-stick configuration was extended to support VLAN 220. The new subinterface provides the default gateway and identifies traffic from the subnet as eligible for inside NAT.

```cisco
interface GigabitEthernet0/0.220
 encapsulation dot1Q 220
 ip address 192.168.220.1 255.255.255.0
 ip nat inside
```

### DHCP configuration

```cisco
ip dhcp excluded-address 192.168.220.1 192.168.220.50
ip dhcp excluded-address 192.168.220.100 192.168.220.254
ip dhcp pool DATA220
 network 192.168.220.0 255.255.255.0
 default-router 192.168.220.1
 dns-server 8.8.8.8
```

| Parameter | Configured value |
|---|---|
| VLAN ID and name | 220 / DATA220 |
| Network | 192.168.220.0/24 |
| Subnet mask | 255.255.255.0 |
| Default gateway | 192.168.220.1 |
| Broadcast address | 192.168.220.255 |
| DHCP exclusions | 192.168.220.1–50 and 192.168.220.100–254 |
| Available DHCP range | 192.168.220.51–192.168.220.99 |
| Available DHCP addresses | 49 |
| DNS server | 8.8.8.8 |
| User C assigned address | 192.168.220.51 |

The final configuration contains an additional DHCP exclusion beyond the guided lab's initial exclusion, limiting the available range to 49 addresses.

The existing NAT access list permits 192.168.0.0/16, which already includes the new subnet. No modification to that access list was required.

## 5. Configuration Backups and Change Analysis

Original and final running configurations were compared using Git to identify the changes on each device.

| Device | Original | Final | Comparison |
|---|---|---|---|
| FSNA-SW1 | [Original](configurations/FSNA-SW1-original-config.txt) | [Final](configurations/FSNA-SW1-final-config.txt) | [Diff](configurations/FSNA-SW1-config-diff.txt) |
| FSNA-SW2 | [Original](configurations/FSNA-SW2-original-config.txt) | [Final](configurations/FSNA-SW2-final-config.txt) | [Diff](configurations/FSNA-SW2-config-diff.txt) |
| FSNA-RTR | [Original](configurations/FSNA-RTR-original-config.txt) | [Final](configurations/FSNA-RTR-final-config.txt) | [Diff](configurations/FSNA-RTR-config-diff.txt) |

- **SW1:** No differences in the saved running configuration; VLAN creation was verified separately using the VLAN database output.
- **SW2:** Fa0/3 changed from access VLAN 200 to 220 and access mode was explicitly configured.
- **Router:** Added the VLAN 220 subinterface, DHCP pool, and DHCP exclusions.

The switch VLAN names were subsequently corrected to DATA220 and verified with updated screenshots. VLAN database changes may not appear in the running-configuration comparison.

## 6. Post-Implementation Verification

| Device / test | Command or action | Observed result | Evidence |
|---|---|---|---|
| FSNA-SW1 VLAN | `show vlan brief` | DATA220 active | [Screenshot](screenshots/FSNA-SW1-post-vlan-verification.png) |
| FSNA-SW2 VLAN | `show vlan brief` | DATA220 active; Fa0/3 assigned | [Screenshot](screenshots/FSNA-SW2-post-vlan-verification.png) |
| FSNA-SW2 trunk | `show interfaces trunk` | Po1 trunking with VLAN 220 active and forwarding | [Screenshot](screenshots/trunk-verification.png) |
| Router subinterface | `show ip interface brief` | G0/0.220 up/up, 192.168.220.1 | [Screenshot](screenshots/subinterface-verification.png) |
| DHCP | `show ip dhcp binding` | Automatic assignment of 192.168.220.51 | [Screenshot](screenshots/dhcp-verification.png) |
| ICMP connectivity | `ping 8.8.8.8` | Repeat test: 4/4 replies, 0% loss | [Screenshot](screenshots/ping-verification.png) |
| Web connectivity | Browse to www.google.com | Simulated webpage loaded | [Screenshot](screenshots/web-connectivity-verification.png) |
| NAT/PAT | `show ip nat translations` | User C's private IP translated for UDP DNS and TCP HTTP traffic | [Screenshot](screenshots/nat-verification.png) |
| Firewall inspection | `show ip inspect sessions` | Established HTTP and UDP DNS sessions observed | [Screenshot](screenshots/firewall-verification.png) |

The initial ping returned two replies and two timeouts (50% loss). The repeat test returned all four replies. Initial address resolution is a possible explanation, but the cause was not independently verified.

All external connectivity tests took place within the Packet Tracer simulation.

## 7. Final Network Topology

The new data subnet is operational. User C connects through FSNA-SW2 and the existing trunk infrastructure to its default gateway on FSNA-RTR.

![Final verified network topology](diagrams/02-final-topology.png)

Editable diagrams: [Initial topology](diagrams/01-initial-topology.drawio) · [Final topology](diagrams/02-final-topology.drawio).

## 8. Lessons Learned

- VLAN creation and access-port assignment are separate from Layer 3 subnet configuration.
- A router subinterface can provide a default gateway for a new VLAN without replacing the existing physical router connection.
- DHCP exclusions determine the actual pool of available addresses.
- Trunk forwarding, DHCP bindings, and end-to-end traffic tests provide complementary evidence.
- Configuration comparisons should be supplemented with operational verification, especially for VLAN database settings.

## 9. References

- NGT Academy – FSNA Advanced Skills: Second Data Subnet
- Cisco Packet Tracer and Cisco IOS

The diagrams were recreated for portfolio documentation based on the guided lab environment.
