
# Day 16 | NTFS Permissions and Group Based Access

## Overview

Configured and investigated NTFS permissions for the existing Finance departmental share within the corp.local Active Directory environment.

I restricted folder access using the Finance security group, verified authorized read access from an independent macOS SMB client, and investigated a nonmember access denial using Windows Security telemetry.

The objective was to validate group-based access controls while distinguishing successful authentication from authorization.

## Technical Activities

- Disabled NTFS permission inheritance on `C:\Shares\Finance`.
- Granted `CORP\GG_Finance_Users` Read and Execute permissions.
- Preserved Full Control for SYSTEM and Administrators.
- Verified the final NTFS access control list using `icacls`.
- Confirmed Sarah Mitchell's Finance group membership.
- Created a test file to validate authorized access.
- Investigated an inconclusive local write test involving administrative credentials.
- Verified authenticated, read-only SMB access from macOS.
- Tested access using a valid nonmember account.
- Correlated the denied SMB access with successful credential validation in Security Event ID 4776.

## Evidence

### 01. NTFS Permission Configuration

![Final NTFS permissions](evidence/01-ntfs-final-acl.webp)

Verified that Finance users had Read and Execute permissions while SYSTEM and Administrators retained Full Control.

### 02. Authorized Finance User Access

![Authorized Finance access](evidence/02-finance-authorized-read.webp)

Confirmed that `CORP\sarah.mitchell` could open and read the Finance test file through SMB.

### 03. Write Restriction Observation

![Finance write restriction](evidence/03-write-test-locked.webp)

The remote file editor reported that the file was locked, with no successful remote modification demonstrated.

### 04. Read-Only SMB Connection

![Read-only SMB mount](evidence/04-finance-read-only-smb-mount.webp)

The macOS mount confirmed an authenticated connection as `CORP\sarah.mitchell` with read-only access.

### 05. Nonmember Access Denial

![Nonmember access denied](evidence/05-nonmember-access-denied.webp)

The independent SMB access attempt using `CORP\dcarter` was denied.

### 06. Credential Validation Correlation

![Nonmember credential validation](evidence/06-nonmember-credential-validation.webp)

DC01 recorded Security Event ID 4776 with result code `0x0`, confirming successful credential validation despite the SMB access denial.

## Verified Outcome

Successfully configured and verified group-based NTFS permissions for the Finance departmental folder.

An authorized Finance user could read the shared file through an authenticated, read-only SMB connection. A nonmember with successfully validated credentials was denied access.

The investigation demonstrated the distinction between authentication and authorization.

The initial local write test was inconclusive because of administrative execution context. The remote tests confirmed practical read-only access but did not isolate NTFS enforcement from the existing restrictive SMB share permissions.

No security incident was established.

## Competencies Demonstrated

- Windows NTFS access control configuration
- Active Directory security group authorization
- Permission inheritance management
- PowerShell and `icacls` troubleshooting
- SMB authentication and access validation
- Authorized and unauthorized access testing
- Windows Security Event ID 4776 analysis
- Authentication and authorization correlation
- Evidence-based investigation and documentation

## Supporting Documentation

[Investigation Notes](investigation-notes.md)
