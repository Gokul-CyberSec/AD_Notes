# LDAP Enumeration

LDAP (`389/tcp`, LDAPS `636/tcp`, Global Catalog `3268/3269`) lets you query AD directly—even using native `[adsisearcher]` without dropping PowerView or external tools.

---

## 1. Core Object Queries

{% tabs %}
{% tab title="Windows ([adsisearcher] LotL)" %}
```powershell
# All users + descriptions
([adsisearcher]"(&(objectCategory=person)(objectClass=user))").FindAll() | ForEach-Object {
    [PSCustomObject]@{
        SAM         = $_.Properties["samaccountname"][0]
        Description = $_.Properties["description"][0]
    }
}

# All computers
([adsisearcher]"(objectCategory=computer)").FindAll() | ForEach-Object { $_.Properties["dnshostname"][0] }
```
{% endtab %}
{% tab title="Linux (ldapsearch)" %}
```bash
# Users + descriptions
ldapsearch -x -H ldap://<DC_IP> -D "<USER>@<DOMAIN>" -w '<PASSWORD>' -b "<BASE_DN>" "(&(objectCategory=person)(objectClass=user))" sAMAccountName description

# Global Catalog forest-wide search (Port 3268)
ldapsearch -x -H ldap://<DC_IP>:3268 -D "<USER>@<DOMAIN>" -w '<PASSWORD>' -b "DC=moneycorp,DC=local" "(objectCategory=person)" sAMAccountName
```
{% endtab %}
{% endtabs %}

---

## 2. Nested Group Membership (`IN_CHAIN` OID)

Use `1.2.840.113556.1.4.1941` (`LDAP_MATCHING_RULE_IN_CHAIN`) to recursively resolve nested groups:

```powershell
# PowerView
Get-DomainObject -LDAPFilter "(memberOf:1.2.840.113556.1.4.1941:=CN=Domain Admins,CN=Users,<BASE_DN>)"

# AD Module
Get-ADUser -LDAPFilter "(memberOf:1.2.840.113556.1.4.1941:=CN=Domain Admins,CN=Users,<BASE_DN>)"
```

---

## 3. High-Value Attribute Hunting

{% tabs %}
{% tab title="Windows (PowerView / AD)" %}
```powershell
# Kerberoastable (SPN set)
Get-DomainUser -SPN | Select-Object samaccountname, serviceprincipalname

# AS-REP Roastable (UAC bit 4194304)
Get-ADUser -LDAPFilter "(userAccountControl:1.2.840.113556.1.4.803:=4194304)"

# Unconstrained Delegation (UAC bit 524288)
Get-ADComputer -LDAPFilter "(userAccountControl:1.2.840.113556.1.4.803:=524288)" -Properties DNSHostName

# Constrained Delegation & RBCD
Get-ADObject -LDAPFilter "(msDS-AllowedToDelegateTo=*)" -Properties msDS-AllowedToDelegateTo
Get-ADObject -LDAPFilter "(msDS-AllowedToActOnBehalfOfOtherIdentity=*)" -Properties msDS-AllowedToActOnBehalfOfOtherIdentity

# AdminSDHolder protected objects
Get-DomainObject -LDAPFilter "(adminCount=1)" | Select-Object samaccountname, distinguishedname

# gMSA & LAPS
Get-DomainObject -LDAPFilter "(objectClass=msDS-GroupManagedServiceAccount)" | Select-Object samaccountname, msDS-GroupMSAMembership
Get-DomainComputer -LDAPFilter "(|(ms-Mcs-AdmPwdExpirationTime=*)(msLAPS-PasswordExpirationTime=*))" | Select-Object samaccountname
```
{% endtab %}
{% tab title="Linux (ldapsearch / windapsearch / nxc)" %}
```bash
# windapsearch custom filter
python3 windapsearch.py -d <DOMAIN> -u <USER> -p '<PASSWORD>' --dc-ip <DC_IP> \
  --custom "(&(objectCategory=person)(userAccountControl:1.2.840.113556.1.4.803:=4194304))"

# NetExec modules for gMSA, LAPS, descriptions
nxc ldap <DC_IP> -u <USER> -p '<PASSWORD>' -d <DOMAIN> -M gMSA
nxc ldap <DC_IP> -u <USER> -p '<PASSWORD>' -d <DOMAIN> -M laps
nxc ldap <DC_IP> -u <USER> -p '<PASSWORD>' -d <DOMAIN> -M user-desc
```
{% endtab %}
{% endtabs %}

---

## 4. Full Offline LDAP Dumps

```bash
# ldapdomaindump (HTML/JSON/grepable dump)
ldapdomaindump -u "<DOMAIN>\\<USER>" -p '<PASSWORD>' -o ./ldap_dump <DC_IP>
```

See [LDAP Filters, OIDs & UAC Cheatsheet](../../cheatsheets/ldap-filters.md) for the complete bitmask and filter reference.

