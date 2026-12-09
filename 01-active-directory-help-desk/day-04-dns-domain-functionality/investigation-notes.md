# Day 04 | DNS and Domain Functionality

**Case ID:** SOC-AD-D04-001  
**Activity:** Read only workstation verification  
**Environment:** WIN11-CLIENT, Windows 11, corp.local  
**Domain Controller:** DC01  
**Tools:** PowerShell, ipconfig, nltest

## 1. Objective

Extend the Day 03 domain controller baseline by verifying workstation network configuration, DNS resolution, domain controller discovery and domain secure channel functionality.

## 2. Technical Actions

Executed the following commands on WIN11-CLIENT:

```powershell
ipconfig /all
Resolve-DnsName dc01.corp.local
nltest /dsgetdc:corp.local
Test-ComputerSecureChannel -Verbose
```

The initial network configuration check was mistakenly executed on DC01. The hostname identified the incorrect execution context. The check was repeated on WIN11-CLIENT.

## 3. Verified Findings

| Component | Result |
|---|---|
| Workstation IPv4 | 10.10.10.20 |
| Subnet mask | 255.255.255.0 |
| Default gateway | 10.10.10.1 |
| DNS server | 10.10.10.10 |
| DNS suffix | corp.local |
| DHCP | Disabled |
| DC01 DNS resolution | 10.10.10.10 |
| DNS TTL | 3600 seconds |
| Domain controller discovery | Successful |
| Workstation secure channel | True |

## 4. Analyst Assessment

All four workstation checks succeeded, supporting client side DNS resolution, domain discovery and computer trust functionality.

Day 03 error 1355 occurred on DC01 using a different command. The successful workstation test provides additional context but does not establish the cause or resolution of that error.

## 5. Evidence Gaps

- Fresh interactive domain authentication not tested.
- Kerberos ticket issuance not verified.
- Group Policy processing and file share access not validated.
- Day 03 error 1355 remains unexplained.

## 6. Disposition

Planned workstation verification completed successfully. No configuration changes or secure channel repairs performed. No security incident established.

Confidence: High within the scope of the recorded checks.

## 7. Analyst Handover

Use this baseline when investigating future workstation authentication or domain connectivity failures.

Validate network configuration, DNS resolution, domain discovery and secure channel status before concluding that domain trust is broken.

Confirm the execution context before interpreting diagnostic results.

## 8. Next Action

Continue with Day 05: Forests, Domains & Organizational Units.
