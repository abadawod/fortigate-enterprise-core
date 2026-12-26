# FortiGate Enterprise Core Lab

A small company network built from scratch in EVE-NG with FortiOS v8.0.1 (trial license).

![Topology](screenshots/72-topology-final.png)

## What is inside
- **High availability:** two FortiGates, Active-Passive, failover tested
- **Site-to-site VPN:** IPsec IKEv2 (AES128-SHA256, DH 20) to a VyOS branch
- **Identity-based access:** Active Directory with FSSO
- **Web filtering**
- **Monitoring:** Zabbix over SNMPv3
- **Hardening:** no HTTP management, password policy, login banner, trusted hosts
- **Break & Fix:** firewall policy, IPsec and SNMP faults

## Addressing
| Network | Subnet |
|---|---|
| Head office LAN | 10.0.0.0/24 |
| Branch LAN | 192.168.100.0/24 |
| Lab WAN | 203.0.113.0/24 |

## Highlights
| Failover | VPN |
|---|---|
| ![Failover](screenshots/08-failover-ping-test.png) | ![Tunnel](screenshots/15-fgt-tunnel-up.png) |

## Problems and fixes
| Problem | How I investigated | Fix |
|---|---|---|
| Traffic stopped (policy disabled on purpose) | Policy Lookup | Re-enabled the policy |
| VPN down (wrong DH group on purpose) | IKE debug | Matched the DH group |
| SNMP monitoring stopped after hardening | Packet sniffer | Added 10.0.0.30/32 as a trusted host |

## Limitations
- The trial license allows only three firewall policies.
- Of the security profiles, only the web filter was tested with live traffic.
- Trusting the monitoring server as an admin host is a lab shortcut. In production, use a separate management network.

All screenshots are in [`screenshots/`](screenshots/).

## Documentation
- [Build phases and screenshot index](docs/phases.md)
- [Break & Fix write-ups](docs/break-and-fix.md)
