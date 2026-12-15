
# Phase 01 | Active Directory & Help Desk

**Days:** 01 to 20

## Overview

This phase develops practical Active Directory administration, identity management, Windows domain support, and Help Desk troubleshooting skills.

The focus is on performing real administrative tasks, investigating authentication and access problems, and validating outcomes through genuine lab evidence.

These foundational skills support later SOC investigations involving identity security, Windows authentication, access controls, and endpoint activity.

## Lab Environment

| Component | Purpose |
|---|---|
| Proxmox VE | Virtualization platform |
| Windows Server 2022 (DC01) | Active Directory Domain Services and DNS |
| Windows 11 (WIN11-CLIENT) | Domain-joined workstation |
| corp.local | Isolated Active Directory domain |
| PowerShell | Administration, troubleshooting, and verification |
| Windows Event Viewer | Authentication and security event investigation |

## Learning Objectives

- Establish and verify Active Directory and DNS baselines.
- Manage organizational units, users, computers, and security groups.
- Perform account provisioning, password resets, and account recovery.
- Investigate successful and failed authentication activity.
- Troubleshoot domain membership and computer trust failures.
- Configure, apply, and verify Group Policy Objects.
- Implement group-based access controls and NTFS permissions.
- Investigate realistic Help Desk incidents using Windows telemetry.
- Document technical decisions, evidence, limitations, and verified outcomes.

## Progress

**12 of 20 exercises completed (60%).**

Day 13 remains on hold pending completion of the historical portfolio audit.

| Day | Exercise | Audit Status |
|---|---|---|
| 01 | [Active Directory Baseline & Identity Inventory](day-01-ad-baseline/) | Documentation approved |
| 02 | [Identity Inventory](day-02-identity-inventory/) | Pending |
| 03 | [AD & DNS Verification](day-03-ad-dns-verification/) | Pending |
| 04 | [DNS & Domain Functionality](day-04-dns-domain-functionality/) | Pending |
| 05 | [Forests, Domains & OUs](day-05-forests-domains-ous/) | Pending |
| 06 | [Users, Security Groups & Access Design](day-06-users-security-groups-access-design/) | Pending |
| 07 | [Create OUs & Security Groups](day-07-create-ous-security-groups/) | Pending |
| 08 | [Create Planned Enterprise User Accounts](day-08-create-planned-enterprise-user-accounts/) | Pending |
| 09 | [Failed & Successful Logon Investigation](day-09-failed-successful-logon-investigation/) | Pending |
| 10 | [Password Resets & Account Unlocks](day-10-password-resets-account-unlocks/) | Pending |
| 11 | [Employee Offboarding & Account Disablement](day-11-employee-offboarding-account-disablement/) | Documentation pending |
| 12 | [Troubleshoot Domain Login Failures](day-12-troubleshoot-domain-login-failures/) | Documentation pending |
| 13–19 | Remaining exercises | Not started |
| 20 | Service Desk Practical Capstone | Not started |

## Documentation Standard

Each daily project follows the same structure:

- **README.md:** Concise, recruiter-facing technical overview with selected screenshots.
- **investigation-notes.md:** Verified actions, findings, analyst reasoning, disposition, and evidence gaps.
- **evidence/:** Original screenshots supporting documented technical outcomes.

Evidence selection prioritizes the strongest 1–6 screenshots where sufficient.

Documentation distinguishes verified observations from interpretations, assumptions, and unresolved findings.

Historical evidence gaps are recorded honestly. No results or professional experience are fabricated.

## Capstone

**Day 20 | Service Desk Practical Capstone**

Apply the phase's identity administration, authentication troubleshooting, access control, and incident documentation skills in a connected practical exercise.

Validate the outcome using genuine technical evidence and a defensible analyst assessment.

## Navigation

[Return to Main Roadmap](../README.md)

