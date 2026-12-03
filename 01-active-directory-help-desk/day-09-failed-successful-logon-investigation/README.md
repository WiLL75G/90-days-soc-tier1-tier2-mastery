


# Day 09 | Investigation Notes

**Project:** 90 Days of SOC Tier 1 & Tier 2 Mastery  
**Phase:** 01 Active Directory & Help Desk  
**Exercise:** Failed and Successful Logon Investigation  
**Status:** Hands-on complete  
**Lab domain:** `corp.local`

## Master Station Log

| Field | Details |
| --- | --- |
| Day | 09/90 |
| Investigation date | 2026-10-22 |
| Investigation category | Identity and authentication |
| Target account | `CORP\jsmith` |
| Target endpoint | WIN11-CLIENT |
| Evidence source | Windows Security log |
| Investigation method | Manual event analysis and correlation |
| Classification | Expected controlled lab activity |
| Investigation status | Completed |
| Incident remediation | Not required |
| Total investigation duration | Not recorded |

## Investigation Objective

Investigate a controlled failed authentication followed by successful authentication for an existing Active Directory employee account.

Determine whether the recorded events align with the expected lab activity by examining account identity, endpoint, timestamps, logon types, and authentication failure details.

Preserve the existing Security log access restrictions and distinguish verified findings from unsupported security conclusions.

## Systems and Evidence Sources

| System or Source | Investigation Role |
| --- | --- |
| DC01 | Existing Active Directory domain controller |
| WIN11-CLIENT | Authentication test endpoint |
| `win11-client.corp.local` | Computer identified in the investigated events |
| `CORP\jsmith` | Existing HumanResources employee account |
| Windows Event Viewer | Event inspection and filtering |
| Windows Security log | Primary authentication evidence |
| Logon audit configuration | Success and Failure auditing verification |
| Original Day 09 screenshots | Supporting investigation evidence |

The employee account was provisioned during Day 08 and reused during this exercise.

## Actions and Verified Results

| Action | Verified Result |
| --- | --- |
| Test existing employee authentication | Successful sign-in observed |
| Attempt Security log access as standard user | Access denied |
| Access Security log through elevated administrator session | Access successful |
| Verify logon auditing | Success and Failure enabled |
| Filter Event ID 4625 | Four failed logon records displayed |
| Inspect selected failed logon | Incorrect-password substatus identified |
| Inspect unrelated Event ID 4624 | SYSTEM service logon identified |
| Locate employee's successful logon | Cached interactive logon identified |
| Correlate employee authentication events | Eight-second interval established |

### Authentication Evidence Timeline

All timestamps below are recorded local Windows event times.

| Date and Time | Event ID | Account | Logon Type | Result |
| --- | --- | --- | --- | --- |
| 2026-10-22 03:29:46 | 4625 | `CORP\jsmith` | 2 | Failed interactive logon |
| 2026-10-22 03:29:54 | 4624 | `CORP\jsmith` | 11 | Successful cached interactive logon |
| 2026-10-22 03:49:44 | 4624 | `NT AUTHORITY\SYSTEM` | 5 | Successful service logon |

The SYSTEM service logon was a separate investigation example and was excluded from the employee authentication correlation.

### Significant Event Fields

| Field | Recorded Value | Interpretation |
| --- | --- | --- |
| Failure status | `0xC000006D` | Logon failure |
| Failure substatus | `0xC000006A` | Incorrect password |
| Failed logon source | `127.0.0.1` | Local loopback address |
| Failed logon type | `2` | Interactive |
| Successful employee logon type | `11` | Cached interactive |
| Successful employee logon ID | `0x1ACC865` | Recorded logon session identifier |
| SYSTEM logon type | `5` | Service |
| Correlation interval | 8 seconds | Difference between employee event timestamps |

## Evidence References

| Reference | Evidence File | Supports |
| --- | --- | --- |
| E01 | [Security log access denied](evidence/day-09-01-security-log-access-denied.png) | Security log access restriction |
| E02 | [Filtered failed logons](evidence/day-09-02-filtered-failed-logons.png) | Four Event 4625 records |
| E03 | [Event 4625 failure details](evidence/day-09-03-event-4625-failure-details.png) | Incorrect-password interactive logon failure |
| E04 | [Event 4624 SYSTEM service logon](evidence/day-09-04-event-4624-system-service-logon.png) | Separate SYSTEM authentication context |
| E05 | [Event 4624 jsmith cached logon](evidence/day-09-05-event-4624-jsmith-cached-logon.png) | Successful cached interactive authentication |

The access-denied screenshot establishes the displayed restriction but does not independently identify the account or privilege level responsible.

The account context comes from the documented lab activity.

## Analyst Assessment

### Observation

Event ID 4625 recorded a failed interactive logon for `CORP\jsmith`.

Eight seconds later, Event ID 4624 recorded successful cached interactive authentication for the same account on the same workstation.

### Interpretation

The failure substatus indicated an incorrect password.

The successful event represented cached interactive authentication.

The two events were consistent with the controlled authentication exercise.

### Correlation

The employee events were correlated using:

- Account name and domain.
- Endpoint identity.
- Event timestamps.
- Authentication results.
- Logon types.
- Failure status and substatus.

The unrelated SYSTEM service logon was excluded because its account identity and authentication context differed from the target employee activity.

### Initial Disposition

Expected controlled lab activity.

### Why

The recorded authentication events aligned with the documented exercise.

No supporting evidence established brute force, credential compromise, unauthorized access, or malicious authentication activity.

The presence of a successful logon after a failed logon was not sufficient to establish an attack.

## Actions and Changes

| Action Category | Activity | Result |
| --- | --- | --- |
| Authentication testing | Controlled employee sign-in activity | Failed and successful events investigated |
| Administrative access | Elevated session used for Security log inspection | Required log access obtained |
| Audit configuration | Success and Failure logon auditing verified | Expected audit settings confirmed |
| Read-only verification | Event filtering and event property inspection | Relevant authentication evidence identified |
| Analytical action | Manual event correlation | Eight-second employee authentication sequence established |
| Privilege modification | None | Standard user restrictions preserved |
| Incident remediation | None | Not required |

No additional account creation, password reset, account unlock, or employee offboarding was performed as part of this exercise.

## Classification and Disposition

| Field | Assessment |
| --- | --- |
| Activity classification | Authorized authentication exercise |
| Investigated account | `CORP\jsmith` |
| Authentication failure | Incorrect password |
| Subsequent authentication | Successful cached interactive logon |
| Confirmed malicious activity | None established |
| Confirmed security incident | None |
| Escalation required | No |
| Remediation required | No |
| Final disposition | Expected lab activity |
| Investigation status | Completed for the planned scope |

MITRE ATT&CK T1110 (Brute Force) and T1078 (Valid Accounts) remain relevant analytical considerations for future authentication investigations.

Neither technique was established as adversary activity during Day 09.

## Verification Gaps and Unknowns

The following areas were not fully validated during Day 09:

- Domain controller availability at the time of cached authentication.
- DNS and domain connectivity at the time of the investigated events.
- Domain controller Security log correlation.
- Kerberos authentication activity.
- Complete historical authentication activity for the employee account.
- SIEM ingestion and detection validation.
- Total elapsed investigation duration.

Logon Type 11 alone does not establish a domain controller outage.

The four filtered failed logon records do not establish a brute-force attack.

The investigated authentication sequence does not independently establish the identity or intent of the person entering the credentials.

## Handover Notes

- Preserve the original Day 09 authentication screenshots.
- Maintain the existing `CORP\jsmith` account configuration.
- Preserve the standard user's Security log access restrictions.
- Maintain the verified logon auditing configuration.
- Treat the SYSTEM service logon as a separate authentication context.
- Do not interpret cached interactive authentication as proof of infrastructure failure.
- Do not classify the investigated authentication sequence as malicious without additional evidence.
- Reuse the existing departmental employee accounts during subsequent exercises.

Day 09 is complete for its approved investigation scope.

No outstanding security incident requires escalation.

## Next Action

**Project:** 90 Days of SOC Tier 1 & Tier 2 Mastery

**Day 10 | Password Resets & Account Unlocks**

Continue with the approved account access restoration exercise using the existing Active Directory environment and employee accounts.

Perform the required pre-lab verification before beginning the next exercise.

## Documentation Principle

Record what was observed.

Explain what the evidence supports.

Separate verified findings from interpretations and unknowns.

Never convert an authentication event into an attack conclusion without sufficient supporting evidence.

*90 days. Real evidence. One connected journey.*
