# Day 08 | Create Planned Enterprise User Accounts

## Overview

Provisioned three departmental employee accounts in the existing corp.local Active Directory environment.

Verified account placement, security group membership and first sign-in behavior while investigating an Operations membership discrepancy.

## Technical Activities

- Created employee accounts within existing departmental OUs.
- Configured mandatory password changes at first logon.
- Assigned departmental security group memberships.
- Investigated and corrected inconsistent Operations membership views.
- Tested interactive sign-ins on WIN11-CLIENT.

## Evidence

### 01. Departmental User Inventory

![User inventory](evidence/day-08-01-departmental-user-inventory.png)

Created Sarah Mitchell, John Smith and Michael Johnson.

### 02. Finance Group Membership

![Finance membership](evidence/day-08-02-finance-group-membership.png)

Verified Sarah Mitchell's Finance group membership.

### 03. Operations Membership Discrepancy

![Membership discrepancy](evidence/day-08-03-operations-membership-discrepancy.png)

Conflicting account and group membership views observed.

### 04. Corrected Operations Membership

![Corrected membership](evidence/day-08-04-operations-membership-corrected.png)

Michael Johnson appeared in the Operations group.

### 05. Sarah Mitchell Password Change

![Password change](evidence/day-08-05-sarah-password-change.png)

Windows confirmed successful password change.

### 06. John Smith Sign-In

![John Smith sign-in](evidence/day-08-06-john-successful-signin.png)

Successful Windows desktop session observed.

### 07. Michael Johnson Sign-In

![Michael Johnson sign-in](evidence/day-08-07-michael-successful-signin.png)

Successful Windows desktop session observed.

### 08. Final Account Configuration

![Final account configuration](evidence/day-08-08-final-account-configuration.png)

Reviewed the final departmental account configuration.

## Verified Outcome

Established three departmental employee identities and corrected the Operations membership discrepancy.

The original discrepancy's root cause remained unknown. Effective departmental resource access and authentication event correlation were not verified.

## Competencies Demonstrated

- Active Directory user provisioning
- Security group membership administration
- First logon password management
- Authentication troubleshooting
- Identity configuration validation

## Supporting Documentation

[Investigation Notes](investigation-notes.md)
