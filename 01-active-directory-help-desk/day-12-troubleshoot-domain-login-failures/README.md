
# Day 12 — Troubleshoot Domain Login Failures

**Project:** 90 Days of SOC Tier 1 & Tier 2 Mastery  
**Phase:** 01 — Active Directory & Help Desk  
**Environment:** CORP Active Directory Lab  
**Status:** Completed

## Overview

Investigated a broken computer secure channel between WIN11-CLIENT and the corp.local domain.

Although the workstation successfully discovered DC01, its secure channel verification failed. I repaired the trust relationship, independently verified the result, and correlated successful Kerberos authentication with domain controller security telemetry.

## Technical Activities

- Verified local workstation access and network configuration.
- Confirmed successful domain controller discovery.
- Identified and confirmed a broken computer secure channel.
- Repaired the secure channel using PowerShell.
- Independently validated the repair.
- Verified alternate domain user authentication.
- Examined Kerberos Ticket Granting Ticket evidence.
- Correlated authentication activity with DC01 Security Event ID 4768.

## Evidence

### 01. Domain Controller Discovery

![Domain controller discovery](evidence/day-12-03-domain-controller-discovery.png)

Confirmed that WIN11-CLIENT successfully discovered DC01.

### 02. Secure Channel Failure

![Secure channel failure](evidence/day-12-04-secure-channel-failure.png)

The secure channel test returned `False` despite successful domain controller discovery.

### 03. Secure Channel Repair

![Secure channel repair](evidence/day-12-06-secure-channel-repair.png)

Repaired the computer secure channel using PowerShell.

### 04. Independent Repair Validation

![Secure channel validation](evidence/day-12-07-secure-channel-validation.png)

An independent secure channel test returned `True`.

### 05. Domain User Authentication

![Domain user authentication](evidence/day-12-08-domain-user-authentication.png)

Verified successful process execution under `CORP\jsmith`.

### 06. Kerberos Authentication

![Kerberos authentication verification](evidence/day-12-09-kerberos-authentication-verification.png)

Confirmed a Kerberos Ticket Granting Ticket for `jsmith@CORP.LOCAL`.

### 07. Domain Controller Event Correlation

![Kerberos Event 4768 correlation](evidence/day-12-11-kerberos-event-4768-correlation.png)

Located successful Event ID 4768 on DC01, supporting the workstation authentication evidence.

## Verified Outcome

The computer secure channel was successfully restored and independently validated.

Alternate domain user authentication succeeded, with supporting Kerberos evidence from WIN11-CLIENT and DC01.

**Classification:** Technical Domain Trust Failure  
**Disposition:** Successfully Remediated  
**Underlying Cause:** Not established  
**Malicious Activity:** Not established

## Competencies Demonstrated

- Active Directory authentication troubleshooting
- Domain controller discovery and verification
- Computer secure channel diagnostics
- PowerShell-based remediation
- Kerberos authentication analysis
- Windows Security Event ID 4768 correlation
- Evidence-based investigation and validation
- Technical incident documentation

## Supporting Documentation

[Investigation Notes](investigation-notes.md) — Detailed technical findings, analyst assessment, evidence correlation, limitations and handover.
