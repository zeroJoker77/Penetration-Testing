# Network Penetration Testing Checklist

A structured checklist for internal and external network penetration tests, covering reconnaissance through post-exploitation reporting.

## Reconnaissance & Scoping
| Phase | Test | What to check |
|---|---|---|
| Passive Recon | OSINT | Public IP ranges, ASN, DNS records, employee/email exposure |
| Scoping | Rules of Engagement | In-scope hosts/ranges, testing windows, escalation contacts |
| Active Recon | Host Discovery | Live host enumeration (ICMP, ARP, TCP/UDP probes) |
| Active Recon | Port Scanning | Full TCP/UDP port sweep, service/version detection |
| Active Recon | Service Enumeration | Banner grabbing, protocol-specific enumeration (SMB, SNMP, RPC, LDAP) |

## External Network Testing
| Test | What to check |
|---|---|
| Perimeter Mapping | Public-facing services, exposed management interfaces |
| Firewall/IDS/IPS Evasion | Fragmentation, timing, protocol-level evasion techniques |
| VPN/Remote Access | Authentication strength, split-tunneling exposure |
| Email Security | SPF/DKIM/DMARC configuration, open relay testing |
| Known Vulnerability Scanning | CVE-mapped service versions (Nessus/OpenVAS/Nuclei) |

## Internal Network Testing
| Test | What to check |
|---|---|
| Network Segmentation | VLAN isolation, inter-segment access controls |
| Protocol Exploitation | SMB (relay/signing), RDP, NFS, legacy protocol weaknesses |
| Credential Attacks | Password spraying, Responder/LLMNR poisoning, Kerberoasting |
| Lateral Movement | Pass-the-hash, pivoting through compromised hosts |
| Privilege Escalation | Local misconfigurations (service permissions, unquoted paths, SUID) |

## Active Directory Testing
| Test | What to check |
|---|---|
| Enumeration | Users, groups, computers, trusts, GPOs |
| Attack Path Analysis | Privilege-escalation chains (ACL abuse, delegation, nested groups) |
| Kerberos Attacks | Kerberoasting, AS-REP roasting, Golden/Silver ticket exposure |
| Delegation | Unconstrained/constrained delegation misconfigurations |
| Domain Admin Path | Shortest path to Domain Admin from a standard user foothold |

## Wireless (if in scope)
| Test | What to check |
|---|---|
| Access Point Discovery | Rogue APs, hidden SSIDs |
| Encryption Strength | WPA2/WPA3 configuration, WPS exposure |
| Client Attacks | Evil twin, deauthentication, captive portal bypass |

## Reporting
| Item | Notes |
|---|---|
| Executive Summary | Business risk framing for leadership |
| Technical Findings | CVSS-scored, with reproduction steps |
| Attack Narrative | Chained findings showing realistic attack path |
| Remediation Roadmap | Prioritized by risk and effort |

---

*Methodology aligned with PTES (Penetration Testing Execution Standard) and NIST SP 800-115. Tooling: Nmap, Nessus/OpenVAS, Responder, Impacket, BloodHound, Metasploit.*
