# Active Directory Movement

Modeled after [The Hacker Recipes](https://www.thehacker.recipes/ad/movement/), this section maps every Active Directory privilege escalation, credential access, delegation, AD CS, and lateral movement technique from initial foothold to Forest Root.

---

## Movement Map

| Phase | Techniques Covered |
| :--- | :--- |
| **Initial Access** | [Poisoning & NTLM Relay](initial-access/poisoning-and-relay.md) · [Password Spraying](initial-access/password-spraying.md) · [Authentication Coercion](initial-access/coercion.md) · [Local PrivEsc, SCM & Jenkins](initial-access/local-privesc-and-services.md) |
| **Credentials** | [Credential Dumping](credentials/dumping.md) · [Credential Hunting](credentials/hunting.md) · [Kerberoasting](credentials/kerberoasting.md) · [AS-REP Roasting](credentials/as-rep-roasting.md) |
| **Auth Attacks** | [Pass-the-Hash](auth-attacks/pass-the-hash.md) · [Overpass-the-Hash](auth-attacks/overpass-the-hash.md) · [Pass-the-Ticket](auth-attacks/pass-the-ticket.md) · [Pass-the-Certificate](auth-attacks/pass-the-cert.md) |
| **Delegations** | [Unconstrained](kerberos-delegations/unconstrained.md) · [Constrained (S4U)](kerberos-delegations/constrained.md) · [RBCD](kerberos-delegations/rbcd.md) |
| **Forged Tickets** | [Golden Ticket](forged-tickets/golden-ticket.md) · [Silver Ticket](forged-tickets/silver-ticket.md) · [Diamond & Sapphire](forged-tickets/diamond-ticket.md) |
| **ACL & GPO** | [Permission Matrix](acl-and-gpo/permission-matrix.md) · [Object Abuse](acl-and-gpo/object-abuse.md) · [Shadow Credentials](acl-and-gpo/shadow-credentials.md) · [GPO Abuse](acl-and-gpo/gpo-abuse.md) · [LAPS & gMSA](acl-and-gpo/laps-and-gmsa.md) |
| **AD CS** | [ESC1–ESC4](ad-cs/esc1-esc4.md) · [ESC6–ESC8 & ESC11](ad-cs/esc6-esc8.md) · [Golden Cert & Key Theft](ad-cs/golden-cert-and-key-theft.md) |
| **Lateral & Pivot** | [Remote Execution](lateral-movement/remote-execution.md) · [Pivoting & Tunneling](lateral-movement/pivoting.md) |
| **Trusts & MSSQL** | [Child → Parent](trusts/child-to-parent.md) · [Cross-Forest](trusts/cross-forest.md) · [MSSQL Database Links](mssql/database-links.md) |

