# Summary

* [Overview](README.md)

## Quick Reference

* [Attack Flow & Decision Matrix](quick-reference/attack-flow.md)
* [Troubleshooting](quick-reference/troubleshooting.md)
* [Loot Tracker](quick-reference/loot-tracker.md)

## Active Directory

* [Foundations](active-directory/foundations.md)

### Recon

* [Overview](active-directory/recon/README.md)
* [Unauthenticated Recon](active-directory/recon/unauthenticated.md)
* [Authenticated Enumeration](active-directory/recon/authenticated-enum.md)
* [LDAP Enumeration](active-directory/recon/ldap-enumeration.md)
* [BloodHound & Offline Snapshots](active-directory/recon/bloodhound.md)
* [AD CS, SQL & SCCM Discovery](active-directory/recon/ad-cs-and-sql-discovery.md)

### Movement

* [Overview](active-directory/movement/README.md)
* [Initial Access](active-directory/movement/initial-access/poisoning-and-relay.md)
  * [Poisoning & NTLM Relay](active-directory/movement/initial-access/poisoning-and-relay.md)
  * [Password Spraying](active-directory/movement/initial-access/password-spraying.md)
  * [Authentication Coercion](active-directory/movement/initial-access/coercion.md)
  * [Local PrivEsc, SCM & Jenkins](active-directory/movement/initial-access/local-privesc-and-services.md)
* [Credentials](active-directory/movement/credentials/README.md)
  * [Credential Dumping (LSASS, SAM, NTDS, DCSync)](active-directory/movement/credentials/dumping.md)
  * [Credential Hunting & Vaults](active-directory/movement/credentials/hunting.md)
  * [Kerberoasting](active-directory/movement/credentials/kerberoasting.md)
  * [AS-REP Roasting](active-directory/movement/credentials/as-rep-roasting.md)
* [Authentication Attacks](active-directory/movement/auth-attacks/pass-the-hash.md)
  * [Pass-the-Hash (PtH)](active-directory/movement/auth-attacks/pass-the-hash.md)
  * [Overpass-the-Hash / Pass-the-Key (OPtH)](active-directory/movement/auth-attacks/overpass-the-hash.md)
  * [Pass-the-Ticket (PtT)](active-directory/movement/auth-attacks/pass-the-ticket.md)
  * [Pass-the-Certificate (PKINIT & UnPAC)](active-directory/movement/auth-attacks/pass-the-cert.md)
* [Kerberos Delegations](active-directory/movement/kerberos-delegations/README.md)
  * [Unconstrained Delegation](active-directory/movement/kerberos-delegations/unconstrained.md)
  * [Constrained Delegation (S4U)](active-directory/movement/kerberos-delegations/constrained.md)
  * [Resource-Based Constrained Delegation (RBCD)](active-directory/movement/kerberos-delegations/rbcd.md)
* [Forged Tickets](active-directory/movement/forged-tickets/README.md)
  * [Golden Ticket](active-directory/movement/forged-tickets/golden-ticket.md)
  * [Silver Ticket](active-directory/movement/forged-tickets/silver-ticket.md)
  * [Diamond & Sapphire Tickets](active-directory/movement/forged-tickets/diamond-ticket.md)
* [ACL, GPO & Object Abuse](active-directory/movement/acl-and-gpo/permission-matrix.md)
  * [Permission → Attack Matrix](active-directory/movement/acl-and-gpo/permission-matrix.md)
  * [Object & ACL Abuse Chains](active-directory/movement/acl-and-gpo/object-abuse.md)
  * [Shadow Credentials](active-directory/movement/acl-and-gpo/shadow-credentials.md)
  * [GPO Abuse](active-directory/movement/acl-and-gpo/gpo-abuse.md)
  * [LAPS & gMSA](active-directory/movement/acl-and-gpo/laps-and-gmsa.md)
* [AD CS](active-directory/movement/ad-cs/README.md)
  * [ESC1–ESC4 (Template Abuse)](active-directory/movement/ad-cs/esc1-esc4.md)
  * [ESC6–ESC8 & ESC11 (CA & Relay Abuse)](active-directory/movement/ad-cs/esc6-esc8.md)
  * [Golden Certificate & CA Key Theft](active-directory/movement/ad-cs/golden-cert-and-key-theft.md)
* [Lateral Movement & Pivoting](active-directory/movement/lateral-movement/remote-execution.md)
  * [Remote Execution](active-directory/movement/lateral-movement/remote-execution.md)
  * [Pivoting & Tunneling](active-directory/movement/lateral-movement/pivoting.md)
* [Trusts](active-directory/movement/trusts/README.md)
  * [Child → Parent Escalation](active-directory/movement/trusts/child-to-parent.md)
  * [Cross-Forest & External Trusts](active-directory/movement/trusts/cross-forest.md)
* [MSSQL](active-directory/movement/mssql/database-links.md)
  * [Database Links & Impersonation](active-directory/movement/mssql/database-links.md)

### Persistence

* [Overview](active-directory/persistence/README.md)
* [Ticket & Certificate Persistence](active-directory/persistence/ticket-and-key-persistence.md)
* [LSASS & DC Persistence](active-directory/persistence/lsass-and-dc-persistence.md)
* [ACL & Directory Persistence](active-directory/persistence/acl-and-directory-persistence.md)

## Defense & OPSEC

* [Evasion & Offensive .NET Loaders](defense-and-opsec/evasion-and-loaders.md)
* [Defensive Controls](defense-and-opsec/defensive-controls.md)
* [Windows Security Event IDs](defense-and-opsec/event-ids.md)

## Tool Cheatsheets

* [Tool Matrix](cheatsheets/README.md)
* [Rubeus](cheatsheets/rubeus.md)
* [Mimikatz & SafetyKatz](cheatsheets/mimikatz-and-safetykatz.md)
* [Certipy & Certify](cheatsheets/certipy-and-certify.md)
* [Impacket](cheatsheets/impacket.md)
* [NetExec (nxc)](cheatsheets/netexec.md)
* [PowerView & AD Module](cheatsheets/powerview-and-ad-module.md)
* [BloodyAD](cheatsheets/bloodyad.md)
* [LDAP Filters, OIDs & UAC](cheatsheets/ldap-filters.md)
* [Kerbrute & Hashcat](cheatsheets/kerbrute-and-hashcat.md)
* [PowerUpSQL & BloodHound](cheatsheets/powerupsql-and-bloodhound.md)

