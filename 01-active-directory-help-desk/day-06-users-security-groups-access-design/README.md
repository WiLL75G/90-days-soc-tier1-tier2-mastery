# Day 06 | Users, Security Groups & Access Design

## Overview

Examined Active Directory security groups, membership relationships and role based access design using ADUC on DC01.

The objective was to establish a security group baseline before creating role specific groups for IT administration, SOC analysts and Help Desk support.

## Technical Activities

- Inspected Domain Admins and Domain Users group configurations.
- Reviewed Daniel Carter's group membership.
- Examined nested group relationships.
- Created four Global Security groups in the CorpOps IT OU.
- Reviewed the AGDLP access design model.

## Evidence

### 01. Domain Admins Membership

![Domain Admins membership](evidence/day-06-01-domain-admins-membership.png)

Administrator identified as a direct member.

### 02. Employee Group Membership

![Employee membership](evidence/day-06-02-daniel-carter-group-membership.png)

Domain Users identified as Daniel Carter's primary group.

### 03. Nested Group Relationships

![Built-in Users membership](evidence/day-06-03-builtin-users-group-membership.png)

Identified Domain Users, Authenticated Users and INTERACTIVE membership.

### 04. Security Group Configuration

![Help Desk group properties](evidence/day-06-04-helpdesk-tier1-group-properties.png)

Verified Global scope and Security type.

### 05. Membership Verification

![IT Administrators membership](evidence/day-06-05-it-admins-empty-membership.png)

GG_IT_Admins contained no direct members.

### 06. Final Security Group Inventory

![Final group inventory](evidence/day-06-06-final-it-group-inventory.png)

Confirmed creation of:

- GG_HelpDesk_Tier1
- GG_HelpDesk_Tier2
- GG_SOC_Analysts
- GG_IT_Admins

## Verified Outcome

Established a role based security group structure in the IT OU.

Resource permissions, delegated privileges and effective access were not verified. The AGDLP model was reviewed but not fully implemented.

## Competencies Demonstrated

- Active Directory security group administration
- Nested membership analysis
- Role based access design
- Identity and authorization assessment
- Security group configuration verification

## Supporting Documentation

[Investigation Notes](investigation-notes.md)
