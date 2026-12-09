# Day 06 | Users, Security Groups & Access Design

**Activity:** Security group administration and access design  
**Environment:** DC01, Windows Server 2022, corp.local  
**Tools:** Active Directory Users and Computers (ADUC)

## 1. Objective

Examine existing security group relationships and establish a role based group structure for future identity administration and access management.

## 2. Technical Actions

- Inspected Domain Admins and Domain Users.
- Reviewed Daniel Carter's group membership.
- Examined nested group relationships.
- Created four security groups in the CorpOps IT OU.
- Inspected group properties, descriptions and membership.
- Reviewed the AGDLP access design model.

## 3. Verified Findings

| Component | Result |
|---|---|
| Domain Admins | Administrator present |
| Daniel Carter | Domain Users primary group |
| Builtin Users | Domain Users, Authenticated Users, INTERACTIVE |
| GG_HelpDesk_Tier1 | Global Security |
| GG_IT_Admins membership | No direct members observed |

Created groups:

- `GG_HelpDesk_Tier1`
- `GG_HelpDesk_Tier2`
- `GG_SOC_Analysts`
- `GG_IT_Admins`

Observed nested membership relationship:

```text
Daniel Carter
    |
Domain Users
    |
Builtin Users
```

## 4. Analyst Assessment

Group names, scope and type do not independently establish administrative privileges.

Nested memberships provide additional authorization context but do not prove effective resource access.

The AGDLP model was reviewed but not implemented.

## 5. Evidence Gaps

- Empty membership and Global Security configuration were recorded for all four groups but not individually supported by retained evidence descriptions.
- Group creation events and exact action timestamps were not collected.
- Resource permissions, delegated privileges and effective access were not tested.

## 6. Disposition

Role based security group structure established. No effective privilege assignment demonstrated. No security incident established.

## 7. Analyst Handover

Preserve the four existing groups. Do not recreate them.

For subsequent group changes, correlate administrative records with applicable Security events 4727, 4728, 4729 and 4737.

These events were not collected during Day 06.

## 8. Next Action

Continue with Day 07: Create OUs & Security Groups.
