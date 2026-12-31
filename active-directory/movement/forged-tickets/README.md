# Forged Tickets Overview

| Ticket | Signing Secret | KDC Contacted? | Scope | Key OPSEC Note |
| :--- | :--- | :---: | :--- | :--- |
| **[Golden Ticket](golden-ticket.md)** | `krbtgt` hash / AES256 | No (offline) | Entire Domain | Forged TGT with no prior `AS-REQ` (4768); high MDI detection |
| **[Silver Ticket](silver-ticket.md)** | Target Service hash / AES256 | No (offline) | Single Service / Host | Stealthier; never touches DC (`4769` absent), but lacks PAC validation if PAC checked |
| **[Diamond Ticket](diamond-ticket.md)** | `krbtgt` AES256 + real TGT | Yes (legit `AS-REQ`) | Entire Domain | Modifies PAC of a real TGT—avoids "TGT without AS-REQ" alerts |
| **[Sapphire Ticket](diamond-ticket.md#sapphire-ticket-note)** | `krbtgt` AES256 + S4U2Self PAC | Yes (legit `AS-REQ` + `S4U`) | Entire Domain | Replaces PAC with a real KDC-signed PAC via S4U2Self—highest stealth |

