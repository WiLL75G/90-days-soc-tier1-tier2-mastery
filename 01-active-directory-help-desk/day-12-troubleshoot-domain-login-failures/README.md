
# Day 12 | Troubleshoot Domain Login Failures

## Overview

Investigated a broken computer secure channel between WIN11-CLIENT and the corp.local domain.

Although the workstation successfully discovered DC01, its secure channel verification failed. I repaired the trust relationship, independently verified the result, and correlated Kerberos authentication evidence from WIN11-CLIENT and DC01.

## Technical Activities

- Verified local workstation access, network configuration, and domain controller discovery.
- Identified a broken computer secure channel with PowerShell.
- Repaired the secure channel using authorized administrator credentials.
- Independently verified that the repaired secure channel was functioning.
- Verified alternate domain user authentication under `CORP\jsmith`.
- Examined a Kerberos Ticket Granting Ticket and correlated it with DC01 Security Event ID 4768.

## Evidence

### 01. Domain Controller Discovery

![Domain controller discovery](evidence/day-12-03-domain-controller-discovery.png)

WIN11-CLIENT successfully located DC01, despite the later secure channel failure.

### 02. Secure Channel Failure

![Secure channel failure](evidence/day-12-04-secure-channel-failure.png)

`Test-ComputerSecureChannel -Verbose` returned `False`.

### 03. Secure Channel Repair

![Secure channel repair](evidence/day-12-06-secure-channel-repair.png)

The PowerShell repair operation reported success.

### 04. Independent Repair Validation

![Secure channel validation](evidence/day-12-07-secure-channel-validation.png)

An independent test without the repair parameter returned `True`.

### 05. Kerberos Authentication

![Kerberos authentication verification](evidence/day-12-09-kerberos-authentication-verification.png)

The ticket cache showed a Kerberos Ticket Granting Ticket for `jsmith@CORP.LOCAL`.

### 06. Domain Controller Event Correlation

![Kerberos Event 4768 correlation](evidence/day-12-11-kerberos-event-4768-correlation.png)

DC01 recorded a matching successful Event ID 4768 for the domain test account.

## Verified Outcome

The broken computer secure channel was successfully repaired and independently validated. Alternate domain account authentication succeeded, supported by Kerberos evidence from the workstation and DC01.

The underlying cause of the trust failure was not established, and the collected evidence did not establish malicious activity.

## Competencies Demonstrated

- Active Directory authentication troubleshooting
- Computer secure channel diagnosis and remediation
- PowerShell troubleshooting and independent validation
- Kerberos authentication evidence analysis
- Windows Security Event ID 4768 correlation
- Evidence-based technical documentation

## Supporting Documentation

[Investigation Notes](investigation-notes.md)


