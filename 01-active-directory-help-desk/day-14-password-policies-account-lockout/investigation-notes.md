
# Day 14 | Password Policies & Account Lockout — Investigation Notes

## 1. Objective

Investigate the existing Active Directory password and account lockout policies, configure account lockout protection, and verify enforcement through controlled authentication failures.

Validate the resulting security telemetry and independently confirm account recovery.

## 2. Technical Actions

- Reviewed the Default Domain Policy password and account lockout settings.
- Confirmed the initial lockout threshold was `Never` using `net accounts /domain`.
- Configured the following account lockout settings:
  - Threshold: 5 invalid logon attempts.
  - Lockout duration: 30 minutes.
  - Reset account lockout counter: 30 minutes.
- Refreshed Group Policy using `gpupdate /force`.
- Repeated `net accounts /domain` to verify the effective threshold changed to five attempts.
- Selected the existing `dcarter` domain account for controlled testing.
- Identified an expired password and performed an administrative password reset.
- Established successful authentication before testing.
- Generated five incorrect password attempts on WIN11-CLIENT.
- Verified the account lockout state using Active Directory PowerShell.
- Investigated Security Event ID 4740 on DC01.
- Recovered the account using `Unlock-ADAccount -Identity dcarter`.
- Independently verified the unlocked state and successful workstation authentication.

## 3. Verified Findings

| Component | Result |
|---|---|
| Domain | corp.local |
| Domain Controller | DC01 |
| Test workstation | WIN11-CLIENT |
| Test account | dcarter |
| Initial lockout threshold | Never |
| Configured lockout threshold | 5 attempts |
| Lockout duration | 30 minutes |
| Counter reset period | 30 minutes |
| Effective policy verification | 5 attempts |
| Initial test account condition | Password expired |
| Authentication baseline | Successful after password reset |
| Controlled failed attempts | 5 |
| Account lockout state | `True` |
| Security Event ID | 4740 |
| Caller computer | WIN11-CLIENT |
| Administrative unlock | Successful |
| Final account lockout state | `False` |
| Workstation authentication recovery | Successful |

Event ID 4740 recorded the lockout of `dcarter` and identified WIN11-CLIENT as the caller computer.

## 4. Analyst Assessment

**Observation:** The initial domain lockout threshold was `Never`. After configuring the policy, the effective threshold was five attempts.

Five controlled incorrect password attempts resulted in `LockedOut: True` for `dcarter`.

**Interpretation:** The configured account lockout protection was functioning for the selected test account.

**Correlation:** DC01 recorded Security Event ID 4740 for `dcarter`, identifying WIN11-CLIENT as the caller computer. The account, source workstation, and test context matched the controlled authentication activity.

**Initial Disposition:** Authorized controlled account lockout test.

**Why:** The authentication failures were intentionally generated to validate policy enforcement. The observed lockout was consistent with the test, and no malicious activity was established.

## 5. Evidence Gaps

- Event ID 4625 was not independently captured to validate individual failed authentication events.
- Event ID 4624 was not independently captured to support successful authentication through Security log telemetry.
- Event ID 4767 was not independently captured to verify account unlock auditing.
- Event ID 4739 was not independently captured to verify domain policy modification auditing.
- The test demonstrated lockout enforcement for `dcarter`, not every domain account.
- The exercise exceeded the intended 60-minute training window.

The account lockout and recovery were verified through Active Directory state and workstation authentication. However, the missing event captures limit claims about those specific audit records.

## 6. Disposition

**Classification:** Authorized Account Lockout Validation

**Disposition:** Closed — Benign Controlled Activity

**Verified Outcome:**

- Account lockout protection configured.
- Effective domain policy independently verified.
- Account lockout enforcement demonstrated.
- Security Event ID 4740 confirmed.
- Administrative account unlock completed.
- Account recovery independently validated.

No security incident was established.

## 7. Analyst Handover

The Default Domain Policy account lockout threshold was changed from `Never` to five invalid attempts.

The lockout duration and counter reset period were configured to 30 minutes.

Controlled authentication failures against `dcarter` resulted in a verified account lockout, supported by DC01 Security Event ID 4740.

The account was administratively unlocked, and successful workstation authentication was confirmed.

Event IDs 4625, 4624, 4767, and 4739 remain unverified.

The five-attempt threshold was selected for controlled home-lab testing and should not be interpreted as a universal enterprise policy recommendation.

## 8. Next Action

Day 15 | Departmental Shared Folder

Continue the existing roadmap by configuring departmental file access, validating permissions, and investigating authorized and unauthorized access outcomes.
