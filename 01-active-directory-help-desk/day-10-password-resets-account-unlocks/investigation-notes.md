
# Day 10 | Investigation Notes

**Project:** 90 Days of SOC Tier 1 & Tier 2 Mastery

**Phase:** 01 Active Directory & Help Desk

**Exercise:** Password Resets & Account Unlocks

**Status:** Hands-on complete with documented limitation

**Domain:** `corp.local`

**Investigation type:** Account recovery and lockout policy assessment

## 1. Investigation Objective

Investigate administrative password reset procedures, verify client-side access restoration, and determine whether an account unlock is necessary.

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
| Administrative tools | ADUC, Group Policy Management, PowerShell |

## 3. Initial Baseline

The John Smith account was provisioned during Day 08 and used for authentication investigation during Day 09.

The account was already unlocked when inspected on DC01.

Existing domain security policies were preserved.

## 4. Investigation Hypotheses

### Hypothesis 1: Password Recovery

A successful administrative password reset should permit the employee to complete the configured password-change workflow.

### Hypothesis 2: Client Authentication

Successful password recovery should allow the employee to reach an interactive Windows desktop session.

### Hypothesis 3: Account Lockout

The existing account state and applicable password policy should determine whether an administrative unlock is necessary.

## 5. Investigation Timeline

Exact activity timestamps were not recorded.

| Activity | Verified Result |
| --- | --- |
| Account state verification | Account already unlocked |
| Administrative password reset | Successful |
| Forced password change | Enforced |
| Employee password change | Successful |
| Windows client sign-in | Successful |
| Default Domain Policy inspection | Lockout threshold set to 0 |
| Resultant fine-grained password policy query | No policy object returned |
| Administrative account unlock | Not performed |

## 6. Key Finding: Account Lockout Policy

**Finding ID:** `DAY10-F01`

**Affected identity:** `CORP\jsmith`

**Account state:** Unlocked.

**Account lockout threshold:** 0 invalid logon attempts.

**Resultant fine-grained password policy:** No policy object returned.

**Interpretation:** Automatic account lockout was disabled under the inspected domain policy.

**Disposition:** An administrative account unlock was unnecessary and was not performed.

No domain-wide policy changes were made.

## 7. Observation, Interpretation, Correlation, Disposition, Why

### Observation

The administrative password reset succeeded, the mandatory password change was completed, and John Smith reached the Windows desktop.

### Interpretation

The observed results supported successful password recovery and client access restoration.

### Correlation

Compared the administrative reset confirmation, client password-change behavior, successful sign-in, account state, and inspected password policy.

### Initial Disposition

Expected authorized account administration.

### Why

The documented results supported successful password recovery without requiring an administrative account unlock.

No malicious activity was established.

## 8. SOC Detection and Investigation Relevance

| Event ID | Investigation Relevance |
| --- | --- |
| 4723 | Attempt to change an account password |
| 4724 | Attempt to reset an account password |
| 4740 | Account locked out |
| 4767 | Account unlocked |
| 4624 | Successful logon |
| 4625 | Failed logon |

These are future investigation references.

Event-level correlation and SIEM detection validation were not performed during Day 10.

## 9. Authentication Versus Authorization

Successful password recovery established that the employee could authenticate and reach the Windows desktop.

It did not establish access to departmental resources or administrative privileges.

## 10. Evidence Reviewed

- Administrative password reset confirmation.
- Mandatory password-change prompt.
- Successful password-change confirmation.
- Default Domain Policy lockout configuration.
- Resultant fine-grained password policy query.

Original evidence is maintained separately.

## 11. Evidence Gaps and Limitations

**Verified:**

- Administrative password reset.
- Mandatory password-change enforcement.
- Successful client authentication.
- Existing account lockout state.
- Domain lockout policy configuration.
- Resultant fine-grained password policy query.

**Not verified:**

- Actual account lockout.
- Administrative account unlock.
- Password reset event correlation.
- SIEM alert generation.
- Production help desk ticket handling.
- Multi-domain-controller authentication.

An actual account unlock must not be claimed.

## 12. Final Investigation Disposition

**Classification:** Authorized account recovery exercise.

**Password reset:** Successful.

**Client access restoration:** Verified.

**Account lockout assessment:** Completed.

**Administrative account unlock:** Not demonstrated.

**Confirmed malicious activity:** None.

**Confirmed security incident:** None.

**Result:** Completed with documented limitation.

## 13. Analyst Handoff

1. Preserve the existing employee accounts and security policies.
2. Retain the original account recovery evidence.
3. Do not claim that an administrative account unlock occurred.
4. Verify client authentication after future password resets.
5. Continue with the approved employee offboarding exercise.

**Next exercise:** Day 11 | Employee Offboarding.
