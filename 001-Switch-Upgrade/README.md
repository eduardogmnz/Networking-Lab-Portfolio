# 001 – Cisco Switch Infrastructure Upgrade

**Project Status:** Completed  
**Environment:** Cisco Packet Tracer  
**Project Type:** Network Infrastructure Migration

## 1. Project Overview

This project simulates a network infrastructure upgrade involving the replacement of a Cisco Catalyst 2960 switch with a Cisco Catalyst 3560 multilayer switch.

The migration involved backing up the original configuration, adapting Cisco IOS commands for hardware compatibility, migrating network connections, and verifying network functionality following the upgrade.

This project is based on a guided networking lab provided by NGT Academy.

## 2. Project Objectives

- Back up the original switch configuration.
- Adapt the configuration for Catalyst 3560 compatibility.
- Configure IEEE 802.1Q trunk encapsulation.
- Migrate existing network connections.
- Verify VLAN and trunk functionality.
- Verify DHCP address assignments.
- Verify IP phone registration with Cisco CME.
- Validate external network connectivity.
- Save the final switch configuration.

## 3. Tools and Technologies

| Technology | Purpose |
|---|---|
| Cisco Packet Tracer | Network simulation |
| Cisco Catalyst 2960 | Original switch |
| Cisco Catalyst 3560 | Replacement multilayer switch |
| Cisco 2911 | Network routing and services |
| Cisco IOS | Network device configuration |
| IEEE 802.1Q | VLAN trunk encapsulation |
| PVST | Layer 2 loop prevention |
| EtherChannel / LACP | Link aggregation |
| DHCP | Dynamic IP address assignment |
| Cisco CME | IP telephony services |
| NAT | Network address translation |
| CBAC | Stateful firewall inspection |
| SSH | Secure remote management |
| Git and GitHub | Configuration comparison and documentation |

## 4. Initial Network Topology

The original network uses a Catalyst 2960 as the primary switch, connecting workstations, IP phones, a wireless access point, a secondary switch, and a router.

![Original Network Topology](diagrams/01-original-topology.png)

## 5. Configuration Backup

The original switch configuration was retrieved using:

```cisco
show running-config
```

The configuration was saved to a text file and reviewed before preparing the replacement switch configuration.

Authentication credentials were redacted from the configuration documentation.

### Configuration Files

- [Original Catalyst 2960 Configuration](configurations/2960-original-config.txt)
- [Prepared Catalyst 3560 Configuration](configurations/3560-updated-config.txt)
- [Final Catalyst 3560 Running Configuration](configurations/3560-final-running-config.txt)
- [Original vs. Prepared Configuration](configurations/configuration-diff.txt)
- [Prepared vs. Final Configuration](configurations/final-configuration-diff.txt)

## 6. Implementation

### 6.1 Configuration Preparation

The original configuration was adapted for Catalyst 3560 compatibility by explicitly specifying IEEE 802.1Q trunk encapsulation on three interfaces:

- FastEthernet0/24
- GigabitEthernet0/1
- GigabitEthernet0/2

Example:

```cisco
interface FastEthernet0/24
 switchport trunk encapsulation dot1q
 switchport mode trunk
```

Git was used to compare the original and prepared configuration files.

| Configuration comparison | Result |
|---|---|
| Original interface definitions | 28 |
| Prepared interface definitions | 28 |
| Commands added | 3 |
| Commands removed | 0 |

### 6.2 Network Connection Migration

| Connected Device | Switch Interface |
|---|---|
| NOC-PC | Fa0/1 |
| User A | Fa0/2 |
| Phone A | Fa0/3 |
| Wireless access point | Fa0/23 |
| FSNA-RTR | Fa0/24 |
| FSNA-SW2 | Gi0/1 |
| FSNA-SW2 | Gi0/2 |

### 6.3 Device Identification

The replacement switch retained the original hostname, FSNA-SW1.

![Switch Identification](screenshots/switch%20upgrade%20change%20display%20name.png)

## 7. Post-Implementation Verification

### 7.1 VLAN Verification

Command:

```cisco
show vlan brief
```

| VLAN | Purpose | Status |
|---|---|---|
| 1 | Default | Active |
| 100 | Management | Active |
| 150 | Voice | Active |
| 200 | Data | Active |
| 220 | Additional observed VLAN | Active |

![VLAN Verification](screenshots/switch-upgrade-vlan-verification.png)

### 7.2 Trunk Verification

Command:

```cisco
show interfaces trunk
```

Both Fa0/24 and Port-channel 12 were confirmed to be operational 802.1Q trunks.

![Trunk Verification](screenshots/switch-upgrade-trunk-verification.png)

### 7.3 EtherChannel Verification

Command:

```cisco
show etherchannel summary
```

The final lab environment contained an operational Layer 2 EtherChannel using LACP.

| Parameter | Result |
|---|---|
| Port-channel | Po12 |
| Protocol | LACP |
| Member interfaces | Gi0/1 and Gi0/2 |
| Status | In use |

![EtherChannel Verification](screenshots/switch-upgrade-etherchannel-verification.png)

[EtherChannel Configuration Evidence](screenshots/switch-upgrade-etherchannel-config.png)

### 7.4 DHCP Verification

Command:

```cisco
show ip dhcp binding
```

Six automatic DHCP address assignments were observed.

![DHCP Verification](screenshots/switch-upgrade-dhcp-verification.png)

### 7.5 VoIP Verification

Command:

```cisco
show ephone
```

Both Cisco IP phones were successfully registered with Cisco CME.

| Extension | IP Address | Registration |
|---|---|---|
| 1001 | 192.168.150.51 | Registered |
| 1002 | 192.168.150.52 | Registered |

![VoIP Verification](screenshots/switch-upgrade-voip-verification.png)

### 7.6 External Connectivity

Connectivity to the simulated external server at 8.8.8.8 was verified.

| Metric | Result |
|---|---|
| Packets sent | 4 |
| Packets received | 4 |
| Packet loss | 0% |

![Connectivity Verification](screenshots/Switch%20upgrade%20ping%208.8.8.8.png)

### 7.7 MAC Address Learning

Command:

```cisco
show mac address-table dynamic
```

Dynamic MAC address entries confirmed Layer 2 address learning.

![MAC Address Verification](screenshots/Switch%20upgrade%20show%20mac%20address%20dy.png)

### 7.8 NAT Verification

Command:

```cisco
show ip nat translations
```

![NAT Verification](screenshots/switch%20upgrade%20show%20ip%20nat%20translations.png)

### 7.9 Firewall Inspection

Command:

```cisco
show ip inspect sessions
```

![Firewall Inspection](screenshots/switch%20upgrade%20show%20ip%20inspect%20sessions.png)

### 7.10 Configuration Persistence

The final switch configuration was successfully saved using:

```cisco
copy running-config startup-config
```

![Startup Configuration Verification](screenshots/switch-upgrade-startup-config-verification.png)

## 8. Final Network Topology

The Catalyst 2960 was replaced with a Catalyst 3560 while maintaining the primary physical network connections.

![Upgraded Network Topology](diagrams/02-upgraded-topology.png)

The diagrams illustrate the physical switch migration. Operational verification additionally confirmed that the two inter-switch links in the final environment were bundled into Port-channel 12 using LACP.

### Editable Diagrams

- [Original Topology](diagrams/01-original-topology.drawio)
- [Upgraded Topology](diagrams/02-upgraded-topology.drawio)

## 9. Configuration Observations

The final running configuration contained additional differences compared with the prepared migration configuration, including EtherChannel, DTP negotiation settings, interface-level QoS settings, and password encryption settings.

These differences are preserved in the final configuration comparison for transparency. Their origin was not established as part of this switch upgrade lab.

VLAN 220 was also observed in the final operational environment, but its intended purpose was outside the scope of this project.

## 10. Final Verification Summary

| Verification | Result |
|---|---|
| Configuration backup | Completed |
| Switch migration | Completed |
| Trunk operation | Passed |
| EtherChannel operation | Passed |
| VLAN operation | Passed |
| DHCP address assignments | Passed |
| IP phone registration | Passed |
| External connectivity | Passed |
| MAC address learning | Passed |
| NAT verification | Passed |
| Firewall inspection | Passed |
| Configuration save | Passed |

## 11. Lessons Learned

- Cisco IOS configuration commands can differ between hardware platforms.
- Configuration backups are essential before infrastructure upgrades.
- IEEE 802.1Q trunking supports multiple VLANs across network links.
- Operational verification is necessary after hardware migration.
- Git provides an effective method for comparing configuration files.
- Technical documentation should distinguish planned changes from observed operational configurations.
- Authentication credentials should be redacted before publishing configuration files.

## 12. References

- NGT Academy – FSNA Advanced Skills: Switch Upgrade Lab
- Cisco Packet Tracer
- Cisco IOS

The topology diagrams were recreated for portfolio documentation based on the guided lab environment.