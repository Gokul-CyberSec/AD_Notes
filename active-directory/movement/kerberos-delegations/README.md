# Kerberos Delegations Overview

Kerberos delegation allows a service (front-end) to impersonate an authenticated user when accessing a downstream service (back-end).

| Delegation Type | LDAP Flag / Attribute | Scope | Key Risk |
| :--- | :--- | :--- | :--- |
| **[Unconstrained (UD)](unconstrained.md)** | `TRUSTED_FOR_DELEGATION` (`524288`) | **Any** service in AD | Host caches inbound user TGTs in LSASS; coerce a DC → Domain Admin |
| **[Constrained (KCD)](constrained.md)** | `msDS-AllowedToDelegateTo` (+ `TRUSTED_TO_AUTH_FOR_DELEGATION`) | Specific SPNs listed on the account | S4U2Self + S4U2Proxy as any non-protected user; SPN `altservice` swap |
| **[RBCD](rbcd.md)** | `msDS-AllowedToActOnBehalfOfOtherIdentity` on **target** computer | Specific target computer | Attacker with `GenericWrite` on target computer + controlled machine account → S4U |

