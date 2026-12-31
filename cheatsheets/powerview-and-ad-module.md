# PowerView & ActiveDirectory Module Cheatsheet

Side-by-side comparison of **PowerView** (`PowerView.ps1`) and the **ActiveDirectory / GroupPolicy** PowerShell modules.

| Action | PowerView | ActiveDirectory / GP Module |
| :--- | :--- | :--- |
| **Current Domain** | `Get-Domain` | `Get-ADDomain` |
| **Domain SID** | `Get-DomainSID` | `(Get-ADDomain).DomainSID.Value` |
| **Domain Controllers** | `Get-DomainController` | `Get-ADDomainController -Filter *` |
| **Password Policy** | `Get-DomainPolicyData \| select -exp SystemAccess` | `Get-ADDefaultDomainPasswordPolicy` |
| **All Users** | `Get-DomainUser` | `Get-ADUser -Filter *` |
| **Specific User** | `Get-DomainUser -Identity <USER>` | `Get-ADUser -Identity <USER> -Properties *` |
| **Kerberoastable (SPN)** | `Get-DomainUser -SPN` | `Get-ADUser -Filter "ServicePrincipalName -like '*'" -Properties ServicePrincipalName` |
| **AS-REP Roastable** | `Get-DomainUser -PreauthNotRequired` | `Get-ADUser -Filter {DoesNotRequirePreAuth -eq $true}` |
| **AdminCount = 1** | `Get-DomainUser -AdminCount` | `Get-ADUser -Filter {AdminCount -eq 1}` |
| **Computers** | `Get-DomainComputer` | `Get-ADComputer -Filter * -Properties OperatingSystem,DNSHostName` |
| **Groups** | `Get-DomainGroup` | `Get-ADGroup -Filter *` |
| **Group Members** | `Get-DomainGroupMember -Identity '<GROUP>'` | `Get-ADGroupMember -Identity '<GROUP>' -Recursive` |
| **OUs** | `Get-DomainOU` | `Get-ADOrganizationalUnit -Filter * -Properties gPLink` |
| **GPOs** | `Get-DomainGPO` | `Get-GPO -All` *(GroupPolicy module)* |
| **Domain Trusts** | `Get-DomainTrust` | `Get-ADTrust -Filter *` |
| **Forest Domains** | `Get-ForestDomain` | `(Get-ADForest).Domains` |
| **Object ACLs** | `Get-DomainObjectAcl -Identity '<NAME>' -ResolveGUIDs` | `(Get-ACL 'AD:\CN=...').Access` |
| **Interesting ACLs** | `Find-InterestingDomainAcl -ResolveGUIDs` | — |
| **Unconstrained Delegation** | `Get-DomainComputer -Unconstrained` | `Get-ADComputer -LDAPFilter "(userAccountControl:1.2.840.113556.1.4.803:=524288)"` |
| **Constrained Delegation** | `Get-DomainUser -TrustedToAuth` | `Get-ADObject -LDAPFilter "(msDS-AllowedToDelegateTo=*)"` |
| **Readable Shares** | `Find-DomainShare -CheckShareAccess` | — |
| **Local Admin Hosts** | `Find-LocalAdminAccess` | — |
| **Active Sessions** | `Get-NetSession` / `Invoke-SessionHunter` | — |
| **Add Group Member** | `Add-DomainGroupMember -Identity '<GROUP>' -Members '<USER>'` | `Add-ADGroupMember -Identity '<GROUP>' -Members '<USER>'` |
| **Reset Password** | — | `Set-ADAccountPassword -Identity <USER> -Reset -NewPassword $pw` |
| **Grant Object ACL** | `Add-DomainObjectAcl -TargetIdentity '<OBJ>' -PrincipalIdentity '<USER>' -Rights All` | — |
| **Set Owner** | `Set-DomainObjectOwner -TargetIdentity '<OBJ>' -PrincipalIdentity '<USER>'` | — |

