# Permission → Attack Matrix

The impact of an Active Directory ACL depends on **both** the permission held **and** the target object type.

---

## By Target Object Type

### User Objects
| Permission | Attack Path | Key Notes |
| :--- | :--- | :--- |
| `GenericAll` | Password reset, Targeted Kerberoasting, Targeted AS-REP Roasting, Shadow Credentials | Full control over the user object |
| `GenericWrite` | Targeted Kerberoasting (`servicePrincipalName`), Targeted AS-REP, Shadow Credentials, `scriptPath` | Can edit non-protected attributes |
| `ForceChangePassword` | Reset password without knowing current password | Triggers Event ID `4724` |
| `WriteDacl` | Grant self `GenericAll` → any user attack | Two-step escalation |
| `WriteOwner` | Take ownership → `WriteDacl` → `GenericAll` | Three-step escalation |

### Group Objects
| Permission | Attack Path | Key Notes |
| :--- | :--- | :--- |
| `GenericAll` | Add self/controlled user to group | Instant escalation if privileged group |
| `AddMembers` / `Self` | Add member to group | Triggers Event ID `4728` |
| `WriteDacl` / `WriteOwner` | Grant self `GenericAll` / `AddMembers` → add member | Chain via `dacledit` or PowerView |

### Computer Objects
| Permission | Attack Path | Key Notes |
| :--- | :--- | :--- |
| `GenericAll` / `GenericWrite` | [RBCD](../kerberos-delegations/rbcd.md), [Shadow Credentials](shadow-credentials.md), Read LAPS (`GenericAll`) | RBCD requires controlled SPN account (`MAQ > 0`) |
| `WriteDacl` / `WriteOwner` | Chain to `GenericAll` → RBCD / Shadow Credentials | Standard ACL escalation chain |

### Domain Head (`DC=domain,DC=local`)
| Permission | Attack Path | Key Notes |
| :--- | :--- | :--- |
| `WriteDacl` | Grant `DS-Replication-Get-Changes` + `DS-Replication-Get-Changes-All` → **DCSync** | Both GUIDs required |
| `GenericAll` | Direct **DCSync** | Replication rights included |

### GPO & OU Objects
| Object | Permission | Attack Path |
| :--- | :--- | :--- |
| **GPO** | `GenericAll` / `WriteDacl` | Immediate Scheduled Task / Local Admin via `SharpGPOAbuse` or `pyGPOAbuse` |
| **GPO** | `GenericWrite` (SYSVOL) | Coerce auth via `.lnk` / script modification |
| **OU** | `GenericAll` / `WriteDacl` | Grant permissions over OU → cascade to child objects |

### AD CS & AdminSDHolder
| Object | Permission | Attack Path |
| :--- | :--- | :--- |
| **Certificate Template** | `Enroll` + `ENROLLEE_SUPPLIES_SUBJECT` | [ESC1](../ad-cs/esc1-esc4.md) |
| **Certificate Template** | `GenericAll` / `WriteDacl` / `WriteProperty` | [ESC4](../ad-cs/esc1-esc4.md) — modify template into ESC1 |
| **CA Server** | `ManageCA` / `ManageCertificates` | [ESC7](../ad-cs/esc6-esc8.md) — add officer, approve requests |
| **AdminSDHolder CN** | `GenericAll` / `WriteDacl` | [AdminSDHolder Persistence](../../persistence/acl-and-directory-persistence.md) (SDProp every 60m) |

