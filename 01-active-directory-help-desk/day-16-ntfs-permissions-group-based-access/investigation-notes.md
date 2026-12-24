
# Day 16 | NTFS Permissions and Group Based Access — Investigation Notes

## 1. Objective

Configure and validate NTFS permissions for the existing Finance departmental share in the corp.local Active Directory environment.

Verify authorized read access, investigate write restrictions, and determine whether a nonmember with valid credentials is denied access.

## 2. Technical Actions

- Disabled NTFS inheritance on `C:\Shares\Finance` using `icacls`.
- Granted `CORP\GG_Finance_Users` Read and Execute permissions.
- Removed unnecessary granted permissions and verified the final ACL.
- Confirmed Sarah Mitchell's Finance group membership.
- Created `read-test.txt` for access validation.
- Investigated an inconclusive local write test using `runas /netonly`.
- Inspected file ownership and the administrative execution context.
- Tested SMB connectivity from macOS on TCP port 445.
- Identified an expired password preventing Sarah's initial authentication.
- Investigated Security Events 4625 and 4776 associated with the failed authentication attempts.
- Reset the lab account password and verified its updated state.
- Confirmed authorized file access through an independent macOS SMB connection.
- Verified the authenticated SMB mount was read-only.
- Selected `dcarter` as an enabled nonmember account with a valid password.
- Confirmed the nonmember's SMB access attempt was denied.
- Correlated the denial with successful credential validation in Event ID 4776.

## 3. Verified Findings

| Component | Result |
|---|---|
| Domain | corp.local |
| Server | DC01 |
| Finance directory | `C:\Shares\Finance` |
| SMB share | `\\DC01\Finance` |
| Finance security group | `GG_Finance_Users` |
| Finance NTFS permissions | Read and Execute |
| SYSTEM permissions | Full Control |
| Administrators permissions | Full Control |
| Authorized user | `sarah.mitchell` |
| Authorized remote read | Successful |
| SMB mount | Read-only |
| Nonmember account | `dcarter` |
| Nonmember SMB access | Denied |
| Nonmember credential validation | Event ID 4776, code `0x0` |
| Initial local write test | Inconclusive |

The final NTFS ACL contained the intended Finance group permissions.

The independent macOS test demonstrated authenticated, read-only access for Sarah Mitchell.

The nonmember test demonstrated an SMB authorization failure despite successful credential validation.

## 4. Analyst Assessment

**Observation:** Finance users had Read and Execute NTFS permissions. Sarah successfully accessed the shared file through an authenticated, read-only SMB connection. The nonmember account was denied access.

**Interpretation:** The observed access behavior was consistent with the configured group-based permissions and existing restrictive SMB share settings.

**Correlation:** DC01 recorded successful credential validation for `dcarter` in Event ID 4776, while the corresponding SMB access attempt was denied.

**Initial Disposition:** Authorized access control validation completed.

**Why:** The evidence demonstrated successful authentication without authorization for the nonmember, while the Finance group member could read the departmental file.

No malicious activity was established.

## 5. Evidence Gaps

- The initial local write test was inconclusive because `runas /netonly` retained the local administrative execution context.
- A successful remote write denial response from the server was not independently captured.
- The read-only SMB mount and locked file warning demonstrated practical read-only behavior, but did not independently establish NTFS as the sole enforcement mechanism.
- The separate effects of SMB share permissions and NTFS permissions were not isolated.
- A completed graphical Effective Access calculation was not captured.
- The exercise exceeded the intended 60-minute window. Exact active working time was not established.

These limitations prevent attributing every observed access restriction exclusively to NTFS permissions.

## 6. Disposition

**Classification:** Authorized Group-Based Access Control Validation

**Disposition:** Practical Objective Achieved

**Verified Outcome:**

- NTFS permission configuration verified.
- Finance group membership confirmed.
- Authorized remote file read succeeded.
- Read-only SMB connection confirmed.
- Nonmember SMB access denied.
- Successful nonmember credential validation correlated with Event ID 4776.

No security incident was established.

## 7. Analyst Handover

The Finance departmental folder remains available at `\\DC01\Finance`.

The verified NTFS permissions are:

- `CORP\GG_Finance_Users`: Read and Execute
- `NT AUTHORITY\SYSTEM`: Full Control
- `BUILTIN\Administrators`: Full Control

Sarah Mitchell successfully accessed the share through an authenticated, read-only macOS SMB connection.

The nonmember account `dcarter` was denied access despite successful credential validation on DC01.

The observed restrictions reflect combined NTFS and SMB permissions. Independent isolation of NTFS enforcement remains untested.

Preserve the existing Finance share and security group configuration.

## 8. Next Action

Continue with Day 17 | DNS & Network Troubleshooting.

Investigate DNS resolution, connectivity, and service availability within the existing CORP environment using the established evidence and documentation standards.
