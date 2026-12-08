
# 90 Days of SOC Tier 1 and Tier 2 Mastery

### Building Practical SOC Analyst Skills Through Real Home Lab Investigations

## Project Overview

This repository documents my 90-day hands-on journey toward developing practical SOC Tier 1 and Tier 2 investigation skills, with a progression toward Detection Engineering.

I use my cybersecurity home lab to practice Active Directory administration, Windows endpoint security, SIEM investigations, alert triage, incident analysis, and detection engineering.

The objective is not simply to install tools or generate alerts. It is to understand system behavior, recognize suspicious patterns, investigate supporting evidence, and make defensible security decisions.

The project also incorporates simulated Managed Security Service Provider (MSSP) workflows, including customer communication, case handling, escalation, and service-level targets.

Each completed exercise is supported by technical documentation, genuine lab screenshots, verified observations, and investigation notes.

**Career direction:** Remote SOC Tier 1 Analyst, progressing toward Tier 2 investigations and Detection Engineering, including MSSP environments.

This is an independent learning project, not a claim of professional SOC or MSSP employment experience.

---

## Project Progress

| Metric | Current Status |
|---|---|
| Completed exercises | 11 of 90 |
| Overall progress | 12.2% |
| Current phase | Phase 01 |
| Phase 01 progress | 11 of 20 |
| Remaining exercises | 79 |
| Latest completed exercise | Day 11 |
| Next exercise | Day 12 |
| Completed capstones | 0 of 7 |
| Overall status | In progress |

**Latest completed exercise:** Day 11 | Employee Offboarding & Account Disablement

**Next exercise:** Day 12 | Troubleshoot Domain Login Failures

**Next milestone:** Day 20 Service Desk Practical Capstone

---

## Home Lab Environment

| Component | Technology | Purpose |
|---|---|---|
| Virtualization | Proxmox VE | Hosts the isolated corporate lab |
| Domain Controller | Windows Server 2022 | Active Directory and DNS |
| Windows Client | Windows 11 | Endpoint administration and security investigations |
| Active Directory Domain | `corp.local` | Identity and access management |
| SIEM | Splunk Enterprise | Log searching, correlation, and investigations |
| Security Monitoring | Wazuh | Endpoint monitoring and rule validation |
| Endpoint Telemetry | Windows Event Logs, Sysmon, PowerShell | Security event collection and analysis |
| Network Analysis | Wireshark, Suricata | Network visibility and investigation |
| Attacker Simulation | Kali Linux when required | Controlled security testing |

Tools are introduced only when required by an exercise. Planned integrations are not represented as already deployed or operational.

To manage limited hardware resources, I run only the virtual machines and monitoring tools needed for the current task.

---

## 90-Day Learning Roadmap

| Phase | Days | Focus | Capstone | Status |
|---|---|---|---|---|
| 01 | 01 to 20 | Active Directory and Help Desk | Day 20 | In progress |
| 02 | 21 to 35 | Windows Endpoint Security | Day 35 | Not started |
| 03 | 36 to 45 | Splunk Investigation Mastery | Day 45 | Not started |
| 04 | 46 to 55 | Wazuh Monitoring and Rule Validation | Day 55 | Not started |
| 05 | 56 to 70 | Joint SOC x DFIR Investigations | Day 70 | Not started |
| 06 | 71 to 85 | Detection Engineering | Day 85 | Not started |
| 07 | 86 to 90 | Operation CORP Final SOC Simulation | Day 90 | Not started |

The roadmap preserves seven phases and seven practical capstones.

MSSP-related competencies are integrated into the existing exercises without extending the 90-day schedule.

---

## Phase 01: Active Directory and Help Desk

**Days 01 to 20**

**Progress:** 11 of 20 exercises completed (55%).

Build practical knowledge of enterprise Windows identity administration and common Help Desk operations.

Focus areas include:

- Active Directory baseline verification
- Identity and computer inventory
- Organizational units, users, and security groups
- Password resets and account unlocks
- Windows domain membership and authentication
- Employee offboarding and account disablement
- Group Policy
- Shared folders and NTFS permissions
- DNS and connectivity troubleshooting
- Help Desk ticket simulations
- Administrative verification and documentation

**Capstone:** Day 20 Service Desk Practical Capstone.

[View Phase 01 Documentation](01-active-directory-help-desk/README.md)

### Exercise Progress

| Day | Exercise | Status |
|---|---|---|
| 01 | Active Directory Baseline | Completed |
| 02 | Active Directory Identity Inventory and Account Verification | Completed |
| 03 | Domain Controller Services and DNS Verification | Completed |
| 04 | DNS & Domain Functionality | Completed |
| 05 | Forests, Domains & Organizational Units | Completed |
| 06 | Users, Security Groups & Access Design | Completed |
| 07 | Create OUs & Security Groups | Completed |
| 08 | Create Planned Enterprise User Accounts | Completed |
| 09 | Failed and Successful Logon Investigation | Completed |
| 10 | Password Resets & Account Unlocks | Completed with documented limitation |
| 11 | Employee Offboarding & Account Disablement | Completed |
| 12 | Troubleshoot Domain Login Failures | Next |
| 13 | Create and Apply Group Policy Objects | Not started |
| 14 | Password Policies & Account Lockout | Not started |
| 15 | Departmental Shared Folder | Not started |
| 16 | NTFS Permissions & Group Based Access | Not started |
| 17 | DNS & Network Troubleshooting | Not started |
| 18 | Authentication & GPO Troubleshooting | Not started |
| 19 | Help Desk Ticket Simulations | Not started |
| 20 | Service Desk Practical Capstone | Not started |

### Selected Exercise Documentation

- [Day 01: Active Directory Baseline](01-active-directory-help-desk/day-01-ad-baseline/README.md)
- [Day 09: Failed and Successful Logon Investigation](01-active-directory-help-desk/day-09-failed-successful-logon-investigation/README.md)
- [Day 10: Password Resets & Account Unlocks](01-active-directory-help-desk/day-10-password-resets-account-unlocks/README.md)

Additional individual documentation links will be included after their repository paths have been verified.

### Practical Milestones Achieved

#### Active Directory Infrastructure and Identity Administration

- Established the Active Directory lab baseline.
- Reviewed existing user and computer identities.
- Investigated domain controller services and DNS functionality.
- Examined forests, domains, and organizational units.
- Designed user and security group structures.
- Created departmental organizational units and security groups.

#### Enterprise Employee Provisioning

Created and verified three departmental employee accounts:

| Employee | Department |
|---|---|
| Sarah Mitchell | Finance |
| John Smith | HumanResources |
| Michael Johnson | Operations |

Verified departmental account placement, intended group memberships, mandatory first-logon password changes, and successful interactive Windows sign-ins.

Corrected an Operations group membership discrepancy during the provisioning exercise.

The original cause of the discrepancy was not established.

Departmental resource authorization was not tested during this exercise.

#### Authentication Investigation

Investigated Windows Security Event IDs 4625 and 4624.

Verified an incorrect-password authentication failure followed eight seconds later by a successful cached interactive logon for the same employee account.

Distinguished interactive, cached interactive, and SYSTEM service logon contexts.

The observed sequence was classified as expected controlled lab activity.

No brute-force attack or credential compromise was established.

#### Password Recovery and Account Lockout Assessment

Successfully performed an administrative password reset for an existing employee account.

Verified:

- Administrative password reset confirmation.
- Mandatory password-change enforcement.
- Successful employee password change.
- Successful Windows client sign-in.
- Existing account lockout state.
- Default Domain Policy lockout configuration.
- Resultant fine-grained password policy query.

**Documented limitation:** An actual administrative account unlock was not performed. The account was already unlocked, and the inspected account lockout threshold was zero.

The existing domain security configuration was preserved.

#### Employee Offboarding and Account Disablement

Investigated the account disablement workflow using an existing departmental employee account.

Verified:

- Active Directory account disablement.
- Disabled account state.
- Windows Security Event ID 4725.
- Rejected subsequent client sign-in.

The exercise demonstrated account disablement and authentication restriction within the controlled home lab.

It does not represent a complete production employee offboarding process.

---

## Phase 02: Windows Endpoint Security

**Days 21 to 35**

Investigate Windows authentication, processes, services, PowerShell activity, scheduled tasks, persistence mechanisms, and endpoint security telemetry.

Develop practical skills using Windows Security logs, Sysmon, and PowerShell event logging.

### Enterprise EDR Investigation Reasoning

Apply enterprise Endpoint Detection and Response investigation concepts using existing home lab telemetry.

Focus on:

- Process execution and parent-child relationships
- Command-line analysis
- Suspicious PowerShell activity
- User and host context
- Process timelines
- Persistence indicators
- Evidence correlation
- Investigation confidence and limitations
- Containment and escalation reasoning

These exercises simulate EDR investigation reasoning without claiming access to enterprise EDR products or capabilities that have not been verified.

**Capstone:** Day 35 Windows Endpoint Investigation.

**Status:** Not started.

---

## Phase 03: Splunk Investigation Mastery

**Days 36 to 45**

Practice log searching, filtering, event counting, distinct value analysis, timeline reconstruction, and event correlation using Splunk Search Processing Language (SPL).

Focus on:

- Authentication event analysis
- Process activity investigation
- Time-based patterns
- Event frequency and distinct values
- Cross-event correlation
- Evidence-based conclusions
- Investigation documentation

The priority is interpreting evidence rather than writing unnecessarily complex queries.

**Capstone:** Day 45 SIEM Investigation Assessment.

**Status:** Not started.

---

## Phase 04: Wazuh Monitoring and Rule Validation

**Days 46 to 55**

Explore endpoint monitoring, alert generation, rule behavior, alert validation, and the relationship between collected telemetry and security detections.

Focus on:

- Agent and telemetry verification
- Alert interpretation
- Rule identification
- Expected versus observed behavior
- Alert validation
- False-positive analysis
- Investigation evidence
- Detection limitations

**Capstone:** Day 55 Wazuh Monitoring Assessment.

**Status:** Not started.

---

## Phase 05: Joint SOC x DFIR Investigations

**Days 56 to 70**

Connect Active Directory, Windows endpoint activity, authentication evidence, and SIEM telemetry to investigate realistic security scenarios.

Practice collaboration between SOC triage and Digital Forensics and Incident Response (DFIR) investigation workflows.

Focus on:

- Alert intake and initial triage
- Incident severity classification
- Investigation hypotheses
- Evidence collection and correlation
- Timeline reconstruction
- Escalation decisions
- Case documentation
- Analyst handover
- Evidence gaps and limitations

### MSSP Operational Competencies

The following operational practices are incorporated into the existing exercises.

**1. Customer-Facing Incident Reporting**

Prepare two reporting perspectives when appropriate:

- Internal technical investigation report
- Nontechnical customer-facing incident summary

Reports should distinguish confirmed facts, investigation findings, uncertainty, business impact, and recommended next steps.

**2. Simulated Multi-Customer Case Handling**

Use two fictional customer environments:

- `CORP-A`
- `CORP-B`

Practice customer identification, case separation, investigation context, and customer-specific reporting.

These are fictional case records. They do not represent actual customers or a production multi-tenant MSSP platform.

**3. Simulated SLA Management**

Practice acknowledgment prioritization using the following training targets:

| Severity | Acknowledgment Target |
|---|---|
| Critical | 15 minutes |
| High | 30 minutes |
| Medium | 2 hours |
| Low | 8 hours |

For each applicable scenario, document the simulated alert arrival time, acknowledgment time, severity, and whether the target was met.

These targets are training assumptions, not contractual service-level agreements.

**4. SOC and DFIR Collaboration**

Practice determining when an alert requires deeper investigation, additional evidence, containment recommendations, or escalation.

Document the reason for escalation and the information required by the receiving analyst.

**Capstone:** Day 70 Joint SOC x DFIR Investigation.

**Status:** Not started.

---

## Phase 06: Detection Engineering

**Days 71 to 85**

Develop and validate detection logic using controlled activity and observable telemetry.

Focus on:

- Detection hypotheses
- Baseline behavior
- Event selection and correlation
- Detection rule validation
- False positives and false negatives
- Threshold tuning
- Detection coverage and limitations
- Investigation usefulness
- Operational detection impact

Where relevant, assess whether detection logic helps analysts prioritize cases, reduce unnecessary alerts, identify meaningful activity, and make defensible decisions.

Document the trade-offs between detection coverage, false positives, telemetry availability, and operational effort.

**Capstone:** Day 85 Detection Engineering Assessment.

**Status:** Not started.

---

## Phase 07: Operation CORP

**Days 86 to 90**

Complete a final practical SOC simulation involving alert queue triage, investigation, case management, escalation, evidence handling, and analyst handover.

The final blind-shift assessment brings together skills developed throughout the roadmap.

### Assessment Areas

- Alert intake and prioritization
- Tier 1 triage decisions
- Tier 2 investigation reasoning
- Endpoint and identity evidence correlation
- Internal technical documentation
- Customer-facing incident communication
- Fictional customer case separation
- Simulated SLA acknowledgment tracking
- Escalation and handover
- Detection feedback and improvement recommendations

The objective is to demonstrate a complete SOC investigation workflow while clearly identifying any skills that remain partially demonstrated or untested.

**Final Capstone:** Day 90 Operation CORP Assessment.

**Status:** Not started.

---

## My SOC Investigation Methodology

I use a consistent investigation process throughout the project.

1. Establish expected behavior and baseline activity.
2. Generate or identify observable activity.
3. Compare expected and actual telemetry.
4. Form an initial investigation hypothesis.
5. Triage relevant events.
6. Correlate evidence across available sources.
7. Separate observations from interpretations.
8. Identify missing evidence and limitations.
9. Determine an evidence-based disposition.
10. Document findings and review detection opportunities.

My investigation notes also follow a five-part reasoning structure:

**Observation → Interpretation → Correlation → Initial Disposition → Why**

A security alert is a starting point for investigation, not automatic proof of compromise.

---

## Documentation and Evidence Standards

Each completed exercise includes:

- A practical technical README
- Selected genuine home lab screenshots
- Professionally named evidence files
- Structured investigation notes
- Verified observations and interpretations
- Relevant evidence gaps and limitations
- An evidence-based outcome
- A documented next action

Screenshots are embedded directly into the daily README.

Investigation notes provide technical reasoning, findings, limitations, disposition, and analyst handover.

Evidence must come from actual exercises, not generated representations of completed lab activity.

### Daily Documentation Structure

Each exercise follows a consistent repository structure:

    day-NN-exercise-name/
    ├── README.md
    ├── investigation-notes.md
    └── evidence/
        ├── README.md
        └── Original lab screenshots

### Evidence Integrity Rules

- No fabricated screenshots or investigation results
- No unsupported claims of detection success
- No publication of passwords, secrets, or sensitive credentials
- No simulated exercise presented as production SOC experience
- No planned tool integration described as operational without verification
- No completed day marked without supporting evidence
- No untested activity represented as successfully demonstrated

### Practical Exercise Discipline

Each daily practical exercise is limited to one hour, prioritizing essential hands-on activities, meaningful verification, and relevant evidence.

Existing infrastructure and completed exercises are reused rather than unnecessarily recreated.

---

## MSSP Competency Evidence Matrix

The following matrix tracks practical competency development across the existing roadmap.

| Competency | Planned Days | Evidence Required | Current Status |
|---|---|---|---|
| Enterprise EDR investigation reasoning | 21 to 35 | Process analysis, telemetry correlation, investigation notes | Not yet tested |
| Customer-facing incident reporting | 56 to 70 | Internal report and customer summary | Not yet tested |
| Multi-customer case handling | 56 to 70 | Fictional CORP-A and CORP-B case records | Not yet tested |
| Simulated SLA management | 56 to 70 | Severity, acknowledgment timestamps, target comparison | Not yet tested |

### Assessment Definitions

**Demonstrated:** Practical exercise completed with verifiable supporting evidence.

**Partially demonstrated:** Some relevant skills or evidence exist, but the competency has not been fully validated.

**Not yet tested:** The competency has not yet been assessed through the required practical exercise.

Competency statuses will be updated as supporting evidence becomes available.

The completed Active Directory exercises provide foundational identity administration and investigation skills but do not independently establish the four MSSP competencies.

---

## Current Verified Skills

Based on the completed exercises through Day 11:

| Skill | Current Assessment |
|---|---|
| Active Directory baseline verification | Demonstrated |
| Identity and account inventory | Demonstrated |
| Domain controller services and DNS verification | Demonstrated |
| Organizational unit administration | Demonstrated |
| Security group administration | Demonstrated |
| Employee account provisioning | Demonstrated |
| Group membership verification | Demonstrated |
| Interactive domain account authentication | Demonstrated |
| Windows authentication event analysis | Demonstrated |
| Administrative password reset | Demonstrated |
| Forced password-change verification | Demonstrated |
| Account lockout policy assessment | Demonstrated |
| Administrative account unlock | Not yet tested |
| Employee account disablement | Demonstrated |
| Disabled account authentication restriction | Demonstrated |
| Production employee offboarding | Not yet tested |

These assessments apply only to the documented home lab exercises.

They do not establish professional production experience.

---

## Project Outcomes

By the end of the program, the goal is to build a verifiable portfolio demonstrating practical ability in:

- Windows and Active Directory administration
- Security event analysis
- Endpoint investigation reasoning
- SIEM searching and correlation
- Alert triage and incident investigation
- SOC and DFIR collaboration
- Incident documentation and escalation
- Customer-oriented security reporting
- Simulated MSSP operational workflows
- Detection development and validation

These are intended learning outcomes, not claims that every competency has already been achieved.

---

## Current Checkpoint

**Completed:** 11 of 90 days

**Overall progress:** 12.2%

**Current phase:** Phase 01, Active Directory and Help Desk

**Phase progress:** 55%

**Latest completed exercise:** Day 11 | Employee Offboarding & Account Disablement

**Next exercise:** Day 12 | Troubleshoot Domain Login Failures

**Next milestone:** Day 20 Service Desk Practical Capstone

**Overall status:** In progress

Progress is updated only after each practical exercise has been completed, verified, and documented.

---

## Author

**WilliamInCyber**

Cybersecurity learner building practical skills in SOC operations, Windows security investigations, SIEM monitoring, incident analysis, and detection engineering.

[GitHub Profile](https://github.com/WiLL75G)

---

*This repository documents an evidence-driven learning journey. All completed work is based on verified home lab exercises, and future activities are clearly identified as planned.*

*90 days. Real evidence. One connected journey.*

  
