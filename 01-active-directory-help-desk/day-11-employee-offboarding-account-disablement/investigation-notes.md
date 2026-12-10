# Day 11 | Employee Offboarding & Account Disablement

**Activity:** Employee offboarding and authentication verification  
**Environment:** DC01, WIN11-CLIENT, corp.local  
**Account:** CORP\mjohnson  
**Tools:** ADUC, PowerShell, Windows Security logs

## 1. Objective

Verify account disablement through administrative confirmation, directory state, security telemetry and client authentication testing.

## 2. Technical Actions

Located Michael Johnson in the Operations OU and disabled the account using ADUC.

Verified account status:

```powershell
Get-ADUser mjohnson -Properties Enabled | Select-Object SamAccountName,Enabled
```

Retrieved account disablement telemetry:

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security';Id=4725} -MaxEvents 1 | Format-List Message
```

Tested authentication on WIN11-CLIENT.

## 3. Verified Findings

| Component | Result |
|---|---|
| Account | CORP\mjohnson |
| Account status | Enabled = False |
| Event ID | 4725 |
| Subject account | CORP\Administrator |
| Subject logon ID | 0x41FE5 |
| Target account | CORP\mjohnson |
| Authentication attempt | Rejected |

Windows displayed:

```text
Your account has been disabled. Please see your system administrator.
```

## 4. Analyst Assessment

Administrative confirmation, directory status and Event 4725 supported successful account disablement.

The subsequent sign-in rejection confirmed enforcement during the tested authentication attempt.

An earlier apparent desktop access observation remained unexplained. The separately inspected Event 4624 involved WIN11-CLIENT$, not verified employee authentication.

## 5. Evidence Gaps

- Earlier apparent desktop access remains unexplained.
- Event 4725 timestamp was documented but not visible in the retained PowerShell output.
- Existing session termination and token revocation were not verified.
- Enterprise offboarding across other services was not tested.

## 6. Disposition

Authorized account disablement completed and authentication rejection demonstrated.

No security incident established. Complete session revocation was not demonstrated.

## 7. Analyst Handover

Preserve the account in its documented disabled state.

Correlate future authentication attempts with account status and relevant Security events.

Do not equate account disablement with immediate termination of existing sessions.

## 8. Next Action

Continue with Day 12 under the approved roadmap.
