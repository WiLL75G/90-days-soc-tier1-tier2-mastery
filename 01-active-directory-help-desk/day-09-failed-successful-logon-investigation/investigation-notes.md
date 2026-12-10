# Day 09 | Failed and Successful Logon Investigation

**Activity:** Authentication event analysis and correlation  
**Environment:** WIN11-CLIENT, Windows 11, corp.local  
**Account:** CORP\jsmith  
**Tools:** Windows Event Viewer  
**Log Source:** Windows Security

## 1. Objective

Investigate failed and successful authentication events associated with an existing employee account and determine whether the recorded activity matches the controlled lab exercise.

## 2. Technical Actions

- Examined Security log access restrictions.
- Accessed the Security log through an elevated administrator session.
- Filtered Event IDs 4625 and 4624.
- Inspected authentication failure codes and logon types.
- Correlated employee authentication events.
- Excluded unrelated SYSTEM service activity.

## 3. Verified Findings

Recorded event date: 2026-10-22.

| Event Time | Event ID | Account | Logon Type |
|---|---|---|---|
| 03:29:46 | 4625 | CORP\jsmith | 2 |
| 03:29:54 | 4624 | CORP\jsmith | 11 |
| 03:49:44 | 4624 | NT AUTHORITY\SYSTEM | 5 |

| Attribute | Recorded Value |
|---|---|
| Failure status | 0xC000006D |
| Failure substatus | 0xC000006A |
| Failure source address | 127.0.0.1 |
| Successful logon ID | 0x1ACC865 |
| Correlation interval | 8 seconds |

Four failed logon records appeared. One was investigated in detail.

## 4. Analyst Assessment

The incorrect password failure was followed by successful cached interactive authentication for the same account and endpoint.

The SYSTEM event was excluded because its account identity and service logon context differed.

The correlated sequence matched controlled lab activity. T1110 and T1078 were not established as adversary activity.

## 5. Evidence Gaps

- Three additional failed logon records were not investigated.
- Audit configuration lacks dedicated referenced evidence.
- The access denied screenshot does not independently identify the user.
- Domain controller availability, Kerberos activity and SIEM detection were not validated.

## 6. Disposition

Expected authorized authentication activity. No security incident or credential compromise established.

No remediation required.

## 7. Analyst Handover

Preserve existing accounts and privilege restrictions.

Correlate future authentication failures with endpoint and domain controller telemetry before concluding brute force or account compromise.

Cached authentication alone does not establish domain controller unavailability.

## 8. Next Action

Continue with Day 10: Password Resets & Account Unlocks.

