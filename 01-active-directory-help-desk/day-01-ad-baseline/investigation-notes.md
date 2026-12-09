Day 01 | Active Directory Baseline & Identity Inventory

Case ID: SOC-AD-001
Activity: Read only administrative baseline
Environment: DC01, Windows Server 2022, corp.local
Tools: PowerShell, ADUC


1. Objective
--------------------------------------------------
Establish the existing Active Directory state before
performing identity administration or security investigations.


2. Technical Actions
--------------------------------------------------
Executed the following PowerShell commands:

hostname
(Get-CimInstance Win32_ComputerSystem).Domain
Get-Service NTDS

Inspected organizational units, employee accounts,
computer objects and default containers using ADUC.


3. Verified Findings
--------------------------------------------------
- NTDS service was running.
- CorpOps organizational structure was visible.
- Daniel Carter's account was present in Employees.
- Windows client computer object was present in Workstations.


4. Analyst Assessment
--------------------------------------------------
The findings establish an initial directory inventory
for investigating subsequent identity changes.

Service status and object presence do not establish
successful authentication or overall domain health.


5. Evidence Gaps
--------------------------------------------------
Hostname, domain query results, empty OUs, default
container contents and global catalog designation
were recorded but not captured in retained evidence.

Raw PowerShell output was not retained.

Authentication, DNS, Group Policy, replication,
effective permissions and computer account trust
were not validated.


6. Disposition
--------------------------------------------------
Initial directory state confirmed within available
evidence. No configuration changes recorded.
No security incident assessed.


7. Analyst Handover
--------------------------------------------------
Use this baseline when reviewing subsequent account
creation, modification, deletion or movement.

Correlate unexpected changes with security telemetry
and administrative records before determining
whether activity is suspicious.


8. Next Action
--------------------------------------------------
Day 02: Identity Inventory.

