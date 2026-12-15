
# Day 12 | Troubleshoot Domain Login Failures

## Overview

Investigated a broken computer secure channel between WIN11-CLIENT and the corp.local domain.

Although the workstation successfully discovered DC01, the secure channel verification failed. I repaired the trust relationship, independently validated the repair, and correlated successful Kerberos authentication with domain controller security telemetry.

## Technical Activities

- Verified local workstation access and network configuration.
- Confirmed successful domain controller discovery.
- Identified and confirmed the broken computer secure channel.
- Repaired the secure channel using PowerShell.
- Independently validated the remediation.
- Verified alternate domain user authentication.
- Examined Kerberos Ticket Granting Ticket evidence.
- Correlated workstation authentication with DC01 Security Event ID 4768.

## Evidence

### 01. Domain Controller Discovery

![Domain controller discovery](evidence/day-12-03-domain-controller-discovery.png)

WIN11-CLIENT successfully discovered DC01.

### 02. Secure Channel Failure

![Secure channel failure](evidence/day-12-04-secure-channel-failure.png)

The secure channel test returned `False` despite successful domain controller discovery.

### 03. Secure Channel Repair

![Secure channel repair](evidence/day-12-06-secure-channel-repair.png)

The PowerShell repair operation returned `True`.

### 04. Independent Repair Validation

![Secure channel validation](evidence/day-12-07-secure-channel-validation.png)

An independent secure channel test returned `True`, confirming the repair.

### 05. Domain User Authentication

![Domain user authentication](evidence/day-12-08-domain-user-authentication.png)

Verified successful process execution under `CORP\jsmith`.

### 06. Kerberos Authentication

![Kerberos authentication verification](evidence/day-12-09-kerberos-authentication-verification.png)

Confirmed a Kerberos Ticket Granting Ticket for `jsmith@CORP.LOCAL`.

### 07. Domain Controller Event Correlation

![Kerberos Event 4768 correlation](evidence/day-12-11-kerberos-event-4768-correlation.png)

Located successful Event ID 4768 on DC01, supporting the workstation Kerberos authentication evidence.

## Verified Outcome

The computer secure channel was successfully restored and independently validated.

Alternate domain user authentication succeeded, supported by correlated Kerberos evidence from WIN11-CLIENT and DC01.

The underlying cause of the trust failure was not established. No malicious activity was identified.

## Competencies Demonstrated

- Active Directory authentication troubleshooting
- Domain controller discovery
- Computer secure channel diagnostics and remediation
- PowerShell troubleshooting
- Kerberos authentication verification
- Windows Security Event ID 4768 correlation
- Cross-system evidence correlation
- Evidence-based incident documentation

## Supporting Documentation

[Investigation Notes](investigation-notes.md)
