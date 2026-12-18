
# Day 14 | Password Policies & Account Lockout

## Overview

Investigated Active Directory password policies and account lockout enforcement within the existing corp.local domain.

I identified that the domain lockout threshold was disabled, configured account lockout protection, and validated its effectiveness through controlled failed authentication attempts, Windows Security Event ID 4740, and account recovery.

## Technical Activities

- Reviewed the existing domain password and account lockout policies.
- Identified an effective account lockout threshold of `Never`.
- Configured a threshold of 5 invalid attempts, with a 30-minute lockout duration and counter reset period.
- Refreshed Group Policy and independently verified the effective domain settings.
- Prepared the `dcarter` test account and established a successful authentication baseline.
- Generated five controlled incorrect password attempts.
- Confirmed the account was locked in Active Directory.
- Investigated Security Event ID 4740 on DC01.
- Unlocked the account and verified successful recovery.

## Evidence

### 01. Initial Domain Policy Baseline

![Initial domain policy baseline](evidence/01_day-14-effective-domain-baseline.png)

`net accounts /domain` showed that the account lockout threshold was `Never`.

### 02. Account Lockout Policy Configuration

![Account lockout policy configuration](evidence/02_day-14-configured-lockout-policy.png)

Configured five invalid attempts, a 30-minute lockout duration, and a 30-minute counter reset period.

### 03. Effective Policy Validation

![Effective account lockout policy](evidence/03_day-14-effective-policy-validation.png)

Confirmed that the effective lockout threshold changed from `Never` to five attempts.

### 04. Confirmed Account Lockout

![Confirmed account lockout](evidence/04_day-14-confirmed-account-lockout.png)

After the controlled failed authentication attempts, `dcarter` showed `LockedOut: True`.

### 05. Windows Security Event 4740

![Account lockout Event ID 4740](evidence/05_day-14-event-4740.png)

DC01 recorded Event ID 4740 identifying `dcarter` as the locked account and WIN11-CLIENT as the caller computer.

### 06. Account Recovery Verification

![Account recovery verification](evidence/06_day-14-unlocked-account-state.png)

Following the administrative unlock, independent verification confirmed `LockedOut: False`.

## Verified Outcome

Successfully configured and validated Active Directory account lockout protection using a controlled authentication test.

The account lockout was confirmed through Active Directory account state and Security Event ID 4740. Recovery was verified through the unlocked account state and successful workstation authentication.

**Disposition:** Authorized controlled test. No security incident was established.

Event IDs 4625, 4624, 4767, and 4739 were not independently captured during this exercise.

## Competencies Demonstrated

- Active Directory password policy assessment
- Group Policy configuration and verification
- Account lockout enforcement testing
- PowerShell-based identity investigation
- Windows Security Event ID 4740 analysis
- Authentication telemetry correlation
- Account recovery and independent validation
- Evidence-based investigation and documentation

## Supporting Documentation

[Investigation Notes](investigation-notes.md)
