# Network and Active Directory Testing Checklist

External, internal, Active Directory, cloud identity and wireless testing. Structured around **PTES** and **NIST SP 800-115**, with techniques mapped to **MITRE ATT&CK Enterprise v20**.

[← Back to index](../README.md) · [Report template](../templates/REPORT.md)

**Status:** `Pass` · `Issue` · `N/A` · blank = not tested. Record evidence or a finding ID in **Notes**.

> Poisoning, relay, spraying and exploitation can disrupt production. Agree on them explicitly before testing.

## Scoping and Reconnaissance

| ATT&CK | Test | What to check | Status | Notes |
|---|---|---|---|---|
| — | Rules of engagement | Written authorization, scope, windows, forbidden actions, emergency contacts | | |
| [T1590](https://attack.mitre.org/techniques/T1590), [T1589](https://attack.mitre.org/techniques/T1589) | OSINT | IP ranges, ASN, DNS, employee and email exposure, leaked credentials | | |
| [T1595](https://attack.mitre.org/techniques/T1595) | Active scanning | Live hosts, TCP and UDP ports, service versions | | |
| [T1046](https://attack.mitre.org/techniques/T1046) | Service enumeration | SMB, SNMP, RPC, LDAP, management protocols | | |

## External Network

| ATT&CK | Test | What to check | Status | Notes |
|---|---|---|---|---|
| [T1133](https://attack.mitre.org/techniques/T1133) | Remote access services | VPN, RDP, SSH, gateways: exposure and MFA coverage | | |
| [T1190](https://attack.mitre.org/techniques/T1190) | Public-facing applications and edge devices | Known and actively exploited CVEs (check CISA KEV) | | |
| [T1110.003](https://attack.mitre.org/techniques/T1110/003), [T1110.004](https://attack.mitre.org/techniques/T1110/004) | Password spraying and credential stuffing | Only within agreed lockout limits | | |
| — | Email security | SPF, DKIM, DMARC policy, open relay | | |
| — | TLS and DNS | Weak protocols, certificates, zone transfer, dangling records | | |

## Internal Network

| ATT&CK | Test | What to check | Status | Notes |
|---|---|---|---|---|
| — | Segmentation | VLAN isolation, access to management and critical zones, egress filtering | | |
| [T1557.001](https://attack.mitre.org/techniques/T1557/001) | Name resolution poisoning | LLMNR, NBT-NS, mDNS | | |
| [T1557.001](https://attack.mitre.org/techniques/T1557/001) | NTLM relay | SMB signing, LDAP signing and channel binding, AD CS web enrollment | | |
| [T1187](https://attack.mitre.org/techniques/T1187) | Authentication coercion | RPC-based coercion (e.g. MS-RPRN, MS-EFSR) | | |
| [T1557.003](https://attack.mitre.org/techniques/T1557/003) | IPv6 and DHCP spoofing | Rogue DHCPv6 / router advertisements | | |
| [T1557.002](https://attack.mitre.org/techniques/T1557/002) | ARP spoofing | Dynamic ARP inspection (only with explicit approval) | | |
| [T1135](https://attack.mitre.org/techniques/T1135) | File shares | Open shares containing credentials or sensitive data | | |
| [T1210](https://attack.mitre.org/techniques/T1210) | Remote service exploitation | Unpatched and legacy services | | |
| [T1068](https://attack.mitre.org/techniques/T1068) | Local privilege escalation | Service permissions, unquoted paths, sudo, SUID, missing patches | | |

## Active Directory

| ATT&CK | Test | What to check | Status | Notes |
|---|---|---|---|---|
| [T1087.002](https://attack.mitre.org/techniques/T1087/002), [T1069.002](https://attack.mitre.org/techniques/T1069/002), [T1482](https://attack.mitre.org/techniques/T1482) | Enumeration and attack paths | Users, groups, trusts, ACLs; shortest path to Tier 0 | | |
| [T1558.003](https://attack.mitre.org/techniques/T1558/003) | Kerberoasting | Weak service account passwords, encryption types | | |
| [T1558.004](https://attack.mitre.org/techniques/T1558/004) | AS-REP roasting | Accounts without pre-authentication | | |
| [T1649](https://attack.mitre.org/techniques/T1649) | AD Certificate Services | Misconfigured templates, CA and enrollment endpoints (ESC techniques) | | |
| [T1558](https://attack.mitre.org/techniques/T1558) | Delegation | Unconstrained, constrained, resource-based constrained delegation | | |
| [T1552.006](https://attack.mitre.org/techniques/T1552/006), [T1555](https://attack.mitre.org/techniques/T1555) | Stored credentials | GPP passwords, scripts, LAPS and gMSA read rights | | |
| [T1484.001](https://attack.mitre.org/techniques/T1484/001) | Group Policy and ACL abuse | Writable GPOs, dangerous permissions | | |
| [T1550.002](https://attack.mitre.org/techniques/T1550/002), [T1550.003](https://attack.mitre.org/techniques/T1550/003) | Pass the hash / ticket | Credential reuse, local admin password reuse | | |
| [T1003.001](https://attack.mitre.org/techniques/T1003/001), [T1003.006](https://attack.mitre.org/techniques/T1003/006) | Credential dumping and DCSync | LSASS protection, replication rights | | |
| [T1558.001](https://attack.mitre.org/techniques/T1558/001), [T1558.002](https://attack.mitre.org/techniques/T1558/002) | Ticket forgery exposure | krbtgt and service key hygiene | | |

## Cloud and Hybrid Identity (if in scope)

| ATT&CK | Test | What to check | Status | Notes |
|---|---|---|---|---|
| [T1078.004](https://attack.mitre.org/techniques/T1078/004) | Cloud accounts | MFA and conditional access gaps, legacy authentication, over-privileged apps | | |
| [T1556.007](https://attack.mitre.org/techniques/T1556/007) | Hybrid identity | Sync and federation servers treated as Tier 0 | | |
| [T1528](https://attack.mitre.org/techniques/T1528) | Application tokens | Consent grants, service principal secrets | | |

## Wireless (if in scope)

| ATT&CK | Test | What to check | Status | Notes |
|---|---|---|---|---|
| — | Access point discovery | Rogue access points, guest network isolation | | |
| — | Encryption and authentication | WPA2/WPA3 mode, WPS, 802.1X certificate validation | | |
| [T1557.004](https://attack.mitre.org/techniques/T1557/004) | Evil twin | Client behavior toward a rogue access point | | |

## Detection and Cleanup

| ATT&CK | Test | What to check | Status | Notes |
|---|---|---|---|---|
| — | Detection check | Which actions the SOC saw, alerted on, or missed (with timestamps) | | |
| — | Cleanup | Remove accounts, tools, tickets and changes; hand over the list | | |

Tooling: Nmap, Nessus or OpenVAS, Nuclei, Responder, Impacket, NetExec, BloodHound, Certipy, Metasploit.
