# Cross-Forest & External Trusts

External and forest trusts enable **SID Filtering** by default, blocking `ExtraSIDs` spoofing for privileged built-in RIDs like `-512` and `-519`. Instead, enumerate real cross-trust paths:

---

## Common Cross-Forest Paths

1. **Foreign Security Principals (FSPs):** Check if users or groups from your compromised domain are members of privileged groups in the trusted forest.
   ```powershell
   Get-DomainForeignGroupMember -Domain <TRUSTED_DOMAIN>
   Get-DomainObject -LDAPFilter "(objectCategory=foreignSecurityPrincipal)"
   ```
2. **Trust-Wide Password Reuse & Shared Accounts:** Reuse cracked/dumped credentials and spray against the trusted domain.
3. **Unconstrained Delegation (TGT Harvesting):** Historically, trusting domains with `TREAT_AS_EXTERNAL` disabled could allow coercion + TGT reuse across forests.
4. **Cross-Trust AD CS:** If a CA in the trusted domain allows enrollment from your domain, check for ESC1/ESC6 templates.
5. **Cross-Trust MSSQL Database Links:** SQL Server links do **not** respect AD trust boundaries — see [MSSQL Database Links](../mssql/database-links.md).

