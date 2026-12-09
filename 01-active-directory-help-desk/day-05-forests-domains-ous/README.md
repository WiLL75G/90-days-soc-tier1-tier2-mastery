# Day 05 | Active Directory Forests, Domains, and Organizational Units

## Overview

Examined the existing Active Directory forest, domain and organizational structure using Active Directory Domains and Trusts, ADUC and PowerShell.

The objective was to establish directory placement and understand its relevance to identity administration and Group Policy troubleshooting.

## Technical Activities

- Verified the forest and root domain using `Get-ADForest`.
- Confirmed domain and forest functional levels.
- Examined the CorpOps OU hierarchy.
- Distinguished organizational units from default containers.
- Verified user and computer distinguished names.

## Evidence

### 01. Domain Discovery

![Domain discovery](<evidence/01-domain-discovery(2).png>)

Identified corp.local.

### 02. Functional Levels

![Functional levels](<evidence/02-domain-functional-levels(2).png>)

Domain and forest functional levels: Windows Server 2016.

### 03. Forest Verification

![Forest query](<evidence/03-forest-root-domain-query(2).png>)

Confirmed a single domain forest.

### 04. OU Hierarchy

![OU hierarchy](<evidence/04-corpops-ou-hierarchy(2).png>)

Inspected the CorpOps organizational structure.

### 05. CorpOps Properties

![CorpOps properties](<evidence/05-corpops-ou-properties(2).png>)

Reviewed the parent OU properties.

### 06. Users Container

![Users container](<evidence/06-users-container-object-class(2).png>)

Verified the Container object class.

### 07. Employees OU

![Employees OU](<evidence/07-employees-ou-properties(2).png>)

Verified the OU object class and deletion protection.

### 08. User Properties

![User properties](<evidence/08-daniel-carter-user-properties(2).png>)

Confirmed Daniel Carter's directory location.

### 09. User Attributes

![User attributes](<evidence/09-daniel-carter-attribute-editor(2).png>)

Inspected account attributes.

### 10. User Distinguished Name

![User DN](<evidence/10-daniel-carter-distinguished-name(2).png>)

Verified the complete user DN.

### 11. Computer Properties

![Computer properties](<evidence/11-win11-client-computer-properties(2).png>)

Confirmed WIN11-CLIENT's directory location.

### 12. Computer Distinguished Name

![Computer DN](<evidence/12-win11-client-distinguished-name(2).png>)

Verified the complete computer DN.

## Verified Outcome

Established an Active Directory structural baseline without configuration changes. Effective permissions, trust relationships and Group Policy application remained untested.

## Competencies Demonstrated

- Active Directory architecture
- Forest and domain verification
- OU and container analysis
- Distinguished name interpretation
- Identity and computer object inventory

## Supporting Documentation

[Investigation Notes](investigation-notes.md)
