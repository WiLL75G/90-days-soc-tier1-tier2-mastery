DAY 01 | ACTIVE DIRECTORY BASELINE & IDENTITY INVENTORY

Case ID: SOC-AD-001
Activity: Read only administrative baseline
Environment: DC01, Windows Server 2022, corp.local
Tools: PowerShell and Active Directory Users and Computers

OBJECTIVE

Establish the existing Active Directory state before performing identity administration, access management or security investigations.

TECHNICAL ACTIONS

Executed the following PowerShell commands:

hostname
(Get-CimInstance Win32_ComputerSystem).Domain
Get-Service NTDS

Inspected organizational units, employee accounts, computer objects and default containers using ADUC.

VERIFIED FINDINGS

The NTDS service was running.

The CorpOps organizational unit structure was visible.

Daniel Carter's account was present in the Employees OU.

A Windows client computer object was present in the Workstations OU.

ANALYST ASSESSMENT

The findings establish an initial directory inventory for investigating subsequent identity and computer account changes.

A running NTDS service and visible directory objects do not establish successful authentication, effective permissions or overall domain health.

EVIDENCE GAPS

Hostname, domain query results, empty organizational units, default container contents and the global catalog designation were recorded but not captured in retained evidence.

Raw PowerShell output was not retained.

Authentication, DNS, Group Policy, replication, effective permissions and computer account trust were not validated.

DISPOSITION

Initial directory state confirmed within the available evidence. No configuration changes recorded. No security incident assessed.

ANALYST HANDOVER

Use this baseline when reviewing subsequent account creation, modification, deletion or movement between organizational units.

Correlate unexpected directory changes with relevant security telemetry and administrative records before determining whether the activity is suspicious.

NEXT ACTION

Continue with Day 02: Identity Inventory.

