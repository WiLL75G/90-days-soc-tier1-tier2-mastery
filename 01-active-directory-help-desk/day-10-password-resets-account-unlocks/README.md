# Day 10 | Password Resets & Account Unlocks

## Overview

Investigated Active Directory account access restoration for CORP\jsmith using ADUC, Group Policy Management and PowerShell.

The exercise focused on password recovery, client authentication and account lockout policy verification.

## Technical Activities

- Inspected the existing account lockout state.
- Performed an administrative password reset.
- Configured mandatory password change at next logon.
- Tested client authentication on WIN11-CLIENT.
- Inspected the Default Domain Policy account lockout threshold.
- Queried the resultant fine-grained password policy.

## Evidence

### 01. Administrative Password Reset

![Password reset confirmation](evidence/day-10-01-password-reset-confirmation.png)

Active Directory confirmed successful password reset.

### 02. Forced Password Change

![Forced password change](evidence/day-10-02-forced-password-change.png)

Windows enforced the password change requirement.

### 03. Password Change Confirmation

![Password change confirmation](evidence/day-10-03-password-change-confirmation.png)

Windows confirmed successful employee password change.

### 04. Account Lockout Policy

![Account lockout policy](evidence/day-10-04-account-lockout-policy.png)

Account lockout threshold configured as zero invalid logon attempts.

### 05. Resultant Password Policy

![Resultant password policy](evidence/day-10-05-resultant-password-policy.png)

No resultant fine-grained password policy object returned.

## Verified Outcome

Completed administrative password recovery and verified password change enforcement.

Successful desktop access was recorded in the original lab activity.

The account was already unlocked. An actual account lockout or administrative unlock was not demonstrated.

Existing domain security policies were preserved.

## Competencies Demonstrated

- Active Directory password administration
- Account recovery troubleshooting
- Password change verification
- Account lockout policy analysis
- Fine-grained password policy assessment

## Supporting Documentation

[Investigation Notes](investigation-notes.md)
