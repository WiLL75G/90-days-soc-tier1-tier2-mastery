
# Day 09 | Investigation Notes

**Project:** 90 Days of SOC Tier 1 & Tier 2 Mastery

**Phase:** 01 Active Directory & Help Desk

**Exercise:** Failed and Successful Logon Investigation

**Status:** Hands-on complete

**Domain:** `corp.local`

**Investigation type:** Authentication event analysis and correlation

## 1. Investigation Objective

Investigate failed and successful authentication events associated with an existing Active Directory employee account.

Determine whether the recorded activity matches the controlled authentication exercise.

This was an authorized home-lab exercise, not a production security incident.

## 2. Environment and Scope

| Component | Details |
| --- | --- |
| Hypervisor | Proxmox VE |
| Domain controller | DC01 |
| Server OS | Windows Server 2022 |
| Domain | `corp.local` |
| Endpoint | WIN11-CLIENT |
| Target account | `CORP\jsmith` |
| Investigation tool | Windows Event Viewer |
| Log source | Windows Security |

## 3. Initial Baseline

The employee account was created and successfully tested during Day 08.

Success and Failure logon auditing was verified.

Standard user access to the Security log was restricted.

An elevated administrator session was used for event inspection.

## 4. Investigation Hypotheses

### Hypothesis 1: Failed Authentication

The failed logon may represent an incorrect password entered during the controlled exercise.

### Hypothesis 2: Successful Authentication

The subsequent successful logon may belong to the same employee account.

### Hypothesis 3: Authentication Context

Different logon types and account identities may distinguish employee authentication from unrelated system activity.

## 5. Investigation Timeline

| Local Event Time | Event ID | Account | Logon Type |
| --- | --- | --- | --- |
| 03:29:46 | 4625 | `CORP\jsmith` | 2 |
| 03:29:54 | 4624 | `CORP\jsmith` | 11 |
| 03:49:44 | 4624 | `NT AUTHORITY\SYSTEM` | 5 |

**Date:** 2026-10-22

### Activity 01: Security Log Access

Standard user access was denied.

Elevated administrator access was successful.

### Activity 02: Failed Logon Analysis

Filtered Event ID 4625 and observed four failed logon records.

The selected employee event contained substatus `0xC000006A`, indicating an incorrect password.

### Activity 03: Successful Logon Analysis

Identified Event ID 4624 for `CORP\jsmith` with Logon Type 11, indicating cached interactive authentication.

### Activity 04: Service Logon Differentiation

Identified an unrelated SYSTEM service logon using Logon Type 5.

Excluded it from the employee authentication correlation.

## 6. Key Finding: Failed and Successful Authentication

**Finding ID:** `DAY09-F01`

**Affected identity:** `CORP\jsmith`

**Failure status:** `0xC000006D`

**Failure substatus:** `0xC000006A`

**Source address:** `127.0.0.1`

**Successful logon ID:** `0x1ACC865`

**Correlation interval:** 8 seconds.

The investigated failed logon was followed by successful cached interactive authentication for the same account and endpoint.

## 7. Observation, Interpretation, Correlation, Disposition, Why

### Observation

A failed interactive logon was followed eight seconds later by a successful cached interactive logon.

### Interpretation

The failure indicated an incorrect password.

The subsequent event indicated successful cached authentication.

### Correlation

Compared account identity, endpoint, timestamps, logon types, and authentication results.

### Initial Disposition

Expected controlled lab activity.

### Why

The observed events aligned with the documented authentication exercise.

No supporting evidence established malicious activity.

## 8. SOC Detection and Investigation Relevance

| Event ID | Investigation Relevance |
| --- | --- |
| 4625 | Failed logon |
| 4624 | Successful logon |
| 4740 | Account lockout |
| 4768 | Kerberos authentication ticket requested |
| 4771 | Kerberos pre-authentication failure |

Events 4624 and 4625 were investigated.

The remaining event IDs are future investigation references and were not validated during Day 09.

MITRE ATT&CK T1110 and T1078 remain relevant investigation considerations, not confirmed detections.

## 9. Authentication Versus Authorization

The employee successfully authenticated but could not access the protected Windows Security log.

Successful authentication did not establish administrative authorization.

Existing privilege restrictions were preserved.

## 10. Evidence Reviewed

- Security log access restriction.
- Filtered failed logon records.
- Incorrect-password authentication failure.
- SYSTEM service authentication.
- Successful cached interactive authentication.

Original evidence is maintained separately.

## 11. Evidence Gaps and Limitations

**Verified:**

- Security log access restrictions.
- Success and Failure logon auditing.
- Failed and successful employee authentication.
- Eight-second event correlation.
- Service logon differentiation.

**Not verified:**

- Domain controller availability.
- Kerberos event correlation.
- Complete account authentication history.
- SIEM detection or alert generation.

Cached interactive authentication alone does not establish a domain controller outage.

## 12. Final Investigation Disposition

**Classification:** Authorized authentication exercise.

**Result:** Completed.

**Confirmed malicious activity:** None.

**Confirmed security incident:** None.

**Remediation required:** No.

The investigated authentication events were consistent with expected lab activity.

## 13. Analyst Handoff

1. Preserve the original authentication evidence.
2. Maintain existing employee accounts and auditing settings.
3. Preserve standard user privilege restrictions.
4. Avoid unsupported conclusions about brute force or account compromise.
5. Continue with the approved account access restoration exercise.

**Next exercise:** Day 10 | Password Resets & Account Unlocks.


