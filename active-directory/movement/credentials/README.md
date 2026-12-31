# Credentials Overview

Credential access in Active Directory targets two layers: **local secrets** (LSASS memory, SAM/SYSTEM, DPAPI vaults, files) and **domain-wide directory/Kerberos secrets** (Kerberoasting, AS-REP Roasting, DCSync, NTDS.dit).

| Technique | Prerequisite | Target | Output |
| :--- | :--- | :--- | :--- |
| [Kerberoasting](kerberoasting.md) | Any domain user | Accounts with SPNs | Crackable TGS (`-m 13100` / `19700`) |
| [AS-REP Roasting](as-rep-roasting.md) | None (or any domain user) | `DONT_REQ_PREAUTH` users | Crackable AS-REP (`-m 18200`) |
| [Credential Hunting](hunting.md) | Local shell / share read | Configs, PSReadLine, KeePass, DPAPI | Cleartext passwords, keys |
| [LSASS / SAM Dumping](dumping.md) | Local Admin / `SYSTEM` | `lsass.exe`, `SAM`, `SECURITY` | NTLM hashes, AES keys, tickets, LSA secrets |
| [DCSync / NTDS](dumping.md#dcsync--ntdsdit) | Domain Admin / Replication ACL | Domain Controller | All domain hashes & `krbtgt` keys |

