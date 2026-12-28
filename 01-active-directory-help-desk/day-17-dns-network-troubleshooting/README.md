
# Day 17 | DNS & Network Troubleshooting

## Overview

Investigated DNS resolution, network connectivity, and domain controller discovery within the existing corp.local Active Directory environment.

I verified DC01's network configuration, tested gateway connectivity, investigated forward and reverse DNS resolution, and compared TCP service accessibility.

The objective was to distinguish DNS configuration issues from connectivity failures and validate findings using direct technical evidence.

## Technical Activities

- Verified DC01's IP configuration and DNS settings.
- Confirmed gateway connectivity with zero packet loss.
- Investigated short hostname and FQDN resolution.
- Verified DNS A and LDAP SRV records.
- Identified missing reverse DNS resolution and the absence of a subnet-specific reverse lookup zone.
- Generated a controlled NXDOMAIN response using a nonexistent hostname.
- Compared TCP connectivity on ports 389 and 65000.
- Verified domain controller discovery using `nltest`.

## Evidence

### 01. Network Configuration Baseline

![Network configuration](evidence/day-17-01-network-configuration.webp)

Confirmed DC01's IPv4 address, gateway, DNS configuration, and domain suffix.

### 02. Gateway Connectivity

![Gateway connectivity](evidence/day-17-02-gateway-connectivity.webp)

Four ICMP requests to the gateway succeeded with zero packet loss.

### 03. DNS Record Investigation

![DNS record investigation](evidence/day-17-03-dns-record-investigation.webp)

Verified forward DNS and LDAP SRV records while identifying unsuccessful reverse DNS resolution.

### 04. Controlled DNS Failure

![Controlled NXDOMAIN response](evidence/day-17-04-controlled-nxdomain.webp)

The DNS server returned NXDOMAIN for an intentionally nonexistent domain hostname.

### 05. TCP Port Comparison

![TCP port connectivity](evidence/day-17-05-tcp-port-comparison.webp)

TCP port 389 accepted a connection, while port 65000 did not.

### 06. Domain Controller Discovery

![Domain controller discovery](evidence/day-17-06-domain-controller-discovery.webp)

`nltest` successfully discovered DC01 within the corp.local domain.

## Verified Outcome

Successfully completed all seven planned practical objectives involving network configuration, connectivity, DNS behavior, TCP accessibility, and domain controller discovery.

Forward DNS resolution, LDAP SRV records, gateway connectivity, and local TCP port 389 accessibility were verified.

The investigation identified missing reverse DNS resolution and the absence of a reverse lookup zone for the lab subnet.

The initial short-name DNS query failure, earlier RDP connection error, and cause of the unsuccessful port 65000 connection were not established.

Testing was performed on DC01 without independent workstation validation. No DNS remediation was performed, and no security incident was established.

## Competencies Demonstrated

- Windows Server network troubleshooting
- DNS A, PTR, and SRV record investigation
- PowerShell-based DNS diagnostics
- ICMP and TCP connectivity testing
- Active Directory domain controller discovery
- Network configuration assessment
- Evidence-based troubleshooting
- Technical findings and evidence gap documentation

## Supporting Documentation

[Investigation Notes](investigation-notes.md)
