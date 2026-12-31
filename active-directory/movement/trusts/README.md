# Active Directory Trusts Overview

Trusts link domains and forests so identities in one domain can authenticate to resources in another.

---

## Key Trust Properties

| Property | Values | Attack Relevance |
| :--- | :--- | :--- |
| **Direction** | `Inbound` / `Outbound` / `Bidirectional` | Defines which domain trusts users from the other |
| **Transitivity** | `Transitive` (parent-child, tree-root, forest) / `Non-Transitive` (external) | Determines whether trust chains across multiple hops |
| **SID Filtering** | Off on intra-forest child↔parent; **On** on external/forest trusts by default | Controls whether foreign `ExtraSIDs` (like `-519` EA) are honored |
| **Selective Auth** | Off (`Domain-Wide`) vs On (`Selective`) | Selective requires explicit `Allowed to authenticate` ACE on targets |

## Enumeration

{% tabs %}
{% tab title="Windows (PowerView / AD)" %}
```powershell
Get-DomainTrust
Get-ForestDomain | ForEach-Object { Get-DomainTrust -DomainName $_.Name }
Get-ADTrust -Filter *
(Get-ADForest).Domains
```
{% endtab %}
{% tab title="Linux (ldapsearch)" %}
```bash
ldapsearch -x -H ldap://<DC_IP> -D "<USER>@<DOMAIN>" -w '<PASSWORD>' -b "<BASE_DN>" \
  "(objectClass=trustedDomain)" name trustDirection trustType trustAttributes
```
{% endtab %}
{% endtabs %}

See [Child → Parent Escalation](child-to-parent.md) and [Cross-Forest & External Trusts](cross-forest.md).

