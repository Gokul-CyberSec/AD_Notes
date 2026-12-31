# Ticket & Certificate Persistence

Summary of cryptographic persistence methods that do not modify visible group memberships.

- **[Golden Ticket](../movement/forged-tickets/golden-ticket.md):** Uses `krbtgt` AES-256 key; invalidated only after rotating `krbtgt` **twice**.
- **[Diamond / Sapphire Ticket](../movement/forged-tickets/diamond-ticket.md):** Uses `krbtgt` AES-256 key with a legitimate `AS-REQ` first for lower anomaly detection.
- **[Golden Certificate](../movement/ad-cs/golden-cert-and-key-theft.md):** Uses the exported AD CS CA private key; **survives `krbtgt` resets** until the CA certificate expires or is revoked.
- **[Shadow Credentials](../movement/acl-and-gpo/shadow-credentials.md):** Adds a key credential to `msDS-KeyCredentialLink` on a target account; survives password resets until removed.

{% hint style="info" %}
For clean remediation after an incident or lab reset, rotate `krbtgt` **twice** (waiting for AD replication between resets), inspect `msDS-KeyCredentialLink`, and audit CA certificates/keys.
{% endhint %}

