# Active Directory Red Team & CRTP Notes

A field-ready, **GitBook** knowledge base modeled after [The Hacker Recipes](https://www.thehacker.recipes/ad/movement/) — built for fast navigation during engagements, labs, and the **Certified Red Team Professional (CRTP)** exam.

Every technique pairs **Windows** (PowerShell, Rubeus, Mimikatz, SafetyKatz, Certify, PowerView) and **Linux** (NetExec, Impacket, Certipy, BloodyAD, ldapsearch) commands side by side inside tabs, with prerequisites, OPSEC notes, and Event IDs.

{% hint style="info" %}
**How to use this book:** Start with [Attack Flow & Decision Matrix](quick-reference/attack-flow.md) when you need direction, jump into **Active Directory → Movement** for step-by-step tradecraft, or hit **Cheatsheets** for pure copy-paste speed.
{% endhint %}

---

## Structure Overview

| Section | Focus |
| :--- | :--- |
| **Quick Reference** | Kill-chain flow, "I Found X → Do Y" matrix, troubleshooting, loot tracker |
| **Foundations** | AD architecture, Kerberos, NTLM, LDAP, Global Catalog, core ports |
| **Recon** | Unauthenticated recon, domain/ACL/GPO/trust enum, LDAP, BloodHound, AD CS & SQL discovery |
| **Movement** | Initial access, credential access, auth attacks, Kerberos delegations, forged tickets, ACL/GPO, AD CS, lateral movement, trusts, MSSQL |
| **Persistence** | Forged tickets/certs, Skeleton Key, SSP, DSRM, AdminSDHolder, DCSync ACL, SIDHistory |
| **Defense & OPSEC** | AMSI/CLM/loaders, DefenderCheck, defensive controls, Windows Security Event IDs |
| **Cheatsheets** | Dedicated copy-paste references for Rubeus, Mimikatz, SafetyKatz, Certipy/Certify, Impacket, NetExec, PowerView/AD, BloodyAD, LDAP, Kerbrute/Hashcat, PowerUpSQL/BloodHound |

---

## Global Placeholders

Replace these placeholders across all commands:

| Placeholder | Example | Description |
| :--- | :--- | :--- |
| `<DOMAIN>` | `dcorp.moneycorp.local` | Target domain FQDN |
| `<DOMAIN_SHORT>` | `dcorp` | NetBIOS domain name |
| `<BASE_DN>` | `DC=dcorp,DC=moneycorp,DC=local` | LDAP base distinguished name |
| `<USER>` | `studentx` | Compromised / current account |
| `<PASSWORD>` | `P@ss123!` | Plaintext password |
| `<NTLM_HASH>` | `2b57...` | NT hash (no LM part unless noted) |
| `<AES256_KEY>` | `e61a...` | Kerberos AES-256 key |
| `<TARGET>` | `dcorp-adminsrv.dcorp.moneycorp.local` | Target computer FQDN |
| `<TARGET_IP>` | `172.16.2.5` | Target computer IP |
| `<DC>` | `dcorp-dc.dcorp.moneycorp.local` | Domain Controller FQDN |
| `<DC_IP>` | `172.16.2.1` | Domain Controller IP |
| `<DOMAIN_SID>` | `S-1-5-21-3537233777-2717541362-1549646036` | Current domain SID |
| `<KRBTGT_AES256>` | `c4d9...` | `krbtgt` AES-256 key |
| `<ENTERPRISE_ADMIN_SID>` | `S-1-5-21-3537233777-2717541362-1549646036-519` | Forest root Enterprise Admins SID |
| `<ATTACKER_IP>` | `172.16.100.5` | Attacker / listener IP |
| `<CA_HOST>` | `dcorp-ca.dcorp.moneycorp.local` | AD CS server FQDN |
| `<CA_NAME>` | `dcorp-DCORP-CA` | Certificate Authority name |
| `<CERT_PFX>` | `C:\AD\Tools\cert.pfx` | PKCS#12 certificate path |

---

## Author

- **Author:** Gokul Amaran
- **LinkedIn:** [linkedin.com/in/gokulamaran](https://linkedin.com/in/gokulamaran)
- **Website:** [gokulamaran.me](https://www.gokulamaran.me)

