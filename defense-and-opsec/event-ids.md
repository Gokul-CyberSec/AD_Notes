# Essential Windows Security Event IDs

Reference mapping of high-value Windows Event IDs to the Active Directory activities they record.

---

## Logon & Authentication

| Event ID | Description | Activity Monitored |
| :---: | :--- | :--- |
| **4624** | Successful logon | Interactive, Network (`Type 3`), RemoteInteractive/RDP (`Type 10`) |
| **4625** | Failed logon | Password spraying, brute force |
| **4648** | Logon using explicit credentials | `runas`, Overpass-the-Hash (`sekurlsa::pth`) |
| **4672** | Special privileges assigned | Admin / `SYSTEM` logon |

## Kerberos (Domain Controller)

| Event ID | Description | Activity Monitored |
| :---: | :--- | :--- |
| **4768** | Kerberos TGT requested (`AS-REQ`) | AS-REP Roasting (`Pre-Auth Type: 0`), Golden/Diamond Ticket |
| **4769** | Kerberos TGS requested (`TGS-REQ`) | Kerberoasting (`0x17` RC4), Silver Ticket, S4U delegation |
| **4771** | Kerberos pre-authentication failed | Kerbrute / bad password attempts |
| **4776** | DC validated NTLM credentials | NTLM authentication / NTLM relay |

## Account, Group & Directory Changes

| Event ID | Description | Activity Monitored |
| :---: | :--- | :--- |
| **4720** | User/machine account created | Rogue account / `New-MachineAccount` |
| **4724** | Password reset attempted | `ForceChangePassword` abuse |
| **4728** | Member added to global security group | `AddMembers` ACL abuse |
| **4738** | User account modified | `scriptPath`, UAC, SPN changes |
| **4740** | Account locked out | Excessive password spray attempts |
| **4764** | Group type changed | Group tampering |
| **5136** | Directory service object modified | ACL, GPO, `msDS-KeyCredentialLink`, `AdminSDHolder` edits |

## Replication, PowerShell, Services & AD CS

| Event ID | Description | Activity Monitored |
| :---: | :--- | :--- |
| **4104** | PowerShell Script Block Logging | Decoded PowerShell commands |
| **4662** | Operation performed on AD object | DCSync (`1131f6ad-9c07-11d1-f79f-00c04fc2dcd2`) |
| **4698** | Scheduled task created | `atexec` / GPO task |
| **4886** | AD CS received certificate request | ESC1 / ESC3 / ESC6 enrollment |
| **4887** | AD CS approved & issued certificate | Vulnerable certificate issuance |
| **7045** | New service installed (System log) | `PsExec` / `smbexec` / `sc.exe` |

