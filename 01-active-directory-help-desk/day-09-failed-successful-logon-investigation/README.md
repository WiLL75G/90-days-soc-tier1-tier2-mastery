
# Day 09 | Failed and Successful Logon Investigation

**Project:** 90 Days of SOC Tier 1 & Tier 2 Mastery  
**Phase:** 01 Active Directory & Help Desk  
**Status:** Hands-on complete  
**Lab domain:** `corp.local`

## Objective

Investigate failed and successful Windows authentication events within the existing Active Directory home lab.

Verify Windows Security log access restrictions, review logon auditing, examine authentication event details, and correlate a failed logon followed by a successful logon for the same employee account.

Distinguish expected authentication activity from potentially suspicious behavior without drawing unsupported conclusions.

## Lab Environment

| Component | Configuration |
| --- | --- |
| Hypervisor | Proxmox VE |
| Domain controller | DC01 |
| Server operating system | Windows Server 2022 |
| Domain | `corp.local` |
| Endpoint | WIN11-CLIENT |
| Endpoint FQDN | `win11-client.corp.local` |
| Client operating system | Windows 11 |
| Test employee | John Smith |
| Test account | `CORP\jsmith` |
| Investigation tool | Windows Event Viewer |
| Log source | Windows Security |
| Logon auditing | Success and Failure |

## Practical Work Performed

### 1. Existing Employee Account Verification

During Day 08, three departmental employee accounts were created and tested within the Active Directory environment.

For Day 09, I used the existing HumanResources employee account:

- Employee: John Smith
- Username: `jsmith`
- Domain: `CORP`
- Department: HumanResources
- Departmental group: `GG_HR_Users`

The account was not recreated.

The objective was to investigate authentication activity associated with an existing enterprise identity.

### 2. Windows Security Log Access

I attempted to access the Windows Security log from a standard user session.

Access was denied.

I subsequently accessed the Security log using an elevated administrator session.

**Observed results:**

- The standard user could not access the Security log.
- The elevated administrator could access the Security log.
- The standard user's privileges were not increased.

This demonstrated the distinction between successful authentication and authorization to access protected system information.

The Security log access restriction was expected behavior within the lab.

### 3. Logon Auditing Verification

I verified that Success and Failure auditing was enabled for logon activity.

This configuration supported the investigation of successful and failed authentication events.

| Audit category | Configuration |
| --- | --- |
| Logon Success | Enabled |
| Logon Failure | Enabled |

The auditing configuration was verified during the exercise.

This does not establish that every authentication-related event across the domain was collected.

### 4. Failed Authentication Investigation

I examined the Windows Security log and filtered for Event ID 4625.

The filtered view displayed four failed logon records.

I selected a specific failed authentication event associated with John Smith for detailed investigation.

#### Event 4625 Details

| Field | Recorded Value |
| --- | --- |
| Event ID | `4625` |
| Event description | An account failed to log on |
| Account name | `jsmith` |
| Account domain | `CORP` |
| Computer | `win11-client.corp.local` |
| Date | 2026-10-22 |
| Local event time | 03:29:46 |
| Logon type | `2` |
| Status | `0xC000006D` |
| Substatus | `0xC000006A` |
| Source network address | `127.0.0.1` |

**Interpretation:**

Logon Type 2 indicated an interactive logon attempt.

Status `0xC000006D` indicated a logon failure.

Substatus `0xC000006A` indicated an incorrect password.

The recorded source network address was the local loopback address.

The event was consistent with the controlled incorrect-password authentication exercise.

A single investigated failed logon was not sufficient evidence to establish a brute-force attack.

### 5. Successful Authentication Investigation

I examined Event ID 4624 to identify the successful authentication event associated with John Smith.

During the investigation, I encountered a successful logon belonging to the SYSTEM account.

#### Unrelated SYSTEM Logon

| Field | Recorded Value |
| --- | --- |
| Event ID | `4624` |
| Account name | `SYSTEM` |
| Account domain | `NT AUTHORITY` |
| Logon type | `5` |
| Local event time | 03:49:44 |
| Classification | Service logon |

Logon Type 5 indicated a service logon.

Although the event represented successful authentication, it was not the employee authentication event I was investigating.

I distinguished this event from the target employee activity by examining the account identity and logon type.

The SYSTEM event occurred later than the two employee authentication events and was treated as a separate investigation example.

### 6. Identifying the Correct Successful Logon

I identified a successful authentication event associated with `CORP\jsmith`.

#### Event 4624 Details

| Field | Recorded Value |
| --- | --- |
| Event ID | `4624` |
| Event description | An account was successfully logged on |
| Account name | `jsmith` |
| Account domain | `CORP` |
| Computer | `win11-client.corp.local` |
| Date | 2026-10-22 |
| Local event time | 03:29:54 |
| Logon type | `11` |
| Logon ID | `0x1ACC865` |

**Interpretation:**

Logon Type 11 indicated cached interactive authentication.

The successful event belonged to the same employee account and workstation as the investigated failed logon.

Cached interactive authentication alone did not establish whether the domain controller was unavailable at the time.

Additional connectivity and domain controller evidence would be required to investigate that possibility.

### 7. Authentication Event Correlation

I compared the failed and successful authentication events.

| Field | Failed Logon | Successful Logon |
| --- | --- | --- |
| Event ID | 4625 | 4624 |
| Account | `CORP\jsmith` | `CORP\jsmith` |
| Endpoint | WIN11-CLIENT | WIN11-CLIENT |
| Local event time | 03:29:46 | 03:29:54 |
| Logon type | 2 | 11 |
| Result | Failure | Success |
| Authentication context | Interactive | Cached interactive |

The successful authentication event occurred eight seconds after the failed authentication event.

#### Event Timeline

```text
2026-10-22

03:29:46
Event ID 4625
CORP\jsmith
Failed interactive logon
Incorrect password
        |
        | 8 seconds
        |
03:29:54
Event ID 4624
CORP\jsmith
Successful cached interactive logon
```

The correlation was based on:

- Account identity.
- Account domain.
- Endpoint identity.
- Event timestamps.
- Authentication results.
- Logon types.
- Failure status and substatus.

The two events were consistent with the known controlled authentication exercise.

The eight-second interval represents the difference between the recorded event timestamps, not the total duration of the lab.

### 8. SOC Investigation Reasoning

**Observation:**

A failed interactive logon was followed eight seconds later by a successful cached interactive logon for the same employee account on the same workstation.

**Interpretation:**

The failed event contained an incorrect-password substatus.

The subsequent successful event indicated cached interactive authentication.

**Correlation:**

The account identity, endpoint, timestamps, authentication results, and logon types were compared.

**Initial disposition:**

Expected controlled lab activity.

**Why:**

The recorded events aligned with the known authentication exercise.

No additional evidence established malicious activity, account compromise, or unauthorized access.

### 9. Authentication and Authorization

The exercise demonstrated the distinction between authentication and authorization.

John Smith could successfully sign in to the Windows endpoint.

However, the standard user session could not access the Windows Security log.

Successful authentication did not grant unrestricted access to protected system resources.

The administrator session provided the necessary access for the Security log investigation without increasing the employee account's privileges.

## Evidence

The following evidence references correspond to the original Day 09 lab screenshots.

### Evidence 01: Windows Security Log Access Denied

![Windows Security log access denied](evidence/day-09-01-security-log-access-denied.png)

**Observation:** Windows displayed an access-denied message when access to the Security log was attempted.

The screenshot alone does not establish the identity or privilege level of the account responsible. That context comes from the documented lab activity.

### Evidence 02: Filtered Failed Logon Events

![Filtered Windows Event 4625 records](evidence/day-09-02-filtered-failed-logons.png)

**Observation:** The filtered Security log displayed four Event 4625 records.

The investigation focused on one specific failed authentication event associated with John Smith.

### Evidence 03: Event 4625 Failed Logon Details

![Event 4625 incorrect password details](evidence/day-09-03-event-4625-failure-details.png)

**Observation:** The event displayed `CORP\jsmith`, Logon Type 2, status `0xC000006D`, substatus `0xC000006A`, and source address `127.0.0.1`.

The incorrect-password substatus supported the interpretation of the failed authentication attempt.

### Evidence 04: Event 4624 SYSTEM Service Logon

![Event 4624 SYSTEM service logon](evidence/day-09-04-event-4624-system-service-logon.png)

**Observation:** The successful logon belonged to `NT AUTHORITY\SYSTEM` and used Logon Type 5.

This was a service logon rather than the target employee authentication event.

### Evidence 05: Event 4624 John Smith Cached Interactive Logon

![Event 4624 John Smith cached interactive logon](evidence/day-09-05-event-4624-jsmith-cached-logon.png)

**Observation:** The successful event belonged to `CORP\jsmith` and used Logon Type 11.

Its recorded timestamp was eight seconds after the investigated failed logon.

## SOC Analyst Relevance

Authentication events are important evidence during identity-based security investigations.

However, event IDs alone do not establish whether activity is malicious.

This exercise demonstrated the importance of examining:

- Account identity and domain.
- Source and destination context.
- Authentication results.
- Logon types.
- Failure status and substatus.
- Event timestamps.
- Expected user behavior.
- Related authentication activity.

A successful logon following a failed logon may warrant investigation, but the sequence alone does not establish account compromise.

### MITRE ATT&CK Considerations

| Technique | Investigation Relevance | Evidence Boundary |
| --- | --- | --- |
| T1110 - Brute Force | Repeated authentication failures may warrant investigation | Not demonstrated |
| T1078 - Valid Accounts | Unexpected successful authentication may warrant investigation | No adversary activity established |

These techniques represent possible investigation considerations, not confirmed attack detections.

## Observations and Limitations

**Observed:**

- The existing employee account successfully authenticated.
- The standard user could not access the Windows Security log.
- An elevated administrator could access the Security log.
- Success and Failure logon auditing was verified.
- Four failed logon records appeared in the filtered view.
- A specific Event 4625 recorded an incorrect-password authentication failure.
- Event 4624 recorded successful cached interactive authentication eight seconds later.
- An unrelated SYSTEM service logon was distinguished from the employee authentication event.

**Not yet verified:**

- Domain controller availability at the time of cached authentication.
- DNS or domain connectivity health at the time of the events.
- Domain controller authentication event correlation.
- Kerberos ticket activity.
- Comprehensive historical authentication activity for the account.
- SIEM ingestion or detection validation.
- Evidence of brute force or account compromise.
- Total elapsed lab duration.

The investigation established a specific authentication sequence within the controlled lab.

It did not establish a production security incident or malicious authentication activity.

## Outcome

Completed the planned failed and successful logon investigation.

Verified Windows Security log access restrictions, reviewed logon auditing, interpreted authentication event details, and correlated a failed interactive logon with a successful cached interactive logon for `CORP\jsmith`.

The two authentication events occurred eight seconds apart on WIN11-CLIENT.

An unrelated SYSTEM service logon was correctly distinguished from the employee authentication activity.

**Final disposition:** Expected controlled lab authentication activity.

**Confirmed security incident:** None.

No incident remediation was required, and the standard user's privilege restrictions were preserved.

## Next Exercise

**Day 10 | Password Resets & Account Unlocks**

Continue the approved Active Directory learning plan by investigating account access problems, password reset procedures, account lockout conditions, and appropriate access restoration workflows.
