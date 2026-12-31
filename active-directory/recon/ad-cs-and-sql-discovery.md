# AD CS, SQL & SCCM Discovery

Beyond core AD objects, check for Certificate Services (AD CS), Microsoft SQL Server instances, and SCCM/MECM servers—each is a frequent fast-track to Domain Admin.

---

## 1. AD CS Discovery

{% tabs %}
{% tab title="Windows (Certify / PSPKIAudit)" %}
```cmd
# Enumerate all CAs and vulnerable templates
Certify.exe find /vulnerable
Certify.exe find /ca:<CA_HOST>\<CA_NAME>
```
```powershell
. C:\AD\Tools\PSPKIAudit.ps1
Invoke-PKIAudit
```
{% endtab %}
{% tab title="Linux (Certipy / nxc)" %}
```bash
# Full AD CS audit (JSON + text)
certipy find -u '<USER>@<DOMAIN>' -p '<PASSWORD>' -dc-ip <DC_IP> -vulnerable -stdout

# Check for ESC8 HTTP enrollment endpoints
nxc ldap <DC_IP> -u '<USER>' -p '<PASSWORD>' -d <DOMAIN> -M adcs
```
{% endtab %}
{% endtabs %}

---

## 2. MSSQL Instance Discovery

MSSQL servers register `MSSQLSvc/*` SPNs in Active Directory, making them trivial to discover via LDAP.

{% tabs %}
{% tab title="Windows (PowerUpSQL)" %}
```powershell
. C:\AD\Tools\PowerUpSQL.ps1
Get-SQLInstanceDomain
Get-SQLConnectionTest -Instance <SQL_INSTANCE>
```
{% endtab %}
{% tab title="Linux (nxc / Impacket)" %}
```bash
nxc mssql <TARGET_IP_OR_RANGE> -u '<USER>' -p '<PASSWORD>' -d <DOMAIN>
impacket-GetUserSPNs <DOMAIN>/<USER>:'<PASSWORD>' -dc-ip <DC_IP> | grep -i mssql
```
{% endtab %}
{% endtabs %}

---

## 3. SCCM / MECM Discovery (Quick Check)

If System Center Configuration Manager (SCCM) is deployed, look for `System Management` container objects in AD, `SMS_*` shares, and PXE/NAA (Network Access Account) credentials.

{% tabs %}
{% tab title="Windows" %}
```powershell
Get-DomainObject -SearchBase "CN=System Management,CN=System,<BASE_DN>" | Select-Object name, dNSHostName
```
{% endtab %}
{% tab title="Linux" %}
```bash
nxc ldap <DC_IP> -u '<USER>' -p '<PASSWORD>' -d <DOMAIN> -M sccm
```
{% endtab %}
{% endtabs %}

