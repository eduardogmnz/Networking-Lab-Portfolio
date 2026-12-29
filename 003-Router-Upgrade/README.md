# 003 – Cisco Router Infrastructure Upgrade

**Project status:** Completed  
**Environment:** Cisco Packet Tracer  
**Project type:** Router hardware migration and service validation

## 1. Project Overview

This guided NGT Academy lab replaces an existing Cisco 2901 Integrated Services Router (ISR) with a Cisco 2911. The objective is to migrate the existing Cisco IOS configuration, prepare the replacement router to support the required security and voice features, and verify the operation of existing network services after the cutover.

The original router was retained in the workspace as a disconnected rollback device. The network addressing, VLANs, switches, and existing services were preserved. This project documents a hardware migration, not an IOS software upgrade. Although documented as project 003, it was completed before the switch upgrade and second data subnet labs.

## 2. Objectives and Technologies

- Back up the Cisco 2901 running configuration.
- Prepare the Cisco 2911 with the Security and Unified Communications technology packages.
- Migrate the existing configuration and transfer LAN and WAN connections.
- Retain the original router as a rollback option.
- Compare original and final configurations using Git.
- Verify interface status, routing, DHCP, simulated external connectivity, NAT/PAT, CBAC inspection, and internal IP telephony.

Tools and technologies: Cisco Packet Tracer, Cisco IOS, Cisco 2901 and 2911 routers, Catalyst 2960-24TT switches, IEEE 802.1Q, router-on-a-stick, DHCP, NAT/PAT, CBAC firewall inspection, access control lists (ACLs), SSH, voice QoS, Cisco Unified Communications Manager Express (CME), Windows PowerShell, and Git.

## 3. Original Network Topology

The Cisco 2901 (FSNA-RTR) provides inter-VLAN routing, DHCP, NAT/PAT, firewall inspection, and IP telephony for the existing network. Its G0/0 interface connects to FSNA-SW1 using an 802.1Q trunk; G0/1 connects to the simulated ISP network.

![Original Cisco 2901 topology](diagrams/01-original-topology.png)

| VLAN | Purpose | Subnet | Default gateway |
|---|---|---|---|
| 100 | Management | 192.168.100.0/24 | 192.168.100.1 |
| 150 | Voice | 192.168.150.0/24 | 192.168.150.1 |
| 200 | Data | 192.168.200.0/24 | 192.168.200.1 |

The existing simulated WAN interface is 205.10.49.34/30, with a static default route via 205.10.49.33. Internal IP phones use extensions 1001 and 1002.

## 4. Implementation

### Router preparation and licensing

The existing running configuration was copied into a text backup. The guided migration procedure prepares the replacement router by enabling the required technology packages, accepting the evaluation license terms, saving the configuration, and reloading the device.

```cisco
configure terminal
license boot module c2900 technology-package securityk9
license boot module c2900 technology-package uck9
end
copy running-config startup-config
reload
```

The final `show version` output confirms that both packages are enabled as evaluation licenses in the Packet Tracer environment, with the same packages selected for the next reboot.

### Configuration migration and network cutover

The original Cisco 2901 configuration was transferred to the Cisco 2911. The guided procedure includes enabling the required physical interfaces, moving the switch and WAN connections to the replacement router, and renewing DHCP leases on client devices.

| Interface | Role after migration | Observed status |
|---|---|---|
| G0/0 | Physical trunk to FSNA-SW1 | up/up |
| G0/0.100 | Management VLAN gateway | up/up |
| G0/0.150 | Voice VLAN gateway | up/up |
| G0/0.200 | Data VLAN gateway | up/up |
| G0/1 | WAN connection | up/up |
| G0/2 | Additional, unused physical interface | administratively down/down |

The Cisco 2911 kept the original IOS hostname, FSNA-RTR. Its Packet Tracer display name was updated to match. The disconnected Cisco 2901 was labeled FSNA-RTR-OLD for clarity.

### Rollback strategy

The original router was retained with its configuration intact and disconnected from the active network. If the migration had failed validation, the intended rollback would have been to disconnect the replacement router and restore the original LAN and WAN connections to the Cisco 2901, followed by connectivity and service checks.

Rollback was not required or independently tested. The procedure provides a recovery option rather than evidence of a measured outage or tested failover.

## 5. Configuration Backups and Change Analysis

The original and final running configurations were compared using Git. Credentials and device serial numbers were redacted in the portfolio copies.

| Artifact | File |
|---|---|
| Original Cisco 2901 configuration | [Original configuration](configurations/2901-original-config.txt) |
| Final Cisco 2911 configuration | [Final configuration](configurations/2911-final-config.txt) |
| Git configuration comparison | [Configuration diff](configurations/configuration-diff.txt) |

The comparison identified two substantive differences:

- The hardware identifier changed from CISCO2901/K9 to CISCO2911/K9.
- The Cisco 2911 configuration contains an additional GigabitEthernet0/2 interface, left unassigned and administratively disabled.

```cisco
interface GigabitEthernet0/2
 no ip address
 duplex auto
 speed auto
 shutdown
```

The remaining configuration lines were preserved, including the hostname, VLAN subinterfaces, DHCP pools and exclusions, NAT/PAT, firewall inspection rules, ACLs, default route, SSH, voice QoS, dial peers, and CME phone settings. The comparison also contains a minor formatting difference in the redacted serial number field.

The technology package commands were already present in the original configuration; their successful activation on the replacement router was confirmed separately through operational verification.

## 6. Post-Implementation Verification

| Device / test | Command or action | Observed result | Evidence |
|---|---|---|---|
| Router model and technology packages | `show version` | Cisco 2911; three Gigabit Ethernet interfaces; securityk9 and uck9 evaluation packages enabled | [Screenshot](screenshots/router-version-verification.png) |
| Interface status | `show ip interface brief` | Required LAN, WAN, and VLAN subinterfaces up/up; G0/2 administratively down | [Screenshot](screenshots/interface-verification.png) |
| Routing table | `show ip route` | Three connected VLAN subnets, connected WAN subnet, and default route via 205.10.49.33 | [Screenshot](screenshots/routing-verification.png) |
| DHCP | `show ip dhcp binding` | Five automatic bindings: two voice and three data clients | [Screenshot](screenshots/dhcp-verification.png) |
| ICMP connectivity | `ping 8.8.8.8` from User A | 4/4 replies, 0% packet loss, 2 ms average round-trip time | [Screenshot](screenshots/ping-verification.png) |
| Web connectivity | Browse to www.google.com from User A | Simulated webpage successfully loaded | [Screenshot](screenshots/web-connectivity-verification.png) |
| NAT/PAT | `show ip nat translations` | User A (192.168.200.51) translated to 205.10.49.34 for UDP DNS and TCP HTTP traffic | [Screenshot](screenshots/nat-verification.png) |
| CBAC inspection | `show ip inspect sessions` | HTTP and UDP DNS open sessions and ICMP inspection activity observed | [Screenshot](screenshots/firewall-verification.png) |
| Internal IP telephony | Call from extension 1001 to 1002 | Both Cisco 7960 phones displayed Connected | [Screenshot](screenshots/voip-verification.png) |

The results demonstrate restoration of the tested network services after migration. External connectivity tests were conducted entirely within the Packet Tracer simulation. The configuration comparison confirms preservation of SSH, QoS, and PSTN dial-peer settings, but those features were not individually tested in the collected evidence. The internal phone call verifies call establishment, not external PSTN connectivity or voice quality.

## 7. Upgraded Network Topology

The Cisco 2911 replaces the Cisco 2901 as the active enterprise router, using the existing LAN and WAN connections. The management, voice, and data VLANs remain unchanged, and the original router is disconnected and retained for rollback.

![Upgraded Cisco 2911 topology](diagrams/02-upgraded-topology.png)

Editable diagrams: [Original topology](diagrams/01-original-topology.drawio) · [Upgraded topology](diagrams/02-upgraded-topology.drawio).

Vector diagrams: [Original SVG](diagrams/01-original-topology.svg) · [Upgraded SVG](diagrams/02-upgraded-topology.svg).

## 8. Lessons Learned

- Hardware migrations require both configuration compatibility and operational validation.
- Cisco IOS technology packages must be enabled on the replacement device to support the required security and unified communications features.
- Additional physical interfaces do not need to be configured when they are not required by the existing topology.
- Retaining the original device and configuration provides a practical rollback option during equipment replacement.
- Matching running configurations alone does not guarantee working services; interface, routing, DHCP, traffic inspection, and phone call tests provide complementary evidence.
- Configuration preservation must be distinguished from functional testing of individual features.

## 9. References

- NGT Academy – FSNA Advanced Skills: Router Upgrade Lab Guide
- Cisco Packet Tracer and Cisco IOS

The diagrams were recreated for portfolio documentation based on the guided lab environment. Configuration backups and operational screenshots are from the completed simulated lab.
