# Day 03 | Active Directory Domain Services and DNS Verification

**Case ID:** SOC-AD-D03-001  
**Activity:** Read only infrastructure verification  
**Environment:** DC01, Windows Server 2022, corp.local  
**IP Address:** 10.10.10.10  
**Tools:** PowerShell, nltest, dcdiag

## 1. Objective

Verify core Active Directory services, DNS functionality and domain controller discovery. Investigate unexpected diagnostic results without modifying the existing configuration.

## 2. Technical Actions

Executed the following commands on DC01:

```powershell
Get-Service NTDS,DNS | Select-Object Name,Status,StartType
Get-DnsClientServerAddress -AddressFamily IPv4
Resolve-DnsName dc01.corp.local
Resolve-DnsName _ldap._tcp.dc._msdcs.corp.local -Type SRV
nltest /dsgetdc:corp.local
nltest /sc_verify:corp.local
Get-Service Netlogon | Select-Object Name,Status,StartType
dcdiag /test:Advertising
dcdiag /test:DNS
Get-Service Kdc | Select-Object Name,Status,StartType
```

## 3. Verified Findings

| Component | Result |
|---|---|
| NTDS, DNS, Netlogon, KDC | Running, Automatic |
| Configured DNS server | 127.0.0.1 |
| DNS A record | 10.10.10.10 |
| DNS AAAA record | fe80::b4f9:f7e3:2e86:4435 |
| LDAP SRV target | dc01.corp.local |
| SRV port, priority, weight | 389, 0, 100 |
| Domain controller discovery | Successful |
| Connectivity diagnostic | Passed |
| Advertising diagnostic | Passed |
| DNS diagnostics | Passed |
| Secure channel verification | Failed |

Secure channel verification returned:

```text
I_NetLogonControl failed: Status = 1355 0x54b ERROR_NO_SUCH_DOMAIN
```

## 4. Analyst Assessment

Successful DNS resolution, domain discovery and targeted diagnostics did not support a broad failure of the tested domain services.

Netlogon was running. The secure channel error occurred on DC01, not the member workstation.

The root cause remained unknown. Successful diagnostics did not establish that the error was resolved.

## 5. Evidence Gaps

- Member workstation secure channel not verified.
- Fresh domain authentication and Kerberos ticket issuance not tested.
- Group Policy and replication health not validated.
- Error 1355 root cause undetermined.

## 6. Disposition

Planned verification completed with one unresolved diagnostic discrepancy. No configuration changes, service restarts or remediation performed. No security incident established.

## 7. Analyst Handover

Verify the Windows 11 member workstation secure channel during an appropriate future exercise. Record the execution context and compare results against the DC01 findings.

Avoid configuration changes without supporting evidence.

## 8. Next Action

Continue with Day 04: DNS and Domain Functionality.
