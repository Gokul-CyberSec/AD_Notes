# Attack Flow & Decision Matrix

## Master AD Kill-Chain

```mermaid
flowchart TD
    A["Initial Access / Recon<br/>(whoami /all, hostname, ipconfig, DNS, SMB)"] --> B["Domain Enumeration<br/>(Users, Groups, Computers, OUs, GPOs, ACLs, Trusts, AD CS, SQL)"]
    B --> C{"Local Admin Access?"}
    C -->|Yes| D["Session Hunting & Cred Dumping<br/>(LSASS, SAM, Files, KeePass, DPAPI)"]
    C -->|No| E["Abuse Paths<br/>(Roasting, Poisoning/Relay, ACL/GPO, Delegation, AD CS, SQL)"]
    D --> F["Auth & Lateral Movement<br/>(PtH, OPtH, PtT, PtC, WinRM, WMI, SCM, DCOM)"]
    E --> F
    F --> G["Domain Admin / DCSync<br/>(krbtgt AES256 + NTLM)"]
    G --> H["Persistence<br/>(Golden/Diamond, AdminSDHolder, DCSync ACL, Skeleton Key, DSRM)"]
    G --> I["Trust Enumeration"]
    I --> J["Cross-Trust Escalation<br/>(ExtraSIDs / Trust Key / AD CS / SQL Links)"]
    J --> K["Enterprise Admin / Forest Root"]
```

---

## "I Found X → Do Y" Decision Matrix

| Finding | Next Action | Jump To |
| :--- | :--- | :--- |
| Valid usernames, no password | AS-REP Roast, password spray (respect lockout!) | [AS-REP Roasting](../active-directory/movement/credentials/as-rep-roasting.md) · [Password Spraying](../active-directory/movement/initial-access/password-spraying.md) |
| SMB signing disabled on hosts | LLMNR/NBT-NS poisoning or coercion + `ntlmrelayx` | [Poisoning & Relay](../active-directory/movement/initial-access/poisoning-and-relay.md) |
| User with SPN (`servicePrincipalName`) | Kerberoast & crack (`-m 13100` / `-m 19700`) | [Kerberoasting](../active-directory/movement/credentials/kerberoasting.md) |
| `DONT_REQ_PREAUTH` user | AS-REP Roast & crack (`-m 18200`) | [AS-REP Roasting](../active-directory/movement/credentials/as-rep-roasting.md) |
| `user`/`computer` with `TRUSTED_FOR_DELEGATION` | Coerce DC/DA to host → harvest TGT from LSASS | [Unconstrained Delegation](../active-directory/movement/kerberos-delegations/unconstrained.md) |
| `msDS-AllowedToDelegateTo` populated | S4U2Self + S4U2Proxy (try `altservice` trick!) | [Constrained Delegation](../active-directory/movement/kerberos-delegations/constrained.md) |
| `GenericWrite`/`GenericAll` on computer + `MAQ > 0` | Configure RBCD with fake machine account → S4U | [RBCD](../active-directory/movement/kerberos-delegations/rbcd.md) |
| `GenericAll`/`GenericWrite`/`WriteDacl`/`WriteOwner` | Check exact object type → take path from matrix | [Permission → Attack Matrix](../active-directory/movement/acl-and-gpo/permission-matrix.md) |
| AD CS deployed | Run `Certipy find -vulnerable` / `Certify find /vulnerable` | [AD CS](../active-directory/movement/ad-cs/README.md) |
| HTTP AD CS enrollment (`ESC8`) | Coerce DC → relay to `/certsrv/certfnsh.asp` | [ESC6–ESC8 & ESC11](../active-directory/movement/ad-cs/esc6-esc8.md) |
| `ms-Mcs-AdmPwd` / `msLAPS-Password` readable | Read local admin password → WinRM/WMI/SMB | [LAPS & gMSA](../active-directory/movement/acl-and-gpo/laps-and-gmsa.md) |
| `gMSA` readable | Extract `msDS-ManagedPassword` → PtH / OPtH | [LAPS & gMSA](../active-directory/movement/acl-and-gpo/laps-and-gmsa.md) |
| SQL Server reachable | Enumerate impersonation & linked servers → `xp_cmdshell` | [MSSQL Database Links](../active-directory/movement/mssql/database-links.md) |
| Jenkins dashboard / weak service | Check SRP/AppLocker → reverse shell / PowerUp | [Local PrivEsc, SCM & Jenkins](../active-directory/movement/initial-access/local-privesc-and-services.md) |
| Local Admin on workstation/server | Check PPL/Cred Guard → dump LSASS, vaults, files | [Credential Dumping](../active-directory/movement/credentials/dumping.md) |
| Domain Admin / DCSync rights | Dump `krbtgt` + trust keys → enumerate trusts | [Child → Parent](../active-directory/movement/trusts/child-to-parent.md) |
| Dual-homed host / hidden subnet | Pivot with `netsh portproxy`, Chisel, or Ligolo-ng | [Pivoting & Tunneling](../active-directory/movement/lateral-movement/pivoting.md) |

---

## First 5 Minutes on a Foothold

{% tabs %}
{% tab title="Windows" %}
```cmd
whoami /all
hostname
ipconfig /all
net user /domain
net group "Domain Admins" /domain
nltest /domain_trusts /all_trusts
route print
netstat -ano
```
{% endtab %}
{% tab title="Linux" %}
```bash
# Quick unauthenticated / credentialed sweep
nxc smb <TARGET_IP_OR_RANGE> --gen-relay-list relay.txt
nxc smb <DC_IP> -u '' -p '' --shares
nxc smb <DC_IP> -u '<USER>' -p '<PASSWORD>' -d <DOMAIN> --users --groups --shares
nxc ldap <DC_IP> -u '<USER>' -p '<PASSWORD>' -d <DOMAIN> -M maq
```
{% endtab %}
{% endtabs %}

