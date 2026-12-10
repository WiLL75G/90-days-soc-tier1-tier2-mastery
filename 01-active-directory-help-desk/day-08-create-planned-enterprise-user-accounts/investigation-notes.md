# Day 08 | Create Planned Enterprise User Accounts

**Activity:** Identity provisioning and authentication verification  
**Environment:** DC01, WIN11-CLIENT, corp.local  
**Tools:** Active Directory Users and Computers (ADUC), Windows 11

## 1. Objective

Provision three departmental employee accounts and verify organizational placement, group membership and first logon behavior.

## 2. Technical Actions

- Reused existing Day 07 departmental OUs and security groups.
- Created three employee accounts.
- Configured mandatory password changes at first logon.
- Inspected departmental group memberships.
- Investigated and corrected the Operations membership discrepancy.
- Tested interactive Windows sign-ins.

## 3. Verified Findings

| Employee | Username | Department | Intended Group |
|---|---|---|---|
| Sarah Mitchell | sarah.mitchell | Finance | GG_Finance_Users |
| John Smith | jsmith | HumanResources | GG_HR_Users |
| Michael Johnson | mjohnson | Operations | GG_Operations_Users |

Finance membership was documented.

Michael Johnson appeared in the Operations group after corrective action.

Sarah's password change and John's and Michael's desktop sessions were documented.

## 4. Analyst Assessment

Michael Johnson's Member Of tab displayed GG_Operations_Users while the group's Members tab appeared empty.

Reopening both properties did not resolve the discrepancy.

Michael was added through the group's Add Members dialog. Both inspected views subsequently agreed.

The original root cause remained undetermined.

Successful authentication does not establish resource authorization.

## 5. Evidence Gaps

- John Smith's HR membership lacks individually referenced evidence.
- Sarah's completed desktop session lacks dedicated screenshot evidence.
- Account creation, membership and authentication events were not correlated.
- Kerberos, SIEM and effective resource access were not validated.

## 6. Disposition

Three employee accounts provisioned. Operations membership discrepancy corrected.

All three first logon workflows were reported as successful in the original investigation record.

Authorized administrative lab activity. No security incident established.

## 7. Analyst Handover

Preserve the existing employee accounts without recreating them.

For subsequent identity investigations, correlate applicable Security events 4720, 4723, 4728, 4624 and 4625.

These events were not validated during Day 08.

## 8. Next Action

Continue with Day 09: Failed and Successful Logon Investigation.
