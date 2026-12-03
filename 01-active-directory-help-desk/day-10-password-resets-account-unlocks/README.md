
# Day 10 — Password Resets & Account Unlocks

**Project:** 90 Days of SOC Tier 1 & Tier 2 Mastery  
**Phase:** 01 — Active Directory & Help Desk  
**Date:** November 4, 2026  
**Environment:** Proxmox Home Lab  
**Domain:** corp.local  
**Status:** Practical work completed; documentation in progress

---

## 1. Objective

Perform and verify an Active Directory password reset, enforce a password change at the next user sign-in, confirm successful access from a domain-joined Windows client, and investigate the existing account lockout configuration.

The goal was to understand how an administrator can restore account access while verifying the outcome and preserving the existing domain security configuration.

---

## 2. Lab Environment

| Component | Details |
|---|---|
| Hypervisor | Proxmox VE |
| Domain Controller | DC01 |
| Server Operating System | Windows Server 2022 |
| Active Directory Domain | corp.local |
| Domain Controller IP | 10.10.10.10 |
| Domain Client | WIN11-CLIENT |
| Client Operating System | Windows 11 |
| Client IP | 10.10.10.20 |
| Test User | John Smith |
| Username | jsmith |
| User Principal Name | jsmith@corp.local |
| Organizational Unit | CorpOps / Employees / HumanResources |
| Tools | Active Directory Users and Computers, Group Policy Management, Windows PowerShell |

All activities were performed in an isolated home lab using an existing test account.

---

## 3. Practical Work Performed

### 3.1 Active Directory Account Inspection

Opened Active Directory Users and Computers on DC01.

Navigated to:

`corp.local → CorpOps → Employees → HumanResources`

Located the existing user account, John Smith.

Inspected the account properties and confirmed:

- User logon name: `jsmith@corp.local`
- Pre-Windows 2000 logon name: `CORP\jsmith`
- Account expiration: Never
- Account lockout status on DC01: Unlocked

This established the account's baseline before the administrative password reset.

### 3.2 Administrative Password Reset

Right-clicked the John Smith account and selected **Reset Password**.

Performed the following actions:

1. Entered a temporary lab password.
2. Confirmed the temporary password.
3. Enabled **User must change password at next logon**.
4. Left **Unlock the user's account** unchecked because the account was already unlocked.
5. Submitted the password reset.

Active Directory Domain Services displayed:

**"The password for John Smith has been changed."**

**Verified result:** The administrative password reset succeeded.

No plaintext passwords were included in the project documentation.

### 3.3 Forced Password Change Verification

Moved to the existing domain-joined WIN11-CLIENT.

Attempted to sign in using the `jsmith` account and the temporary password.

Windows displayed:

**"The user's password must be changed before signing in."**

Completed the required password change.

Windows subsequently displayed:

**"Your password has been changed."**

**Verified result:** The forced password change was successfully enforced and completed.

### 3.4 Successful Domain Client Sign-In

Following the password change, Windows displayed the John Smith welcome screen.

The Windows desktop subsequently loaded under the John Smith account.

**Verified result:** User access was successfully restored on the domain-joined Windows client.

This provided endpoint-side verification beyond the administrative password reset confirmation.

### 3.5 Domain Account Lockout Policy Inspection

Opened Group Policy Management on DC01.

Navigated to:

`Forest: corp.local → Domains → corp.local → Default Domain Policy → Settings`

Inspected the existing account policies without modifying them.

Observed:

| Security Setting | Configured Value |
|---|---|
| Account lockout threshold | 0 invalid logon attempts |
| Enforce password history | 24 passwords remembered |
| Maximum password age | 42 days |
| Minimum password age | 1 day |
| Minimum password length | 7 characters |
| Password complexity requirements | Enabled |
| Reversible password encryption | Disabled |

**Verified result:** The Default Domain Policy configured automatic account lockout as disabled.

A lockout threshold of zero means that failed authentication attempts do not automatically lock accounts governed by that policy.

### 3.6 Fine-Grained Password Policy Assessment

Opened an elevated Windows PowerShell session on DC01.

Executed the read-only command:

```powershell
Get-ADUserResultantPasswordPolicy -Identity jsmith
```

The command returned to the PowerShell prompt without displaying a resultant fine-grained password policy object or an error.

**Observed:** No resultant fine-grained password policy was returned for `jsmith`.

**Assessment:** The available evidence supports that the account is governed by the domain's default password and lockout policy.

No Active Directory security policy changes were made.

### 3.7 Account Unlock Assessment

The password reset dialog had previously reported John Smith's account as unlocked on DC01.

The Default Domain Policy showed an account lockout threshold of zero.

The fine-grained password policy query returned no policy object.

Because the account was not locked and automatic lockout was disabled under the applicable policy, no artificial lockout was generated.

The **Unlock the user's account** option was not selected during the password reset.

**Result:** Account unlock was assessed but not performed.

This limitation is explicitly documented rather than claiming an unlock procedure was successfully tested.

---

## 4. Evidence

The Day 10 evidence directory will contain selected screenshots captured from the actual home lab.

Evidence will be organized to demonstrate:

1. Successful administrative password reset.
2. Enforced password change during Windows sign-in.
3. Successful password change and restored client access.
4. Default Domain Policy account lockout configuration.
5. Read-only fine-grained password policy verification.

Only genuine, relevant screenshots will be retained.

Final screenshot filenames and relative Markdown image links will be added after evidence selection and upload.

**Evidence directory:** `evidence/`

---

## 5. SOC Relevance

Password resets, authentication failures, and account lockouts are relevant to SOC monitoring and identity-related investigations.

This exercise reinforced the importance of:

- Confirming the target account before administrative changes.
- Understanding the difference between resetting a password and restoring usable account access.
- Verifying that a required password change actually occurs.
- Checking account lockout configuration before interpreting repeated failed sign-ins.
- Avoiding unnecessary security configuration changes during troubleshooting.
- Recording verified outcomes separately from untested procedures.

### Investigation Reasoning

An administrative password reset confirmation proves that Active Directory accepted the reset operation.

It does not, by itself, prove that the user successfully signed in afterward.

The additional Windows client verification established that the temporary password was accepted, the required password change was enforced, and the user reached the Windows desktop.

Likewise, the presence of an account unlock option in ADUC does not prove that an account was locked or that an unlock occurred.

The lockout policy review provided the configuration context necessary to avoid an unsupported conclusion.

### Security Considerations

In a production SOC environment, an unexpected password reset may require additional investigation depending on the account, initiating administrator, authentication history, and surrounding activity.

This home lab exercise did not establish malicious activity.

No real customer ticket, production incident, or enterprise SOC investigation was involved.

---

## 6. Observed vs Not Verified

### Observed and Verified

- John Smith's existing Active Directory account was identified.
- The account was reported unlocked on DC01.
- The administrative password reset completed successfully.
- A password change was required during client sign-in.
- Windows confirmed successful completion of the password change.
- John Smith successfully reached the Windows desktop.
- Default Domain Policy showed a lockout threshold of zero.
- The resultant fine-grained password policy query returned no policy object.
- No domain security policy changes were performed.

### Not Verified or Not Performed

- Actual account lockout.
- Administrative account unlock.
- Controlled authentication failure sequence leading to lockout.
- Security event correlation specifically validating the password reset.
- Production help desk identity verification or ticket handling.
- Multi-domain-controller replication or authentication behavior.

These limitations are preserved to distinguish demonstrated capabilities from procedures that remain untested.

---

## 7. Outcome

**Password reset:** Successful.

**Forced password change:** Successful.

**Domain client sign-in:** Successful.

**Account lockout policy inspection:** Completed.

**Fine-grained password policy assessment:** Completed.

**Actual account unlock:** Not demonstrated.

The exercise successfully demonstrated an administrative password reset followed by a required password change and verified Windows client access.

The account unlock component was not performed because the account was already unlocked and the applicable domain policy disabled automatic account lockout.

The investigation was completed without changing existing domain security policy settings.

**Final assessment:** Password recovery workflow verified. Account unlock remains untested.

---

## 8. Next

Continue with **Day 11** of the approved 90 Days of SOC Tier 1 & Tier 2 Mastery roadmap.

Preserve the existing Phase 1 sequence, repository structure, investigation notes, and evidence documentation standards.

No completed Day 10 exercises need to be repeated solely for documentation purposes.
