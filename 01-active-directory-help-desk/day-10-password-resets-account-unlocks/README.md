
# Day 10 | Password Resets & Account Unlocks

**Project:** 90 Days of SOC Tier 1 & Tier 2 Mastery

**Phase:** 01 Active Directory & Help Desk

**Status:** Hands-on complete with documented limitation

**Lab domain:** `corp.local`

## Objective

Investigate Active Directory account access restoration through administrative password resets, account lockout verification, and client-side authentication testing.

Verify the existing account lockout policy and determine whether an administrative account unlock is necessary.

Distinguish successful administrative actions from verified user access restoration.

## Lab Environment

| Component | Configuration |
| --- | --- |
| Hypervisor | Proxmox VE |
| Domain controller | DC01 |
| Server OS | Windows Server 2022 |
| Domain | `corp.local` |
| Endpoint | WIN11-CLIENT |
| Client OS | Windows 11 |
| Employee | John Smith |
| Test account | `CORP\jsmith` |
| Department | HumanResources |
| Security group | `GG_HR_Users` |
| Administrative tools | ADUC, Group Policy Management, PowerShell |

## Practical Work Performed

### 1. Existing Employee Account Verification

Reused the John Smith employee account created during Day 08 and investigated during Day 09.

Verified the account's existing lockout state on DC01.

**Observed result:** The account was already unlocked.

No administrative account unlock was required at this stage.

### 2. Administrative Password Reset

Used Active Directory Users and Computers to reset the password for John Smith.

Configured the account to require a password change at the next logon.

Active Directory displayed a successful password reset confirmation.

**Verified results:**

- Administrative password reset completed successfully.
- The existing employee account was retained.
- The next-logon password change requirement was configured.

The administrative confirmation established that the reset operation succeeded.

It did not independently establish that the employee could successfully sign in.

### 3. Forced Password Change Verification

Attempted to sign in to the Windows 11 client using the employee account and its reset password.

Windows required the employee to change the password before completing sign-in.

**Observed result:** The configured password-change requirement was enforced.

This demonstrated that the account recovery workflow required the employee to establish a new password.

### 4. Client-Side Access Restoration

Completed the required password-change workflow.

Windows displayed a successful password-change confirmation.

John Smith subsequently reached the Windows desktop.

| Verification | Result |
| --- | --- |
| Administrative password reset | Successful |
| Forced password change | Enforced |
| Employee password change | Successful |
| Interactive Windows sign-in | Successful |
| Client access restoration | Verified |

The client-side test established that the password reset was followed by successful interactive authentication.

### 5. Account Lockout Policy Investigation

Inspected the account lockout configuration within the Default Domain Policy.

| Policy Setting | Observed Value |
| --- | --- |
| Account lockout threshold | 0 invalid logon attempts |
| Automatic account lockout under this policy | Disabled |

An account lockout threshold of zero means that accounts governed by this policy are not automatically locked because of invalid logon attempts.

The existing policy configuration was preserved.

No domain-wide security policy changes were made solely to generate account lockout evidence.

### 6. Fine-Grained Password Policy Verification

Queried the resultant fine-grained password policy for the employee account using PowerShell.

The query completed without returning a policy object.

**Interpretation:**

No resultant fine-grained password policy was returned for the investigated account.

This finding was considered alongside the observed Default Domain Policy configuration.

The investigation did not establish that a separate fine-grained policy was governing the employee's account lockout behavior.

### 7. Account Unlock Assessment

The employee account was already unlocked.

The inspected account lockout threshold was zero, and the resultant fine-grained password policy query did not return a policy object.

Based on these findings, an actual administrative account unlock was not performed.

| Activity | Result |
| --- | --- |
| Existing lockout state verification | Completed |
| Account lockout policy inspection | Completed |
| Fine-grained password policy query | Completed |
| Controlled account lockout | Not demonstrated |
| Administrative account unlock | Not performed |

The absence of an actual unlock is an explicit limitation of Day 10.

No account lockout or unlock confirmation was fabricated.

### 8. SOC Investigation Reasoning

**Observation:** The employee account was already unlocked. The administrative password reset succeeded, and the employee completed the required password change and interactive sign-in.

**Interpretation:** The observed recovery workflow was consistent with successful password reset and client access restoration.

**Correlation:** Compared the administrative reset confirmation, client password-change behavior, successful sign-in, account lockout state, and inspected policy configuration.

**Initial disposition:** Expected authorized account administration.

**Why:** The documented results supported successful password recovery without requiring an administrative account unlock.

No evidence established malicious activity.

## Evidence

All screenshots below were collected from my actual Active Directory home lab during Day 10.

### Evidence 01: Administrative Password Reset Confirmation

![Administrative password reset confirmation](evidence/day-10-01-password-reset-confirmation.png)

**Observation:** Active Directory displayed a successful password reset confirmation.

This established that the administrative reset operation completed.

### Evidence 02: Forced Password Change

![Windows forced password change prompt](evidence/day-10-02-forced-password-change.png)

**Observation:** Windows required the employee to change the password before completing sign-in.

This supported verification of the configured next-logon password-change requirement.

### Evidence 03: Password Change Confirmation

![Windows password change confirmation](evidence/day-10-03-password-change-confirmation.png)

**Observation:** Windows displayed a successful password-change confirmation.

The subsequent desktop session was verified during the documented lab activity.

### Evidence 04: Account Lockout Policy

![Default Domain Policy account lockout configuration](evidence/day-10-04-account-lockout-policy.png)

**Observation:** The inspected account lockout threshold was configured as zero invalid logon attempts.

Automatic account lockout was disabled under the inspected policy.

### Evidence 05: Resultant Fine-Grained Password Policy

![Resultant fine-grained password policy query](evidence/day-10-05-resultant-password-policy.png)

**Observation:** The PowerShell query completed without returning a resultant fine-grained password policy object for the investigated account.

## SOC Analyst Relevance

Password resets and account lockouts are common identity administration activities that can also provide important context during security investigations.

This exercise demonstrated practical skills in:

- Active Directory account administration.
- Administrative password reset procedures.
- Forced password-change enforcement.
- Client-side authentication verification.
- Account lockout state verification.
- Domain security policy inspection.
- Fine-grained password policy assessment.
- Evidence-based investigation reasoning.

An administrative password reset confirmation alone does not establish successful user access restoration.

Client-side verification provides additional evidence that the recovery workflow completed.

### Relevant Windows Security Events

| Event ID | Investigation Relevance |
| --- | --- |
| 4723 | Attempt to change an account password |
| 4724 | Attempt to reset an account password |
| 4740 | Account locked out |
| 4767 | Account unlocked |
| 4624 | Successful logon |
| 4625 | Failed logon |

These event IDs are references for future investigations.

Event-level correlation of the password reset and subsequent authentication was not performed during Day 10.

No SIEM detection or security alert is claimed.

## Observations and Limitations

**Observed:**

- Existing employee account identified.
- Account reported unlocked on DC01.
- Administrative password reset completed successfully.
- Mandatory password change enforced.
- Employee password change completed successfully.
- John Smith reached the Windows desktop.
- Default Domain Policy inspected.
- Account lockout threshold observed as zero.
- Resultant fine-grained password policy query returned no policy object.
- Existing domain security configuration preserved.

**Not yet verified:**

- Actual account lockout.
- Administrative account unlock.
- Controlled lockout through failed sign-in attempts.
- Event-level password reset correlation.
- SIEM ingestion and detection validation.
- Production help desk ticket handling.
- Independent production identity verification.
- Multi-domain-controller authentication testing.

The account unlock procedure was not demonstrated because the account was already unlocked and the inspected policy did not enable automatic lockout.

No domain-wide policy changes were made to manufacture an account unlock scenario.

## Outcome

Successfully completed the administrative password reset and verified client-side access restoration for `CORP\jsmith`.

Inspected the existing account lockout configuration and assessed the resultant fine-grained password policy.

**Administrative password reset:** Successful.

**Forced password change:** Successful.

**Client authentication:** Successful.

**Account lockout policy assessment:** Completed.

**Administrative account unlock:** Not demonstrated.

**Final disposition:** Expected authorized account administration.

**Confirmed security incident:** None.

Day 10 was completed with the account unlock limitation explicitly documented.

The exercise reinforced the importance of verifying administrative outcomes and understanding existing security policies before performing account recovery actions.

## Next Exercise

**Day 11 | Employee Offboarding**

Continue the approved Active Directory roadmap by investigating employee account disablement and verifying the resulting authentication restrictions.
