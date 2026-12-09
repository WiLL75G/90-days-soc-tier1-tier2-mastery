# Day 02 | Active Directory Identity Inventory

## Overview

Inspected Daniel Carter's Active Directory account (`dcarter`) in the corp.local domain using ADUC and PowerShell.

The objective was to establish an identity baseline covering account configuration, group membership, organizational attributes and recorded authentication activity.

## Technical Activities

- Reviewed account configuration and password settings.
- Inspected direct security group membership.
- Identified missing organizational attributes.
- Examined directory timestamps, logon and lockout attributes.
- Verified account status using `Get-ADUser`.

## Evidence

### 01. Account Configuration

![Account configuration](evidence/day-02-account-settings.png)

Inspected account expiration and password settings.

### 02. Security Group Membership

![Group membership](evidence/day-02-group-membership.png)

Domain Users membership identified. No direct privileged membership observed.

### 03. Organizational Attributes

![Organizational attributes](evidence/day-02-organization-attributes.png)

Job title, department, company and manager information were missing.

### 04. Directory Metadata

![Account timestamps](evidence/day-02-account-timestamps.png)

Reviewed account creation and modification timestamps.

### 05. Authentication Attributes

![Logon attributes](evidence/day-02-logon-attributes.png)

Examined recorded logon, failed password and lockout attributes.

### 06. Account Status Verification

![Account enabled verification](evidence/day-02-account-enabled.png)

PowerShell confirmed that the account was enabled.

## Verified Outcome

Established an identity baseline without modifying account settings. Organizational documentation gaps were identified.

Effective permissions and individual authentication events were not verified. No security incident was established.

## Competencies Demonstrated

- Active Directory identity inventory
- Account configuration analysis
- Security group membership review
- PowerShell account verification
- Authentication attribute interpretation

## Supporting Documentation

[Investigation Notes](investigation-notes.md)
