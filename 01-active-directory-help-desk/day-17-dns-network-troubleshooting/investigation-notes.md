
# Day 17 | DNS & Network Troubleshooting — Investigation Notes

## 1. Objective

Investigate DNS resolution, network connectivity, TCP service accessibility, and domain controller discovery within the existing corp.local Active Directory environment.

Distinguish verified connectivity from DNS configuration issues and document unresolved findings.

## 2. Technical Actions

- Verified DC01's network configuration using `ipconfig /all`.
- Tested gateway connectivity using `ping 10.10.10.1`.
- Investigated short hostname and FQDN resolution using `Resolve-DnsName`.
- Verified DNS resolution using `nslookup`.
- Examined DNS A, PTR, and LDAP SRV records.
- Inspected existing DNS zones using `Get-DnsServerZone`.
- Generated a controlled NXDOMAIN response using an intentionally nonexistent hostname.
- Compared TCP connectivity on ports 389 and 65000 using `Test-NetConnection`.
- Verified domain controller discovery using `nltest /dsgetdc:corp.local /force`.

## 3. Verified Findings

| Component | Result |
|---|---|
| Domain | corp.local |
| Domain Controller | DC01 |
| IPv4 address | 10.10.10.10 |
| Default gateway | 10.10.10.1 |
| Configured DNS servers | ::1 and 127.0.0.1 |
| Gateway connectivity | Successful, 0% packet loss |
| Short hostname PowerShell query | Server failure |
| FQDN A record | 10.10.10.10 |
| Short hostname nslookup | Successful |
| Reverse DNS lookup | Unsuccessful |
| Subnet reverse lookup zone | Absent |
| LDAP SRV record | DC01, TCP 389 |
| Controlled nonexistent hostname | NXDOMAIN |
| TCP port 389 | Accessible |
| TCP port 65000 | Connection unsuccessful |
| Domain controller discovery | Successful |

The investigation confirmed that DC01 responded to DNS queries, maintained gateway connectivity, and successfully discovered the corp.local domain controller.

## 4. Analyst Assessment

**Observation:** Gateway connectivity, FQDN resolution, LDAP SRV lookup, TCP port 389 connectivity, and domain controller discovery succeeded.

The reverse DNS lookup failed, and the corresponding subnet reverse lookup zone was absent.

**Interpretation:** The collected evidence supported functioning local forward DNS and domain controller discovery. The reverse DNS configuration was incomplete.

The unsuccessful short-name PowerShell query did not establish a general DNS outage because a subsequent explicit `nslookup` succeeded.

**Correlation:** DNS A and LDAP SRV records identified DC01, while TCP testing confirmed local port 389 accessibility.

The controlled NXDOMAIN response demonstrated that the DNS server could respond to a query for a nonexistent name.

**Initial Disposition:** Network and DNS troubleshooting completed with identified configuration gaps.

**Why:** The tests demonstrated working local connectivity and selected DNS functions while identifying unresolved reverse resolution and diagnostic differences.

No malicious activity or security incident was established.

## 5. Evidence Gaps

- The cause of the initial short-name `Resolve-DnsName` server failure was not established.
- Reverse resolution failed, and the lab subnet's reverse lookup zone was absent.
- No reverse DNS remediation was performed.
- The cause of the earlier RDP connection error `0x204` was not confirmed.
- TCP port 65000 did not accept a connection, but the underlying reason was not independently determined.
- TCP testing was performed locally on DC01, not from an independent workstation.
- Successful TCP connectivity did not establish successful LDAP authentication.
- Group Policy processing and complete Active Directory service health were not independently validated.
- No DNS configuration changes or simulated DNS service outage were performed.

These limitations restrict the conclusions to the network, DNS, and service connectivity checks actually performed.

## 6. Disposition

**Classification:** Authorized DNS and Network Troubleshooting

**Disposition:** Practical Objectives Completed — Configuration Gap Identified

**Verified Outcome:**

- DC01 network baseline confirmed.
- Gateway ICMP connectivity verified.
- Forward DNS and LDAP SRV records verified.
- Controlled NXDOMAIN response observed.
- Local TCP port 389 accessibility confirmed.
- Domain controller discovery succeeded.
- Reverse DNS configuration gap identified.

No security incident was established.

## 7. Analyst Handover

DC01 remained accessible in the corp.local environment.

The workstation-independent tests confirmed local gateway connectivity, selected DNS functions, and successful domain controller discovery.

The subnet-specific reverse lookup zone was absent, and the reverse DNS query did not return a PTR record.

The initial short-name DNS query discrepancy remains unresolved. Further investigation should compare query methods and resolver behavior before modifying DNS configuration.

No DNS remediation or infrastructure configuration changes were performed during the exercise.

Preserve the existing domain configuration and verify any future changes independently.

## 8. Next Action

Day 18 | Authentication & GPO Troubleshooting

Continue the existing roadmap by investigating authentication functionality and Group Policy behavior within the CORP Active Directory environment.
