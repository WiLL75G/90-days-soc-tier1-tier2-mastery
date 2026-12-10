# Day 07 | Create OUs & Security Groups

**Activity:** Departmental OU and security group administration  
**Environment:** DC01, Windows Server 2022, corp.local  
**Tools:** Active Directory Users and Computers (ADUC)

## 1. Objective

Extend the existing directory structure by creating departmental OUs and security groups while verifying object types, locations and membership states.

## 2. Technical Actions

- Inspected the four existing Day 06 security groups.
- Created three departmental OUs with accidental deletion protection selected.
- Created departmental security groups.
- Identified and corrected the incorrect HR object type.
- Inspected the final group inventory and membership lists.

## 3. Verified Findings

Departmental OUs created under `corp.local/CorpOps/Employees`:

- Finance
- HumanResources
- Operations

Security groups created under `corp.local/CorpOps/IT`:

| Group | Intended Configuration |
|---|---|
| GG_Finance_Users | Global Security |
| GG_HR_Users | Global Security |
| GG_Operations_Users | Global Security |

The final IT inventory contained seven security groups, including four existing Day 06 groups.

Finance group membership was empty in the referenced evidence.

## 4. Analyst Assessment

GG_HR_Users was initially created as an OU rather than a security group.

The correct group was subsequently created, and the incorrect OU was no longer visible.

Object names do not establish object classes, assigned privileges or effective permissions.

## 5. Evidence Gaps

- Intermediate HR OU cleanup actions were not fully documented.
- Operations group scope and HR and Operations membership states lack individually referenced evidence.
- Administrative timestamps and Security events were not collected.
- Effective permissions, Group Policy and AGDLP implementation were not validated.

## 6. Disposition

Departmental directory structure established. HR object type discrepancy corrected in the final observed configuration.

Authorized administrative lab activity. No security incident established.

## 7. Analyst Handover

Preserve existing departmental OUs and security groups without recreating them.

For future directory changes, correlate object configuration with applicable Security events 5136, 5137, 5141 and 4727.

These events were not collected during Day 07.

## 8. Next Action

Continue with Day 08: Create Planned Enterprise User Accounts.
