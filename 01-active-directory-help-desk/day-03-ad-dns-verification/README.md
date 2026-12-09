# Day 03 | Active Directory Domain Services and DNS Verification

## Overview

Verified the core Active Directory and DNS services supporting my corp.local domain on DC01.

The exercise established an operational baseline and investigated an unexpected secure channel verification error.

## Technical Activities

- Verified NTDS, DNS, Netlogon and KDC service status.
- Inspected DNS client configuration.
- Validated hostname resolution and LDAP SRV records.
- Tested domain controller discovery using nltest.
- Investigated error 1355 using targeted dcdiag diagnostics.

## Evidence

### 01. Core Services

![Core services](evidence/day-03-core-services.png)

NTDS and DNS services running.

### 02. DNS Client Configuration

![DNS configuration](evidence/day-03-dns-client-configuration.png)

Local DNS configured through 127.0.0.1.

### 03. Hostname Resolution

![Hostname resolution](evidence/day-03-hostname-resolution.png)

DC01 resolved to 10.10.10.10.

### 04. LDAP SRV Record

![LDAP SRV record](evidence/day-03-ldap-srv-record.png)

Expected domain controller target returned on port 389.

### 05. Domain Controller Discovery

![Domain controller discovery](evidence/day-03-domain-controller-discovery.png)

DC01 successfully discovered.

### 06. Secure Channel Error

![Secure channel error](evidence/day-03-secure-channel-error.png)

Secure channel verification returned error 1355.

### 07. Netlogon Service

![Netlogon service](evidence/day-03-netlogon-service.png)

Netlogon confirmed running.

### 08. Advertising Diagnostics

![Advertising diagnostics](evidence/day-03-advertising-diagnostics.png)

Connectivity and Advertising tests passed.

### 09. DNS Diagnostics

![DNS diagnostics](evidence/day-03-dns-diagnostics.png)

Targeted DNS diagnostics passed.

### 10. Kerberos KDC Service

![KDC service](evidence/day-03-kdc-service.png)

Kerberos KDC service confirmed running.

## Verified Outcome

Core services, DNS resolution, domain controller discovery and targeted diagnostics were verified.

The cause of error 1355 remained unresolved. No configuration changes were performed.

## Competencies Demonstrated

- Active Directory service verification
- DNS troubleshooting
- Domain controller diagnostics
- PowerShell administration
- Evidence based troubleshooting

## Supporting Documentation

[Investigation Notes](investigation-notes.md)
