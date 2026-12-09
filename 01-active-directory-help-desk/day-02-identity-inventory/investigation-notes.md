# Day 02 | Active Directory Identity Inventory

**Case ID:** SOC-AD-D02-001  
**Activity:** Read only identity baseline  
**Environment:** DC01, Windows Server 2022, corp.local  
**Tools:** PowerShell, ADUC  
**Account:** Daniel Carter (dcarter)

## 1. Objective

Establish an identity baseline covering account configuration, group membership, organizational attributes and recorded authentication activity.

## 2. Technical Actions

Inspected account properties, group membership, organizational information and directory attributes using ADUC.

Verified account status using PowerShell:

```powershell
Get-ADUser -Identity dcarter -Properties Enabled | Select-Object Name,Enabled
```

## 3. Verified Findings

- UPN: `dcarter@corp.local`
- Legacy logon name: `CORP\dcarter`
- Location: CorpOps Employees OU
- Account enabled: True
- Account expiration: Never
- Password never expires: Unchecked
- Reversible password encryption: Unchecked
- Displayed group membership: Domain Users
- Job title, department, company and manager: Not populated

Directory attributes (PDT):

| Attribute | Value |
|---|---|
| whenCreated | 2026-10-12 04:24:52 |
| whenChanged | 2026-10-12 04:33:17 |
| lastLogon | 2026-10-18 03:57:57 |
| lastLogonTimestamp | 2026-10-12 04:32:37 |
| logonCount | 7 |
| badPwdCount | 0 |
| lockoutTime | 0 |

## 4. Analyst Assessment

Missing organizational attributes represent a documentation gap, not a confirmed policy violation.

The differing logon timestamps are consistent with different attribute update and replication behaviors.

Logon counters do not establish a complete authentication history. Displayed group membership does not establish effective permissions.

## 5. Evidence Gaps

- Event IDs 4624 and 4625 were not reviewed.
- Account ownership and effective permissions were not validated.
- Historical modification activity was not attributed.
- The hypothetical authentication scenario was not observed telemetry.

## 6. Disposition

Identity baseline established. No account changes performed. No security incident established.

## 7. Analyst Handover

Compare subsequent account activity against this baseline. Correlate unexpected configuration, membership or authentication changes with directory audit records and security telemetry.

## 8. Next Action

Continue with Day 03 under the approved roadmap.


