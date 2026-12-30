
# Day 18 | Authentication & GPO Troubleshooting — Investigation Notes

## 1. Objective

Investigate Active Directory Group Policy scope, effective computer policies, authentication telemetry, and remote administrative access in the corp.local environment.

Determine whether the workstation audit GPO's absence from DC01 indicates a policy failure or an expected scope difference.

## 2. Technical Actions

- Inventoried four GPOs using `Get-GPO -All`.
- Verified that `WIN11-CLIENT` was enabled and located in the Workstations OU.
- Examined workstation OU inheritance using `Get-GPInheritance`.
- Reviewed workstation audit GPO permissions using `Get-GPPermission`.
- Retrieved DC01's applied computer policies using `gpresult /r /scope computer`.
- Tested RDP port 3389 from the SSH host and verified the local forwarding listener on port 13389.
- Re-established remote access through the existing SSH tunnel.
- Examined Group Policy Operational Event ID 5312.
- Retrieved historical Security Event ID 4624 with Logon Type 10.
- Verified current RDP session reconnection through Event ID 25.
- Compared Domain Controllers OU inheritance with DC01's effective policy results.

No GPO, account, or infrastructure settings were modified.

## 3. Verified Findings

| Component | Result |
|---|---|
| Domain | corp.local |
| Server | DC01, Windows Server 2022 |
| Workstation AD object | WIN11-CLIENT, enabled |
| Workstation OU | CorpOps/Workstations |
| GPO inventory | Four GPOs, all settings enabled |
| Workstation audit GPO link | Enabled, not enforced |
| Authenticated Users permission | GpoApply |
| DC01 applied GPOs | Three |
| DC01 Group Policy Event | 5312, applicable GPO list |
| Historical authentication | Event 4624, Logon Type 10 |
| Current RDP reconnection | Event 25, successful |
| Remote RDP port 3389 | Accessible from SSH host |
| Local forwarded port 13389 | TCP connection successful |
| WIN11-CLIENT endpoint testing | Not performed |

DC01's applied policies were:

- Default Domain Policy
- Default Domain Controllers Policy
- CORP -SOC-ADVANCE-AUDIT-POLICY

The same three policy names appeared in DC01's OU inheritance, `gpresult`, and Event 5312 results.

The workstation audit GPO was not among DC01's applied policies.

## 4. Analyst Assessment

**Observation:** The workstation audit GPO appeared within the workstation OU inheritance scope but not in DC01's applied computer policies.

**Interpretation:** This difference was consistent with the computers belonging to different OUs. The absence of the workstation GPO from DC01 did not establish a Group Policy processing failure.

**Correlation:** DC01 OU inheritance, `gpresult`, and Group Policy Event 5312 identified the same three policies. Historical Event 4624 showed a successful RemoteInteractive logon, while Event 25 confirmed a later successful session reconnection.

**Initial Disposition:** Close the DC01 policy-scope discrepancy. Defer workstation-side validation.

**Why:** Available evidence explained the DC01 policy list without demonstrating a GPO fault. The current RDP event established session reconnection, not a fresh standard-user authentication.

## 5. Evidence Gaps

- WIN11-CLIENT remained stopped because of the ThinkPad host resource constraint.
- Workstation-side `gpresult`, effective policy application, and secure-channel health were not tested.
- No fresh standard-user domain authentication was demonstrated.
- The retrieved Event 4624 was dated December 19, 2026, not the current exercise.
- Event 25 confirmed reconnection rather than creation of a new authenticated session.
- No controlled GPO failure was introduced or repaired.
- Event 5312 identified applicable GPOs but did not independently prove successful processing of every setting.
- The cause of the earlier RDP access interruption was not conclusively established.
- The SSH port checks verified TCP connectivity, not authentication success.

These limitations prevent claiming complete workstation authentication or GPO remediation.

## 6. Disposition

**Classification:** Authorized Authentication and Group Policy Troubleshooting

**Disposition:** DC01 Scope Discrepancy Closed — Workstation Validation Deferred

**Verified Outcome:**

- GPO inventory and inheritance inspected.
- Workstation computer object verified.
- DC01 effective policies correlated with Event 5312.
- Historical RemoteInteractive authentication identified.
- Current RDP session reconnection verified.
- Existing SSH/RDP access restored.

No security incident or confirmed GPO processing fault was established.

## 7. Analyst Handover

The workstation audit policy is linked within the Workstations OU inheritance scope. Its actual application to WIN11-CLIENT remains unverified.

DC01's three applied policies are consistent across OU inheritance, Resultant Set of Policy output, and Event 5312.

RDP access through the existing SSH tunnel was functioning at the end of the exercise.

When host resources permit, start WIN11-CLIENT and independently validate effective computer policies, domain authentication, and secure-channel health.

Do not modify existing GPOs based solely on the absence of the workstation audit policy from DC01.

## 8. Next Action

Continue with Day 19 | Help Desk Ticket Management.

Preserve the unresolved workstation-side checks as evidence gaps rather than reporting them as completed.
