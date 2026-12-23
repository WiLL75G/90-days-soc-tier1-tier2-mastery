
# Day 15 | Departmental Shared Folder — Investigation Notes

## 1. Objective

Configure a Finance departmental shared folder within the existing corp.local Active Directory environment.

Verify security group membership, configure SMB share permissions, and investigate network access and authentication identity.

## 2. Technical Actions

- Verified Sarah Mitchell's membership in `CORP\GG_Finance_Users`.
- Created the Finance directory using PowerShell:

  `New-Item -Path "C:\Shares\Finance" -ItemType Directory -Force`

- Created the departmental SMB share:

  `New-SmbShare -Name "Finance" -Path "C:\Shares\Finance" -FullAccess "BUILTIN\Administrators" -ReadAccess "CORP\GG_Finance_Users"`

- Verified share permissions using:

  `Get-SmbShareAccess -Name "Finance"`

- Tested local UNC path access through `\\DC01\Finance`.
- Examined the SMB connection using `Get-SmbConnection`.
- Compared the reported connection username with the supplied credential identity.

## 3. Verified Findings

| Component | Result |
|---|---|
| Domain | corp.local |
| Server | DC01 |
| Department | Finance |
| Security group | GG_Finance_Users |
| Finance user | sarah.mitchell |
| Directory | C:\Shares\Finance |
| SMB share | Finance |
| Administrators share permission | Full |
| Finance group share permission | Read |
| Local UNC listing | Successful |
| SMB connection username | CORP\Administrator |
| SMB credential identity | CORP\sarah.mitchell |
| Independent user access enforcement | Not verified |

The Finance share was successfully created, and its configured SMB permissions matched the intended group-based access design.

## 4. Analyst Assessment

**Observation:** Sarah Mitchell belonged to the Finance security group. The Finance directory and SMB share were created successfully.

**Interpretation:** The configured SMB permissions established a departmental access model granting Finance users Read access and Administrators Full access.

**Correlation:** The share configuration was confirmed using `Get-SmbShareAccess`. Local UNC access succeeded, but the SMB connection reported `CORP\Administrator` as the username.

**Initial Disposition:** SMB share configuration completed and verified. Independent user-level authorization testing remained outstanding.

**Why:** Successful access through an administrative connection does not independently establish that the Finance user's permissions were enforced.

## 5. Evidence Gaps

- Independent remote access under Sarah Mitchell's effective user identity was not established.
- Successful access by a Finance group member without administrative context was not independently demonstrated.
- Access denial for a nonmember was not tested.
- NTFS permissions were not configured or independently validated during this exercise.
- Effective access resulting from combined SMB and NTFS permissions was not established.

These limitations prevent concluding that the intended departmental access restrictions were fully enforced.

## 6. Disposition

**Classification:** Authorized File Sharing Configuration

**Disposition:** SMB Share Configuration Verified

The Finance departmental directory and SMB share were created successfully.

Administrators had Full access, while the Finance security group had Read access at the share level.

Local UNC accessibility was demonstrated.

Independent user-level authorization enforcement remained unverified.

No security incident was established.

## 7. Analyst Handover

The Finance departmental share is available at `\\DC01\Finance`.

The configured SMB share permissions are:

- `BUILTIN\Administrators`: Full
- `CORP\GG_Finance_Users`: Read

Sarah Mitchell's Finance group membership was verified.

The local UNC test used an administrative connection context and should not be treated as proof of Sarah Mitchell's effective access.

Further validation should establish NTFS permissions and test authorized and unauthorized users independently.

Preserve the existing Finance directory, security group, and SMB share configuration.

## 8. Next Action

Day 16 | NTFS Permissions and Group Based Access

Configure NTFS permissions for the existing Finance share and independently validate authorized read access, write restrictions, and nonmember access denial.
