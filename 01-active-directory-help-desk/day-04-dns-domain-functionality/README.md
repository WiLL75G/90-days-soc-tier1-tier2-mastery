# Day 04 | DNS and Domain Functionality

## Overview

Extended the Day 03 Active Directory and DNS baseline to WIN11-CLIENT in my corp.local home lab.

The objective was to verify workstation network configuration, DNS resolution, domain controller discovery and domain secure channel functionality.

## Technical Activities

- Inspected workstation network configuration using `ipconfig /all`.
- Verified DC01 as the configured DNS server.
- Tested hostname resolution using `Resolve-DnsName`.
- Verified domain controller discovery using `nltest`.
- Tested workstation trust using `Test-ComputerSecureChannel`.

## Evidence

### 01. Workstation Network Configuration

![Network configuration](evidence/day-04-win11-network-configuration.png)

Workstation IP: 10.10.10.20. DNS server: 10.10.10.10.

### 02. DNS Hostname Resolution

![DNS resolution](evidence/day-04-win11-dns-resolution.png)

Successfully resolved dc01.corp.local to 10.10.10.10.

### 03. Domain Controller Discovery

![Domain controller discovery](evidence/day-04-win11-dc-discovery.png)

WIN11-CLIENT successfully discovered DC01.

### 04. Domain Secure Channel

![Secure channel verification](evidence/day-04-win11-secure-channel.png)

Secure channel verification returned True.

## Verified Outcome

Confirmed client side DNS resolution, domain controller discovery and workstation secure channel functionality without modifying the existing configuration.

The successful workstation result did not resolve or explain the Day 03 error 1355. Fresh user authentication and Group Policy processing remained untested.

## Competencies Demonstrated

- Windows network configuration analysis
- DNS troubleshooting
- Active Directory domain discovery
- Computer account trust verification
- Evidence based technical troubleshooting

## Supporting Documentation

[Investigation Notes](investigation-notes.md)
