# Active Directory Foundations

Active Directory (AD) is Microsoft's centralized Identity and Access Management (IAM) directory service. Understanding its objects, authentication protocols, and core ports is essential before enumerating or testing AD environments.

---

## Security Principals & Objects

| Object Type | Description | Key Notes |
| :--- | :--- | :--- |
| **Users** | Individual human or application identities | Identified by `sAMAccountName`, `userPrincipalName`, and `objectSid` |
| **Computers** | Domain-joined machines (trailing `$`, e.g., `DC01$`) | Machine passwords rotate automatically every 30 days by default |
| **Groups** | Security or distribution groups for assigning permissions | Nested groups, `Domain Admins`, `Enterprise Admins`, `Account Operators` |
| **Service Accounts** | Accounts running services/daemons | Standard users with SPNs, **MSA**, or **gMSA** (`msDS-GroupManagedServiceAccount`) |
| **OUs & GPOs** | Organizational Units & Group Policy Objects | OUs group objects; GPOs push configuration/security policies to Sites/Domains/OUs |

---

## Core Services & Architecture

- **Forest:** Top-level security and replication boundary (shares one Schema & Global Catalog).
- **Domain:** Administrative boundary with its own password policy, `krbtgt`, and replication partition.
- **Schema:** Defines all object classes and attributes allowed in the forest.
- **Global Catalog (GC):** Searchable partial replica of every object in the forest (Ports `3268`/`3269`).
- **Replication (MS-DRSR):** Synchronizes directory changes between Domain Controllers via RPC.
- **Sysvol:** Shared folder (`\\<DOMAIN>\SYSVOL`) storing GPO templates and logon scripts, replicated across DCs.

---

## Core Active Directory Ports

| Port | Protocol | Purpose |
| :--- | :--- | :--- |
| `53` | DNS | Service discovery (`_ldap._tcp.dc._msdcs.<DOMAIN>`, `_kerberos._tcp.<DOMAIN>`) |
| `88` | Kerberos | AS-REQ/AS-REP (TGT), TGS-REQ/TGS-REP (TGS) |
| `135` | MSRPC | Endpoint Mapper (WMI, DCOM, DCSync, Task Scheduler) |
| `139 / 445` | NetBIOS / SMB | File shares (`SYSVOL`, `NETLOGON`, `ADMIN$`, `C$`), Named Pipes, Coercion |
| `389 / 636` | LDAP / LDAPS | Directory queries and modifications |
| `464` | kpasswd | Kerberos password change / set |
| `3268 / 3269` | GC / GC-SSL | Forest-wide Global Catalog LDAP queries |
| `5985 / 5986` | WinRM | PowerShell Remoting (HTTP/HTTPS) |

---

## Authentication Protocols

### Kerberos (Default)
Stateless, ticket-based authentication using symmetric cryptography and a trusted Key Distribution Center (KDC, running on DCs).

1. **AS-REQ / AS-REP:** Client proves identity (pre-auth encrypted with user key) → KDC returns **TGT** encrypted with `krbtgt` key.
2. **TGS-REQ / TGS-REP:** Client presents TGT + target SPN → KDC returns **TGS** encrypted with the target service's key.
3. **AP-REQ:** Client presents TGS to the target service; service decrypts it with its own key and reads the **PAC** (Privilege Attribute Certificate) for group memberships/SIDs.

{% hint style="info" %}
- **`krbtgt` key** signs/encrypts TGTs → compromise enables **Golden** & **Diamond** tickets.
- **Service account key** encrypts TGSs → compromise enables **Silver** tickets.
{% endhint %}

### NTLM (Challenge / Response)
Fallback authentication used when connecting by IP, across non-Kerberos trusts, or in legacy apps.

1. Client sends **Negotiate (Type 1)**.
2. Server responds with **Challenge (Type 2)** (8-byte nonce).
3. Client computes **Response (Type 3)** using the user's NT hash.

{% hint style="warning" %}
**Relay Risk:** NTLM Type 3 responses can be relayed to other services (LDAP, SMB, HTTP/AD CS, MSSQL) unless **SMB Signing**, **LDAP Signing/Channel Binding**, or **EPA** is enforced.
{% endhint %}

---

## PowerShell Module Loading (Windows)

```powershell
# Dot-source script functions into current scope (note the dot-space!)
. C:\AD\Tools\PowerView.ps1

# Import binary/script module
Import-Module C:\AD\Tools\ADModule-master\ActiveDirectory\ActiveDirectory.psd1

# List exported cmdlets
Get-Command -Module ActiveDirectory
```

