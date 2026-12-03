

# Day 09 | Failed and Successful Logon Investigation

**Project:** 90 Days of SOC Tier 1 & Tier 2 Mastery

**Phase:** 01 Active Directory & Help Desk

**Status:** Hands-on complete

**Lab domain:** `corp.local`

## Objective

Investigate failed and successful Windows authentication events within the existing Active Directory home lab.

Examine authentication failures, successful logons, Windows logon types, and Security log access restrictions.

Correlate authentication events using recorded evidence and distinguish expected user activity from potentially suspicious behavior.

## Lab Environment

| Component | Configuration |
| --- | --- |
| Hypervisor | Proxmox VE |
| Domain controller | DC01 |
| Server OS | Windows Server 2022 |
| Domain | `corp.local` |
| Endpoint | WIN11-CLIENT |
| Endpoint FQDN | `win11-client.corp.local` |
| Client OS | Windows 11 |
| Employee | John Smith |
| Test account | `CORP\jsmith` |
| Department | HumanResources |
| Investigation tool | Windows Event Viewer |
| Log source | Windows Security |
| Logon auditing | Success and Failure |

## Practical Work Performed

### 1. Existing Employee Account

Reused the John Smith employee account created during Day 08.

- Username: `jsmith`
- Domain: `CORP`
- Department: HumanResources
- Security group: `GG_HR_Users`

No additional employee account was created.

### 2. Windows Security Log Access

Attempted to access the Windows Security log from a standard user session.

Access was denied.

Subsequently accessed the Security log through an elevated administrator session.

**Verified results:**

- Standard user access was restricted.
- Elevated administrator access was successful.
- Existing employee privilege restrictions were preserved.

This demonstrated the distinction between authentication and authorization.

### 3. Logon Auditing Verification

Verified that successful and failed logon activity was being audited.

| Audit Setting | Status |
| --- | --- |
| Logon Success | Enabled |
| Logon Failure | Enabled |

The verified auditing configuration supported the authentication investigation.

### 4. Failed Logon Investigation

Filtered the Windows Security log for Event ID 4625.

Four failed logon records appeared in the filtered results.

Selected one failed authentication event associated with `CORP\jsmith` for detailed analysis.

| Event Field | Recorded Value |
| --- | --- |
| Event ID | 4625 |
| Account | `CORP\jsmith` |
| Computer | `win11-client.corp.local` |
| Date | 2026-10-22 |
| Local event time | 03:29:46 |
| Logon type | 2 |
| Status | `0xC000006D` |
| Substatus | `0xC000006A` |
| Source network address | `127.0.0.1` |

**Interpretation:**

- Logon Type 2 represents interactive authentication.
- Status `0xC000006D` indicates a logon failure.
- Substatus `0xC000006A` indicates an incorrect password.
- `127.0.0.1` represents the local loopback address.

The selected event was consistent with the controlled incorrect-password authentication exercise.

### 5. SYSTEM Service Logon Investigation

During the successful logon investigation, identified an unrelated Event ID 4624 belonging to the SYSTEM account.

| Event Field | Recorded Value |
| --- | --- |
| Event ID | 4624 |
| Account | `NT AUTHORITY\SYSTEM` |
| Local event time | 03:49:44 |
| Logon type | 5 |
| Authentication context | Service logon |

Logon Type 5 represents a service logon.

This event was excluded from the employee authentication correlation because the account identity and authentication context were different.

### 6. Successful Employee Logon Investigation

Identified the successful authentication event associated with John Smith.

| Event Field | Recorded Value |
| --- | --- |
| Event ID | 4624 |
| Account | `CORP\jsmith` |
| Computer | `win11-client.corp.local` |
| Date | 2026-10-22 |
| Local event time | 03:29:54 |
| Logon type | 11 |
| Logon ID | `0x1ACC865` |

**Interpretation:**

Logon Type 11 represents cached interactive authentication.

The successful event belonged to the same employee account and workstation as the investigated failed authentication event.

Cached interactive authentication alone does not establish that the domain controller was unavailable.

### 7. Authentication Event Correlation

Compared the failed and successful employee authentication events.

| Field | Failed Logon | Successful Logon |
| --- | --- | --- |
| Event ID | 4625 | 4624 |
| Account | `CORP\jsmith` | `CORP\jsmith` |
| Endpoint | WIN11-CLIENT | WIN11-CLIENT |
| Local event time | 03:29:46 | 03:29:54 |
| Logon type | 2 | 11 |
| Result | Failure | Success |
| Context | Interactive | Cached interactive |

**Correlation interval:** 8 seconds.

The correlation was based on account identity, endpoint, timestamps, logon types, and authentication results.

The eight-second interval represents the difference between the recorded event timestamps, not the total investigation duration.

### 8. SOC Investigation Reasoning

**Observation:** A failed interactive logon was followed eight seconds later by a successful cached interactive logon.

**Interpretation:** The failed event indicated an incorrect password. The subsequent event indicated successful cached authentication.

**Correlation:** Both events belonged to the same employee account and workstation.

**Initial disposition:** Expected controlled lab activity.

**Why:** The recorded events aligned with the documented authentication exercise. No supporting evidence established malicious activity.

## Evidence

All screenshots below were collected from my actual Active Directory home lab during Day 09.

### Evidence 01: Windows Security Log Access Denied

![Windows Security log access denied](evidence/day-09-01-security-log-access-denied.png)

**Observation:** Windows displayed an access-denied message when access to the Security log was attempted.

The screenshot establishes the displayed restriction. The standard user context comes from the documented lab activity.

### Evidence 02: Filtered Failed Logon Events

![Filtered Windows Event 4625 records](evidence/day-09-02-filtered-failed-logons.png)

**Observation:** The filtered Windows Security log displayed four Event ID 4625 records.

One specific employee authentication failure was selected for detailed investigation.

### Evidence 03: Event 4625 Failure Details

![Event 4625 incorrect password details](evidence/day-09-03-event-4625-failure-details.png)

**Observation:** The selected event displayed `CORP\jsmith`, Logon Type 2, status `0xC000006D`, substatus `0xC000006A`, and source address `127.0.0.1`.

The failure substatus indicated an incorrect password.

### Evidence 04: Event 4624 SYSTEM Service Logon

![Event 4624 SYSTEM service logon](evidence/day-09-04-event-4624-system-service-logon.png)

**Observation:** The successful authentication event belonged to `NT AUTHORITY\SYSTEM` and used Logon Type 5.

This was a separate service authentication event, not the target employee logon.

### Evidence 05: Event 4624 John Smith Cached Interactive Logon

![Event 4624 John Smith cached interactive logon](evidence/day-09-05-event-4624-jsmith-cached-logon.png)

**Observation:** The successful authentication event belonged to `CORP\jsmith` and used Logon Type 11.

The recorded event occurred eight seconds after the investigated failed logon.

## SOC Analyst Relevance

Authentication logs provide important evidence during identity-based security investigations.

This exercise demonstrated practical skills in:

- Windows Security log investigation.
- Authentication event filtering.
- Event ID 4624 and 4625 analysis.
- Authentication failure code interpretation.
- Windows logon type differentiation.
- Account and endpoint correlation.
- Authentication timeline reconstruction.
- Authentication versus authorization.
- Evidence-based investigation disposition.

A successful authentication following a failed authentication may warrant investigation, but the sequence alone does not establish credential compromise.

### MITRE ATT&CK Considerations

| Technique | Investigation Relevance | Status |
| --- | --- | --- |
| T1110 - Brute Force | Repeated authentication failures | Not demonstrated |
| T1078 - Valid Accounts | Unexpected successful authentication | No adversary activity established |

These techniques represent investigation considerations, not confirmed attack detections.

## Observations and Limitations

**Observed:**

- Standard user Security log access was restricted.
- Elevated administrator access was successful.
- Success and Failure logon auditing was verified.
- Four failed logon records appeared in the filtered results.
- An incorrect-password authentication failure was investigated.
- Successful cached interactive authentication was identified.
- The employee authentication events occurred eight seconds apart.
- An unrelated SYSTEM service logon was distinguished from employee activity.

**Not yet verified:**

- Domain controller availability at the time of cached authentication.
- DNS and domain connectivity health.
- Domain controller authentication event correlation.
- Kerberos authentication activity.
- Complete historical authentication activity.
- SIEM ingestion and detection validation.
- Total elapsed investigation duration.

No evidence established brute force, credential compromise, or unauthorized access.

## Outcome

Successfully completed the planned failed and successful logon investigation.

Verified Security log access restrictions, reviewed authentication auditing, interpreted Windows authentication events, and correlated failed and successful logons for an existing Active Directory employee account.

**Final disposition:** Expected controlled lab activity.

**Confirmed security incident:** None.

**Remediation required:** None.

The exercise reinforced the importance of investigating authentication context rather than relying on event IDs alone.

## Next Exercise

**Day 10 | Password Resets & Account Unlocks**

Continue the approved Active Directory learning roadmap using the existing enterprise employee accounts.

Investigate password reset procedures, account lockout conditions, and appropriate account access restoration workflows.
