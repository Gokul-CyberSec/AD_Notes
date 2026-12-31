# Active Directory Certificate Services (AD CS)

AD CS provides Public Key Infrastructure (PKI) inside Active Directory. Misconfigured certificate templates, CA permissions, or web enrollment endpoints allow unintended certificate issuance and identity impersonation via **PKINIT**.

---

## ESC Vulnerability Overview

| ID | Summary | Category |
| :--- | :--- | :--- |
| **ESC1** | Client Auth EKU + `ENROLLEE_SUPPLIES_SUBJECT` + no approval + low-priv enroll | Template |
| **ESC2** | Any Purpose EKU / no EKU + low-priv enroll | Template |
| **ESC3** | Enrollment Agent EKU (`Certificate Request Agent`) | Template |
| **ESC4** | Vulnerable ACL (`WriteDacl`/`GenericAll`/`WriteProperty`) on template | Template ACL |
| **ESC6** | `EDITF_ATTRIBUTESUBJECTALTNAME2` flag enabled on CA | CA Flag |
| **ESC7** | `ManageCA` or `ManageCertificates` rights on CA | CA ACL |
| **ESC8** | HTTP Web Enrollment (`/certsrv/certfnsh.asp`) without EPA | NTLM Relay |
| **ESC11** | ICPR RPC enrollment without packet privacy (`IF_ENFORCEENCRYPTICERTREQUEST` off) | NTLM Relay |

See [ESC1–ESC4](esc1-esc4.md), [ESC6–ESC8 & ESC11](esc6-esc8.md), and [Golden Certificate & CA Key Theft](golden-cert-and-key-theft.md).
After obtaining a `.pfx` certificate, authenticate via [Pass-the-Certificate (PKINIT & UnPAC-the-Hash)](../auth-attacks/pass-the-cert.md).

