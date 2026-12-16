
# Day 13 | Create and Apply Group Policy Objects — Investigation Notes

## 1. Objective

Verify the application of an existing workstation audit Group Policy Object and determine whether WIN11-CLIENT generates the expected Windows process creation telemetry.

## 2. Technical Actions

- Verified WIN11-CLIENT placement within the CorpOps Workstations OU.
- Executed `gpresult /r /scope computer` and encountered Access Denied.
- Repeated the command with administrative privileges.
- Confirmed `CORP-SOC-WORKSTATION-AUDIT-POLICY` was applied from DC01.
- Verified Process Creation auditing using `auditpol /get /subcategory:"Process Creation"`.
- Generated controlled activity using `cmd.exe /c echo DAY13-AUDIT-TEST`.
- Investigated Security Event ID 4688.
- Correlated the recorded command line and parent-child process relationship with the controlled test.

## 3. Verified Findings

| Component | Result |
|---|---|
| Workstation | WIN11-CLIENT |
| Organizational Unit | CorpOps/Workstations |
| Initial GPResult | Access Denied |
| Elevated GPResult | Successful |
| Workstation audit GPO | Applied |
| Policy source | dc01.corp.local |
| Process Creation auditing | Success and Failure |
| Security Event ID | 4688 |
| Account | localadmin |
| Parent process | powershell.exe |
| Child process | cmd.exe |
| Command marker | DAY13-AUDIT-TEST |
| Integrity level | High |

The matching Event ID 4688 recorded the controlled process execution, its parent process and command line arguments.

## 4. Analyst Assessment

**Observation:** The existing workstation audit GPO was applied, and Process Creation auditing was enabled.

**Interpretation:** The workstation was configured to generate process creation telemetry.

**Correlation:** Event ID 4688 contained the expected `powershell.exe` parent, `cmd.exe` child and `DAY13-AUDIT-TEST` command marker.

**Initial Disposition:** Authorized benign activity.

**Why:** The recorded activity matched the controlled administrative test. No malicious behavior was established.

## 5. Evidence Gaps

- Creation of the existing audit GPO was not demonstrated.
- Centralized SIEM ingestion was not verified.
- Automated alert generation was not tested.
- Detection rule effectiveness was not evaluated.
- Other intended GPO settings were not independently validated.

The evidence confirms local process creation auditing, not end-to-end SOC detection capability.

## 6. Disposition

Existing workstation audit policy verified as applied.

Effective Process Creation auditing and matching Security Event ID 4688 independently confirmed.

Controlled activity classified as authorized and benign. No security incident established.

## 7. Analyst Handover

Preserve the existing `CORP-SOC-WORKSTATION-AUDIT-POLICY`.

WIN11-CLIENT successfully generated process creation telemetry containing the expected parent process, child process and command line.

Future detection engineering exercises should separately validate centralized log ingestion, alert generation and detection effectiveness.

## 8. Next Action

Continue with Day 14: Password Policies & Account Lockout.

