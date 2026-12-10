# Day 10 | Password Resets & Account Unlocks

**Activity:** Account recovery and lockout policy assessment  
**Environment:** DC01, WIN11-CLIENT, corp.local  
**Account:** CORP\jsmith  
**Tools:** ADUC, Group Policy Management, PowerShell

## 1. Objective

Perform administrative password recovery, verify client authentication and determine whether an account unlock is necessary.

## 2. Technical Actions

- Inspected the existing account lockout state.
- Performed an administrative password reset.
- Configured mandatory password change at next logon.
- Tested the employee password recovery workflow.
- Inspected the Default Domain Policy lockout threshold.
- Queried the resultant fine-grained password policy.

## 3. Verified Findings

| Component | Result |
|---|---|
| Administrative password reset | Successful |
| Mandatory password change | Enforced |
| Employee password change | Successful |
| Account lockout threshold | 0 invalid logon attempts |
| Resultant fine-grained password policy | No policy object returned |
| Administrative account unlock | Not performed |

The original investigation record documented an unlocked account and successful Windows desktop access.

## 4. Analyst Assessment

The password reset and subsequent password change supported successful account recovery.

Automatic account lockout was disabled under the inspected domain policy.

The account was already unlocked, making an administrative unlock unnecessary.

Successful authentication does not establish effective resource authorization.

## 5. Evidence Gaps

- Initial unlocked account state lacks dedicated referenced evidence.
- Successful desktop access lacks dedicated screenshot evidence.
- Actual account lockout and administrative unlock were not demonstrated.
- Security event correlation and SIEM detection were not performed.

## 6. Disposition

Authorized account recovery completed with a documented limitation.

Password reset demonstrated. Administrative account unlock not demonstrated.

No domain security policy changes performed. No security incident established.

## 7. Analyst Handover

Preserve existing accounts and domain security policies.

Verify client authentication after future password resets.

For subsequent investigations, correlate applicable Security events 4723, 4724, 4740, 4767, 4624 and 4625.

These events were not validated during Day 10.

## 8. Next Action

Continue with Day 11: Employee Offboarding.
