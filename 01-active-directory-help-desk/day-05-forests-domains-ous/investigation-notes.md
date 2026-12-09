# Day 05 | Active Directory Forests, Domains, and Organizational Units

**Case ID:** Not recorded  
**Activity:** Read only directory structure assessment  
**Environment:** DC01, Windows Server 2022, corp.local  
**Tools:** PowerShell, ADUC, Active Directory Domains and Trusts

## 1. Objective

Establish the existing forest, domain and OU structure before performing identity administration, access management or Group Policy configuration.

## 2. Technical Actions

Inspected domain properties, functional levels, organizational units, default containers and directory object attributes.

Executed the following PowerShell command:

```powershell
Get-ADForest | Select-Object Name, RootDomain, Domains
```

## 3. Verified Findings

| Component | Result |
|---|---|
| Forest | corp.local |
| Root domain | corp.local |
| Returned domains | corp.local only |
| Domain functional level | Windows Server 2016 |
| Forest functional level | Windows Server 2016 |
| CorpOps child OUs | Employees, IT, ServiceAccounts, Workstations |
| Employees object class | Organizational Unit |
| Employees deletion protection | Enabled |
| Users object class | Container |
| Users deletion protection | Disabled |
| Workstation DNS hostname | win11-client.corp.local |

User distinguished name:

```text
CN=Daniel Carter,OU=Employees,OU=CorpOps,DC=corp,DC=local
```

Computer distinguished name:

```text
CN=WIN11-CLIENT,OU=Workstations,OU=CorpOps,DC=corp,DC=local
```

## 4. Analyst Assessment

The findings support a single domain forest with separate organizational units for employee and workstation objects.

Organizational units support direct GPO linking, while default containers do not.

Directory placement does not establish effective permissions, applied policies or historical object movement.

## 5. Evidence Gaps

- Effective Group Policy application not verified.
- OU delegation and effective permissions not evaluated.
- Historical directory changes not audited.
- Authentication relationships not established.
- Interdomain and interforest trusts not tested.

## 6. Disposition

Directory structure baseline established. No configuration changes, object modifications or remediation performed. No security incident established.

Confidence: High for the recorded structural findings.

## 7. Analyst Handover

Compare future directory object locations against the recorded distinguished names.

Correlate unexpected movements or modifications with directory audit events and administrative records before attributing unauthorized activity.

## 8. Next Action

Continue with Day 06: Users, Security Groups & Access Design.
