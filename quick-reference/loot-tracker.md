# Loot & Credential Tracker

Copy this template into your working notes during an exam or engagement so you never lose a credential, ticket, SID, or foothold.

## Environment Map

| Item | Value |
| :--- | :--- |
| Forest Root Domain | |
| Current Domain FQDN | |
| NetBIOS Name | |
| Domain SID | |
| Primary DC (FQDN / IP) | |
| CA Server (FQDN / CA Name) | |
| `MachineAccountQuota` | |
| SMB Signing Disabled Hosts | |
| Subnets / Pivot Hosts | |

---

## Compromised Credentials & Keys

| Scope / Host | Account | Type (Pass / NT / AES256 / PFX / TGT) | Value / File | Privilege | Usable Protocols | Source |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `172.16.2.5` | `student1` | Plaintext | `P@ss123!` | Domain User | WinRM, SMB, LDAP | Initial Access |
| `dcorp-adminsrv` | `svc_sql` | NTLM | `2b57...` | Local Admin | WMI, WinRM, OPtH | LSASS Dump |
| `dcorp` | `krbtgt` | AES256 | `c4d9...` | KDC Master | Golden / Diamond | DCSync |

---

## Pivot & Foothold Log

| # | Host | User Context | Entry Method | Interesting Findings |
| :-: | :--- | :--- | :--- | :--- |
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |

---

## Flags / Objectives

| Objective | Status | Proof / Screenshot |
| :--- | :---: | :--- |
| Local foothold | [ ] | |
| Domain Admin | [ ] | |
| DCSync (`krbtgt`) | [ ] | |
| Enterprise Admin / Forest Root | [ ] | |

