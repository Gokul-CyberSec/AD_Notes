# BloodHound & Offline Snapshots

Automate attack-path graphing across ACLs, group memberships, sessions, delegations, GPOs, and AD CS.

---

## 1. Collection (SharpHound & BloodHound.py)

{% tabs %}
{% tab title="Windows (SharpHound)" %}
```powershell
# PowerShell script collector
. C:\AD\Tools\SharpHound.ps1
Invoke-BloodHound -CollectionMethod All -OutputDirectory C:\AD\Tools\loot\

# Executable collector
.\SharpHound.exe -c All --outputdirectory C:\AD\Tools\loot\
```
{% endtab %}
{% tab title="Linux (bloodhound-python / nxc)" %}
```bash
# Standard BloodHound.py (CE / Legacy)
bloodhound-python -u '<USER>' -p '<PASSWORD>' -d <DOMAIN> -ns <DC_IP> -c All --zip

# Via NetExec
nxc ldap <DC_IP> -u '<USER>' -p '<PASSWORD>' -d <DOMAIN> --bloodhound --collection All
```
{% endtab %}
{% endtabs %}

---

## 2. Offline ADExplorer Snapshot (Low-Noise)

Sysinternals `ADExplorer.exe` captures a single binary snapshot of the directory without running noisy session sweeps, then converts offline to BloodHound JSONs.

{% tabs %}
{% tab title="Windows" %}
```cmd
ADExplorer.exe -snapshot "" <DC> C:\AD\Tools\loot\AD_snapshot.dat
```
{% endtab %}
{% tab title="Linux" %}
```bash
# Convert .dat snapshot to BloodHound JSONs offline
adexplorer-snapshot AD_snapshot.dat OutDir/
```
{% endtab %}
{% endtabs %}

---

## 3. Essential Workflow in BloodHound UI

1. Mark owned principals (**Right-click → Mark User/Computer as Owned**).
2. Mark high-value targets (`Domain Admins`, `Enterprise Admins`, `DCs`, `CA Servers`).
3. Run built-in queries:
   - *Shortest Paths from Owned Principals to Domain Admins*
   - *Find Principals with DCSync Rights*
   - *Find Computers with Unconstrained Delegation*
   - *Find Kerberoastable Users with Path to High Value*

See [PowerUpSQL & BloodHound Cheatsheet](../../cheatsheets/powerupsql-and-bloodhound.md) for custom Cypher queries.

