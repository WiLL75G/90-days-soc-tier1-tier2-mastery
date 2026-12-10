# Day 11 | Employee Offboarding & Account Disablement

## Overview

Performed a simulated employee offboarding exercise involving Michael Johnson (CORP\mjohnson) in the corp.local Active Directory environment.

The objective was to verify account disablement through administrative confirmation, directory state, security telemetry and client authentication testing.

## Technical Activities

- Identified the existing employee account.
- Disabled the account using ADUC.
- Verified account status using PowerShell.
- Investigated Windows Security Event ID 4725.
- Tested authentication on WIN11-CLIENT.

## Evidence

### 01. Account Identification

![Account identification](evidence/day-11-05-account-identification.png)

Verified Michael Johnson's directory location in the Operations OU.

### 02. Account Disablement

![Account disablement](evidence/day-11-01-account-disablement.png)

Active Directory confirmed successful account disablement.

### 03. PowerShell Status Verification

![Disabled account status](evidence/day-11-02-powershell-disabled-status.png)

The account returned Enabled = False.

### 04. Security Event 4725

![Event 4725](evidence/day-11-03-event-4725.png)

Identified CORP\Administrator as the subject and CORP\mjohnson as the affected account.

### 05. Authentication Rejection

![Disabled account sign-in](evidence/day-11-04-disabled-account-signin.png)

Windows explicitly rejected the disabled account.

## Verified Outcome

Confirmed account disablement through administrative confirmation, directory status, security telemetry and a rejected sign-in attempt.

An earlier apparent desktop access observation remained unexplained. Existing session termination and access token revocation were not verified.

No security incident was established.

## Competencies Demonstrated

- Active Directory employee offboarding
- Account disablement
- PowerShell account verification
- Windows Security event analysis
- Authentication restriction validation

## Supporting Documentation

[Investigation Notes](investigation-notes.md)
