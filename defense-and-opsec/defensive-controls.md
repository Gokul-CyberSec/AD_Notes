# Active Directory Defensive Controls

Key hardening controls in modern Active Directory environments and how they affect red/blue team operations.

| Defensive Control | Core Function & Impact | Assessment / OPSEC Note |
| :--- | :--- | :--- |
| **LAPS (Legacy & Windows)** | Rotates local Administrator passwords automatically and stores them in AD (`ms-Mcs-AdmPwd` / `msLAPS-Password`). | Audit read ACLs — unintended `GenericAll` or LAPS read rights expose local admin credentials. |
| **Credential Guard** | Uses Virtualization-Based Security (VBS) to isolate LSASS secrets in a secure container. | Blocks plaintext/NTLM extraction from LSASS; focus on tokens, Kerberoasting, or DCSync instead. |
| **Protected Users Group** | Disables NTLM auth, DES/RC4 Kerberos, delegation, and CredSSP caching for members. | Blocks PtH, NTLM relay, and RC4 OPtH/S4U impersonation; requires AES Kerberos. |
| **SID Filtering** | Strips foreign privileged SIDs (`ExtraSIDs`) across external and forest trusts. | Enabled by default on external/forest trusts; **not** enabled on intra-forest child↔parent trusts. |
| **Selective Authentication** | Requires explicit `Allowed to authenticate` ACEs across trusts. | Blocks broad cross-trust enumeration and resource access. |
| **PAW / Tiering Model** | Separates Tier 0 (DCs/CA/AD), Tier 1 (servers), and Tier 2 (workstations). | Look for tiering violations (e.g., Tier 0 sessions on Tier 2 hosts). |
| **SMB / LDAP Signing & EPA** | Enforces cryptographic integrity & channel binding on SMB, LDAP, and IIS/AD CS. | Mitigates NTLM relay (including LDAP relay and ESC8). |

