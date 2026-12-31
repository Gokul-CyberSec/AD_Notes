# Troubleshooting — "Command Failed? Try This"

Quick fixes for the most common AD lab, exam, and engagement errors.

| Symptom / Error | Probable Cause | Fix / Alternative |
| :--- | :--- | :--- |
| **WinRM `Access Denied` / `0x8009030e`** | Not Local Admin, Remote Management Users missing, or WinRM disabled | Check `Get-NetLocalGroupMember -ComputerName <TARGET>`, try WMI (`Invoke-WmiMethod`), SCM/PsExec, or DCOM |
| **PowerView `Get-Domain` returns `$null`** | Script not dot-sourced or DNS/domain unreachable | Dot-source with dot-space: `. .\PowerView.ps1` and pass `-Domain <DOMAIN> -Server <DC_IP>` |
| **`KRB_AP_ERR_SKEW` (clock skew)** | Local clock differs > 5 min from DC | **Windows:** `net time \\<DC_IP> /set /y` or `w32tm /resync`<br>**Linux:** `sudo ntpdate <DC_IP>` or prefix command with `faketime "$(ntpdate -q <DC_IP> \| ...)"` |
| **Kerberos `KDC_ERR_S_PRINCIPAL_UNKNOWN`** | Connecting by IP instead of FQDN, or wrong SPN | Use FQDN (add to `/etc/hosts` or `C:\Windows\System32\drivers\etc\hosts`) and match exact SPN case |
| **`KRB_AP_ERR_MODIFIED` / ticket ignored** | Wrong key/enctype, stale cached ticket, or session mismatch | `klist purge` / `Rubeus.exe purge`, verify AES vs RC4 key, re-import with `Rubeus.exe ptt` in elevated/netonly prompt |
| **DCSync `RPC_S_SERVER_UNAVAILABLE`** | DNS resolution failed for DC FQDN or RPC firewall | Add DC FQDN/IP to hosts file or target DC IP directly with Impacket |
| **DCSync `STATUS_ACCESS_DENIED`** | Account lacks both replication GUIDs | Verify both `DS-Replication-Get-Changes` **and** `DS-Replication-Get-Changes-All` on Domain Head |
| **Mimikatz LSASS `0x00000005 ACCESS DENIED`** | Missing `SeDebugPrivilege` or LSA Protection (PPL) enabled | Run `privilege::debug`; if PPL active use `mimidrv.sys` (`!processprotect /process:lsass.exe /remove`) or pivot to Kerberos/DCSync |
| **Mimikatz shows garbled / empty passwords** | Credential Guard enabled (VBS) or WDigest off | Expected on Win10+/Server 2016+. Dump Kerberos tickets/AES keys, DPAPI, files, or use token impersonation |
| **`Set-ADAccountPassword` / AD cmdlet fails** | RSAT/AD module missing or not contacting writable DC | Load portable `ADModule` or use `bloodyAD` / `net rpc password` / `impacket-changepasswd` |
| **Linux Impacket `-k` fails with cache error** | `KRB5CCNAME` not exported or wrong realm | `export KRB5CCNAME=$(pwd)/ticket.ccache` and use exact FQDN + `-dc-ip <DC_IP>` |
| **BloodHound / SharpHound blocked by Defender** | Signature on disk | Run in-memory via reflective loader, use `BloodHound.py` from Linux, or `adexplorer-snapshot` offline |
| **RBCD / S4U fails with `KDC_ERR_BADOPTION`** | Impersonated user is in `Protected Users` or has `NOT_DELEGATED`, or wrong SPN | Check UAC bit `1048576`, pick a non-protected DA/admin, or verify `msDS-AllowedToActOnBehalfOfOtherIdentity` SID |
| **AD CS `PKINIT` fails (`KDC_ERR_CLIENT_NOT_TRUSTED`)** | Root/CA cert not trusted or strong mapping enforced (KB5014754) | Check certificate mapping/SID extension, try `--dc-ip` with Certipy, or verify CA trust chain |
| **`New-MachineAccount` fails (`CONSTRAINT_VIOLATION`)** | `ms-DS-MachineAccountQuota` is `0` | Find an existing controlled computer account or escalate via another ACL path |

---

## Linux Clock Skew Helper (`faketime`)

```bash
# Quick clock sync (recommended when root)
sudo rdate -n <DC_IP>
# OR
sudo ntpdate -u <DC_IP>

# Without changing system clock (faketime wrapper)
OFFSET=$(python3 -c "import subprocess, email.utils, datetime; \
  d=subprocess.check_output(['curl','-sI','http://<DC_IP>'], text=True); \
  print('use timedatectl or ntpdate')")
faketime '2026-01-01 12:00:00' impacket-getST ...
```

## Preserve Artifacts Rule

Keep every `.kirbi`, `.ccache`, `.pfx`, hash dump, and BloodHound zip organized in one folder:
- **Windows:** `C:\AD\Tools\loot\`
- **Linux:** `./loot/`

