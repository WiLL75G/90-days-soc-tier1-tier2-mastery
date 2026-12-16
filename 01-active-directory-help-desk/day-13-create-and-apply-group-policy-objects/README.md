
# Day 13 | Create and Apply Group Policy Objects

## Overview

Investigated Group Policy application and Windows process creation auditing within the existing corp.local Active Directory environment.

I verified that WIN11-CLIENT received the existing CORP-SOC-WORKSTATION-AUDIT-POLICY, confirmed the effective audit configuration, and generated controlled process activity to validate Security Event ID 4688.

The objective was to establish whether the applied security policy produced usable endpoint telemetry rather than relying on configuration status alone.

## Technical Activities

- Verified WIN11-CLIENT placement within the Workstations organizational unit.
- Investigated an initial Access Denied error when querying computer-level Group Policy.
- Confirmed applied Group Policy Objects using elevated PowerShell.
- Verified Process Creation auditing was enabled for Success and Failure.
- Generated controlled activity using `cmd.exe /c echo DAY13-AUDIT-TEST`.
- Investigated Windows Security Event ID 4688.
- Correlated the recorded process, parent process, and command line with the controlled test.
- Classified the observed activity as authorized and benign.

## Evidence

### 01. Group Policy Verification Challenge

![Group Policy access denied](evidence/02_day-13-gpresult-access-denied.png)

The initial `gpresult /r /scope computer` command returned Access Denied in a non-elevated session.

### 02. Applied Group Policy Objects

![Applied Group Policy Objects](evidence/03_day-13-gpresult-applied-gpos.png)

An elevated query confirmed that WIN11-CLIENT received CORP-SOC-WORKSTATION-AUDIT-POLICY from DC01.

### 03. Effective Audit Policy

![Process Creation audit policy](evidence/04_day-13-auditpol-process-creation.png)

`auditpol` confirmed that Process Creation auditing was enabled for Success and Failure.

### 04. Process Creation Event Correlation

![Windows Security Event 4688](evidence/06_day-13-test-4688-event.png)

Event ID 4688 recorded the controlled `cmd.exe` execution, its PowerShell parent process, and the `DAY13-AUDIT-TEST` command line.

## Verified Outcome

The existing workstation audit policy was confirmed as applied, and the effective Process Creation audit configuration was validated.

Windows Security Event ID 4688 captured the controlled process execution with the expected parent-child relationship and command line.

**Disposition:** Authorized benign activity.

The exercise verified local process creation telemetry. Creation of the GPO itself, centralized SIEM ingestion, alert generation, and detection rule effectiveness were not independently demonstrated.

## Competencies Demonstrated

- Active Directory organizational unit verification
- Group Policy application troubleshooting
- Effective Windows audit policy validation
- PowerShell-based security event investigation
- Windows Security Event ID 4688 analysis
- Parent-child process correlation
- Evidence-based activity classification
- Security telemetry validation

## Supporting Documentation

[Investigation Notes](investigation-notes.md)

