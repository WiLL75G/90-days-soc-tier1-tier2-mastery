# Day 07 | Create OUs & Security Groups

## Overview

Extended the existing Active Directory structure by creating departmental organizational units and security groups for Finance, Human Resources and Operations.

The exercise included identifying and correcting an incorrectly created directory object.

## Technical Activities

- Reviewed the existing Day 06 security groups.
- Created three departmental OUs under Employees.
- Created three departmental security groups under IT.
- Identified and corrected an incorrect HR object type.
- Verified the final directory inventory.

## Evidence

### 01. Existing Security Groups

![Existing security groups](evidence/day-07-01-existing-it-groups.png)

Confirmed the four existing Day 06 groups.

### 02. Departmental OUs

![Departmental OUs](evidence/day-07-02-departmental-ous.png)

Created Finance, HumanResources and Operations OUs.

### 03. Finance Group Configuration

![Finance group](evidence/day-07-03-finance-group-configuration.png)

Global scope and Security type selected.

### 04. Incorrect HR Object

![Incorrect HR object](evidence/day-07-04-incorrect-hr-ou.png)

GG_HR_Users was incorrectly created as an OU.

### 05. Corrected HR Group

![Corrected HR group](evidence/day-07-05-correct-hr-group.png)

Selected the correct Global Security group configuration.

### 06. HR Group Verification

![HR group verification](evidence/day-07-06-hr-group-verified.png)

Correct group present. Incorrect OU no longer visible.

### 07. Final Group Inventory

![Final group inventory](evidence/day-07-07-final-group-inventory.png)

Seven security groups present, including three new departmental groups.

### 08. Membership Verification

![Finance group membership](evidence/day-07-08-finance-empty-members.png)

No direct Finance group members observed.

## Verified Outcome

Established departmental OU and security group structures while preserving existing Day 06 objects.

The incorrect HR object was corrected. Intermediate cleanup actions were not fully documented.

Effective permissions, resource access and Group Policy application remained untested.

## Competencies Demonstrated

- Organizational unit administration
- Security group creation
- Directory object classification
- Configuration troubleshooting
- Role based access design

## Supporting Documentation

[Investigation Notes](investigation-notes.md)
