

# Day 15 | Departmental Shared Folder

## Overview

Configured a Finance departmental shared folder within the existing corp.local Active Directory environment.

I verified Finance security group membership, created the departmental directory, configured SMB share permissions, and investigated local network access and connection identity.

The objective was to establish group-based departmental file sharing and verify the configuration before applying NTFS access controls.

## Technical Activities

- Verified Sarah Mitchell's membership in the Finance security group.
- Created the `C:\Shares\Finance` directory on DC01.
- Configured the `Finance` SMB share using PowerShell.
- Granted Administrators Full access and `CORP\GG_Finance_Users` Read access at the share level.
- Independently verified the configured SMB share permissions.
- Tested local UNC path accessibility.
- Examined the SMB connection identity to identify authentication context limitations.

## Evidence

### 01. Finance Security Group Membership

![Finance group membership](evidence/01-finance-group-membership.webp)

Verified Sarah Mitchell's membership in the Finance security group.

### 02. Departmental Directory Creation

![Finance directory creation](evidence/02-finance-directory-created.webp)

Created the Finance directory at `C:\Shares\Finance`.

### 03. SMB Share Creation

![Finance SMB share creation](evidence/03-smb-share-created.webp)

Created the Finance share with group-based access permissions.

### 04. SMB Share Permission Verification

![Finance share permissions](evidence/04-smb-share-permissions.webp)

Confirmed Administrators had Full access and Finance users had Read access at the SMB share level.

### 05. Local UNC Path Verification

![Finance UNC path verification](evidence/05-local-unc-listing.webp)

Successfully listed the Finance share through `\\DC01\Finance`.

### 06. SMB Connection Identity

![SMB connection identity](evidence/06-smb-connection-identity.webp)

The SMB connection reported `CORP\Administrator` as the username and `CORP\sarah.mitchell` as the credential identity.

## Verified Outcome

Successfully created the Finance departmental folder and configured its SMB share permissions.

The share configuration and local UNC path accessibility were verified.

The local connection did not independently demonstrate effective access under Sarah Mitchell's identity because the SMB connection reported the Administrator username.

Independent NTFS permission enforcement and authorized versus unauthorized remote access were outside the verified scope of this exercise.

## Competencies Demonstrated

- Active Directory security group verification
- Windows Server file sharing administration
- PowerShell-based SMB share configuration
- Group-based share permission management
- UNC path connectivity verification
- SMB authentication context investigation
- Evidence-based technical documentation

## Supporting Documentation

[Investigation Notes](investigation-notes.md)
