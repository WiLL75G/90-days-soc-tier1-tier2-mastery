# Day 01 | Active Directory Baseline & Identity Inventory

## Overview

Established a read only Active Directory baseline in my corp.local home lab using Windows Server 2022 and Active Directory Users and Computers (ADUC).

The objective was to document the existing directory state before performing identity administration or security investigations.

## Technical Activities

- Checked the NTDS service on DC01 using `Get-Service NTDS`.
- Inspected the CorpOps organizational unit structure.
- Identified Daniel Carter's account in the Employees OU.
- Located the Windows client computer object in the Workstations OU.

## Evidence

### 01. NTDS Service Verification

![NTDS service running](evidence/day-01-ntds-service-running.png)

Confirmed that the NTDS service was running.

### 02. Organizational Unit Structure

![Organizational unit structure](evidence/day-01-ad-ou-structure.png)

Documented the existing Active Directory hierarchy.

### 03. Employee Account Inventory

![Employee account inventory](evidence/day-01-employee-account-inventory.png)

Identified Daniel Carter's existing employee account.

### 04. Workstation Computer Account

![Workstation computer account](evidence/day-01-workstation-computer-account.png)

Confirmed the presence of the Windows client computer object.

## Verified Outcome

Established an initial directory baseline without modifying existing objects. This provides a reference for identifying unexpected identity and computer account changes in future investigations.

Directory object presence does not confirm successful authentication, effective permissions or overall domain health.

## Competencies Demonstrated

- Active Directory administration
- Identity and computer object inventory
- PowerShell service verification
- Security baseline documentation

## Supporting Documentation

[Technical Record](technical-record.txt)
