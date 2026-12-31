# Defense Evasion & Offensive .NET Loaders

Overview of Windows PowerShell/EDR security controls covered in the CRTP syllabus and how offensive .NET tooling operates in memory.

---

## PowerShell Security Controls

- **AMSI (Antimalware Scan Interface):** Allows Defender/EDR to inspect script content in memory prior to execution.
- **Script Block Logging (Event ID `4104`):** Logs the full decoded content of executed PowerShell script blocks.
- **Constrained Language Mode (CLM):** Restricts PowerShell to a safe subset of .NET types and COM objects.

---

## Study Lab Concepts & Tools

- **Invisi-Shell:** Hooks .NET assemblies in a controlled lab session to observe AMSI and Script Block Logging behavior (`RunWithPathAsAdmin.bat` / `RunWithRegistryNonAdmin.bat`).
- **DefenderCheck:** Scans binaries or scripts against local Defender signatures to locate flagged byte offsets:
  ```cmd
  C:\AD\Tools\DefenderCheck.exe C:\AD\Tools\PowerUp.ps1
  ```
- **In-Memory .NET Assembly Loading (`Loader.exe`):** Loads C# assemblies directly into memory (`Assembly.Load`) instead of executing binaries from disk:
  ```cmd
  C:\AD\Tools\Loader.exe -path C:\AD\Tools\SafetyKatz.exe -args "sekurlsa::ekeys" "exit"
  ```

---

## Endpoint & Identity Telemetry

- **Microsoft Defender for Endpoint (MDE):** Monitors process trees, LSASS handle access (`PROCESS_VM_READ`), RPC activity, and service creation.
- **Microsoft Defender for Identity (MDI):** DC-level sensor monitoring LDAP reconnaissance patterns, DCSync RPC calls, Kerberos ticket anomalies (Golden/Silver/S4U), and NTLM relay patterns.

