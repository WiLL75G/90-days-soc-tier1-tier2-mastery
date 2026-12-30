
# Day 18 | Authentication & GPO Troubleshooting

## Overview

Investigated Active Directory Group Policy scope, authentication evidence, and remote administration connectivity within the corp.local home lab.

Using DC01, I examined workstation GPO inheritance, security filtering permissions, effective computer policy results, and Windows authentication events.

Because WIN11-CLIENT remained powered off due to host resource limitations, the investigation focused on DC01 rather than claiming workstation-side policy validation.

## Technical Activities

- Inventoried four existing Group Policy Objects.
- Verified that `WIN11-CLIENT` existed and was enabled in the Workstations OU.
- Inspected workstation OU policy inheritance and GPO security permissions.
- Examined DC01's applied policies using `gpresult`.
- Correlated DC01 policy results with Group Policy Operational Event ID 5312.
- Verified Domain Controllers OU inheritance.
- Tested remote RDP port accessibility and restored the existing SSH tunnel.
- Investigated historical successful RemoteInteractive authentication using Security Event ID 4624.
- Verified a current successful RDP session reconnection using Event ID 25.
- Distinguished policy scope differences from confirmed policy processing failures.

## Evidence

### 01. GPO Inventory

![GPO inventory](evidence/01-gpo-inventory.webp)

Confirmed four existing GPOs with their settings enabled.

### 02. Workstation AD Object

![Workstation AD object](evidence/02-workstation-ad-object.webp)

Verified that WIN11-CLIENT was enabled and located in the Workstations OU.

### 03. Workstation GPO Inheritance

![Workstation GPO inheritance](evidence/03-workstation-gpo-inheritance.webp)

Confirmed that the workstation audit policy and Default Domain Policy were linked within the workstation OU inheritance scope.

### 04. DC01 Effective Group Policy

![DC01 Group Policy results](evidence/05-dc01-gpresult.webp)

Identified the three GPOs applied to DC01 using `gpresult /r /scope computer`.

### 05. Group Policy Operational Event

![Group Policy Event 5312](evidence/08-group-policy-event-5312.webp)

Correlated Event ID 5312's applicable policy list with DC01's Group Policy results.

### 06. RDP Session Reconnection

![RDP reconnection Event 25](evidence/10-rdp-reconnection-event-25.webp)

Verified a successful RDP session reconnection for `CORP\Administrator`.

## Verified Outcome

Completed the adapted DC01-based authentication and Group Policy troubleshooting exercise.

The workstation audit GPO was linked within the workstation OU inheritance scope but absent from DC01's applied policy list. DC01's OU inheritance, `gpresult` output, and Event ID 5312 consistently identified the same three applicable policies.

Historical Event ID 4624 confirmed an earlier successful RemoteInteractive logon. Event ID 25 confirmed a successful session reconnection during the current exercise.

The existing SSH/RDP access path was re-established without changing GPO or infrastructure configuration.

WIN11-CLIENT remained stopped. Its actual GPO application, fresh domain-user authentication, and secure-channel health were not tested. No controlled GPO failure or remediation was demonstrated.

## Competencies Demonstrated

- Active Directory Group Policy troubleshooting
- GPO inheritance and scope analysis
- GPO security permissions assessment
- Resultant Set of Policy interpretation
- Windows Group Policy event correlation
- Security Event ID 4624 analysis
- RDP session event investigation
- SSH tunnel and TCP connectivity troubleshooting
- Evidence-based analyst assessment
- Technical investigation limitations and handover

## Supporting Documentation

[Investigation Notes](investigation-notes.md)
