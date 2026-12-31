# Recon Overview

Systematic enumeration is the backbone of Active Directory testing. Start unauthenticated to map the perimeter and find quick wins, then pivot to authenticated LDAP, SMB, ACL, GPO, Trust, BloodHound, and AD CS/SQL discovery.

## Recon Checklist

1. **Unauthenticated**
   - [ ] DNS SRV records & zone transfers (`_ldap`, `_kerberos`, `_gc`)
   - [ ] SMB signing status (relay targets) & null/guest sessions
   - [ ] Anonymous LDAP / RootDSE check
   - [ ] Valid username enumeration (`kerbrute` / RID cycling)
2. **Authenticated Core**
   - [ ] Domain, DCs, Functional Level, Password Policy, `MachineAccountQuota`
   - [ ] Users (SPNs, `DONT_REQ_PREAUTH`, descriptions, `adminCount=1`)
   - [ ] Groups (`Domain Admins`, `Enterprise Admins`, `DnsAdmins`, custom groups)
   - [ ] Computers (OS, LAPS, Unconstrained/Constrained/RBCD delegation)
   - [ ] OUs, GPOs, and Shares (`SYSVOL`, `NETLOGON`, custom shares)
3. **Paths & Attack Surface**
   - [ ] Interesting ACLs (`GenericAll`, `WriteDacl`, `WriteOwner`, `ForceChangePassword`, `AddMembers`)
   - [ ] Local Admin access & active privileged sessions
   - [ ] BloodHound collection (`SharpHound` / `BloodHound.py`)
   - [ ] Domain & Forest Trusts
   - [ ] AD CS (CAs, templates, Web Enrollment) & MSSQL instances / links

