
# Day 12 | Troubleshoot Domain Login Failures — Investigation Notes

## 1. Objective

Investigate a domain authentication failure affecting WIN11-CLIENT, identify the affected component, restore functionality, and independently verify the corrective action.

Correlate workstation authentication evidence with domain controller security telemetry.

## 2. Technical Actions

- Verified local access using `whoami`.
- Confirmed network and DNS configuration using `ipconfig /all`.
- Located DC01 using `nltest /dsgetdc:corp.local /force`.
- Tested the computer secure channel using `Test-ComputerSecureChannel -Verbose`.
- Repeated the failed test in an elevated PowerShell session.
- Examined Windows System logs for relevant NETLOGON events.
- Repaired the secure channel using PowerShell and authorized administrator credentials.
- Independently repeated secure channel verification.
- Tested alternate domain authentication using `runas /user:CORP\jsmith cmd.exe`.
- Verified the domain process identity using `whoami`.
- Examined the Kerberos ticket cache using `C:\Windows\Sysnative\klist.exe`.
- Verified Kerberos Authentication Service auditing on DC01.
- Correlated the Kerberos ticket with Security Event ID 4768.

## 3. Verified Findings

| Verification | Result |
|---|---|
| Local workstation access | Successful |
| Network configuration | Matched baseline |
| Domain controller discovery | Successful |
| Initial secure channel test | `False` |
| Elevated secure channel test | `False` |
| Secure channel repair | `True` |
| Independent validation | `True` |
| Alternate domain authentication | Successful |
| Kerberos Ticket Granting Ticket | Confirmed |
| DC01 Event ID 4768 | Successful authentication |

The Kerberos ticket and Event ID 4768 matched on account, authentication timestamp, ticket service, encryption type, and workstation address.

## 4. Analyst Assessment

**Observation:** WIN11-CLIENT successfully discovered DC01, but its computer secure channel was broken.

**Interpretation:** The evidence identified a computer domain trust failure rather than an obvious network or DNS configuration problem.

**Correlation:** After remediation, the secure channel returned `True`, domain account process execution succeeded, and matching Kerberos authentication evidence was observed on WIN11-CLIENT and DC01.

**Initial Disposition:** Technical Domain Trust Failure — Successfully Remediated.

**Why:** The conclusion was supported by the initial failure, successful repair, independent validation, and correlated authentication evidence.

**Security Assessment:** Malicious activity was not established. No MITRE ATT&CK technique was assigned.

## 5. Evidence Gaps

- The underlying cause of the secure channel failure was not established.
- A computer account password mismatch was not independently verified.
- The initial NETLOGON event search was incomplete.
- A full Windows desktop sign-in was not tested.
- Authentication recovery for every domain user was not verified.
- Post-restart secure channel persistence was not tested.

The initial event search contained a duplicated event ID and omitted Event ID 5719. Therefore, the absence of matching events in that search does not establish that relevant telemetry was unavailable.

## 6. Disposition

**Classification:** Technical Computer Domain Trust Failure

**Disposition:** Successfully Remediated

**Verified Result:** The computer secure channel was restored. Independent validation succeeded, and alternate domain authentication was supported by correlated Kerberos evidence.

**Underlying Cause:** Unverified

**Malicious Activity:** Not established

## 7. Analyst Handover

**Case ID:** INC-012  
**Affected Asset:** WIN11-CLIENT  
**Domain Controller:** DC01  
**Domain:** corp.local

The demonstrated computer secure channel failure was successfully resolved.

If the issue recurs, investigate the computer account state, NETLOGON telemetry, and circumstances surrounding the trust failure before repeating remediation.

Preserve the existing domain configuration, users, groups, and organizational units.

## 8. Next Action

Day 13 | Create and Apply Group Policy Objects

Continue the existing SOC mastery roadmap while maintaining the established evidence and documentation standards.
