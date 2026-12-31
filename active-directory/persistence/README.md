# Persistence Overview

Compare Active Directory persistence mechanisms by scope, survivability across password/krbtgt resets, and detection surface.

| Mechanism | Scope | Survives `krbtgt` Reset (×2)? | Reboot Survival | Primary Artifact |
| :--- | :--- | :---: | :---: | :--- |
| **Golden / Diamond Ticket** | Entire Domain | No | Yes | `krbtgt` key usage, `4768`/`4769` anomalies |
| **Golden Certificate** | Entire Domain | **Yes** | Yes | CA private key backup |
| **Shadow Credentials** | Target Account | **Yes** | Yes | `msDS-KeyCredentialLink` write (`5136`) |
| **Skeleton Key** | Single DC (in-memory) | Yes | **No** | LSASS memory patch |
| **Custom SSP** | Single DC | Yes | Optional (reg) | `Security Packages` registry / DLL |
| **DSRM Admin** | Single DC | **Yes** | Yes | `DsrmAdminLogonBehavior = 2` |
| **AdminSDHolder ACL** | All protected groups | **Yes** | Yes | ACE on `CN=AdminSDHolder` (SDProp 60m) |
| **DCSync ACL** | Entire Domain | **Yes** | Yes | Replication ACEs on Domain Head |
| **SIDHistory** | Entire Domain | **Yes** | Yes | Modified `ntds.dit` `sIDHistory` |

See:
- [Ticket & Certificate Persistence](ticket-and-key-persistence.md)
- [LSASS & DC Persistence](lsass-and-dc-persistence.md)
- [ACL & Directory Persistence](acl-and-directory-persistence.md)

