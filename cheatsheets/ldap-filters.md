# LDAP Filters, OIDs & UAC Reference

---

## Extensible Match Rule OIDs

| OID | Name | Purpose | Example |
| :--- | :--- | :--- | :--- |
| `1.2.840.113556.1.4.803` | `LDAP_MATCHING_RULE_BIT_AND` | True if **all** specified bits are set | `(userAccountControl:1.2.840.113556.1.4.803:=524288)` |
| `1.2.840.113556.1.4.804` | `LDAP_MATCHING_RULE_BIT_OR` | True if **any** specified bits are set | `(userAccountControl:1.2.840.113556.1.4.804:=2)` |
| `1.2.840.113556.1.4.1941` | `LDAP_MATCHING_RULE_IN_CHAIN` | Recursive parent/child (nested groups) | `(memberOf:1.2.840.113556.1.4.1941:=CN=Domain Admins,CN=Users,<BASE_DN>)` |

---

## `userAccountControl` (UAC) Bitmasks

| Decimal | Flag | Relevance |
| :--- | :--- | :--- |
| `2` | `ACCOUNTDISABLE` | Account is disabled |
| `32` | `PASSWD_NOTREQD` | No password required |
| `512` | `NORMAL_ACCOUNT` | Standard user |
| `2048` | `INTERDOMAIN_TRUST_ACCOUNT` | Domain trust account |
| `4096` | `WORKSTATION_TRUST_ACCOUNT` | Domain-joined computer |
| `8192` | `SERVER_TRUST_ACCOUNT` | Domain Controller |
| `65536` | `DONT_EXPIRE_PASSWORD` | Password never expires |
| `524288` | `TRUSTED_FOR_DELEGATION` | **Unconstrained Delegation** |
| `1048576` | `NOT_DELEGATED` | Cannot be delegated |
| `4194304` | `DONT_REQ_PREAUTH` | **AS-REP Roastable** |

---

## High-Value LDAP Filter Bank

| Target | Raw LDAP Filter |
| :--- | :--- |
| All Users | `(&(objectCategory=person)(objectClass=user))` |
| Enabled Users Only | `(&(objectCategory=person)(objectClass=user)(!(userAccountControl:1.2.840.113556.1.4.803:=2)))` |
| All Computers | `(objectCategory=computer)` |
| Domain Controllers | `(&(objectCategory=computer)(userAccountControl:1.2.840.113556.1.4.803:=8192))` |
| Kerberoastable Users | `(&(objectCategory=person)(objectClass=user)(servicePrincipalName=*))` |
| AS-REP Roastable Users | `(&(objectCategory=person)(objectClass=user)(userAccountControl:1.2.840.113556.1.4.803:=4194304))` |
| Unconstrained Delegation | `(userAccountControl:1.2.840.113556.1.4.803:=524288)` |
| Constrained Delegation | `(msDS-AllowedToDelegateTo=*)` |
| RBCD Configured | `(msDS-AllowedToActOnBehalfOfOtherIdentity=*)` |
| AdminSDHolder Protected | `(adminCount=1)` |
| gMSA Accounts | `(objectClass=msDS-GroupManagedServiceAccount)` |
| LAPS Enabled (Legacy / Win) | `(|(ms-Mcs-AdmPwdExpirationTime=*)(msLAPS-PasswordExpirationTime=*))` |
| Foreign Security Principals | `(objectCategory=foreignSecurityPrincipal)` |
| Trusted Domains | `(objectClass=trustedDomain)` |
| Description Keyword | `(description=*pass*)` |

