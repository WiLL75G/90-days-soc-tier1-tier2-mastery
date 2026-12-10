# Day 09 | Failed and Successful Logon Investigation

## Overview

Investigated failed and successful Windows authentication events involving CORP\jsmith on WIN11-CLIENT.

The objective was to interpret authentication telemetry, correlate related events and distinguish expected employee activity from unrelated system activity.

## Technical Activities

- Examined Windows Security log access restrictions.
- Filtered Event IDs 4625 and 4624.
- Interpreted authentication failure codes and logon types.
- Correlated events using account identity, endpoint and timestamps.
- Excluded an unrelated SYSTEM service logon.

## Evidence

### 01. Security Log Access Restriction

![Security log access denied](evidence/day-09-01-security-log-access-denied.png)

Windows displayed a Security log access restriction.

### 02. Failed Logon Events

![Filtered failed logons](evidence/day-09-02-filtered-failed-logons.png)

Four Event ID 4625 records appeared.

### 03. Failed Authentication Analysis

![Failed authentication details](evidence/day-09-03-event-4625-failure-details.png)

Interactive logon failure with incorrect password substatus 0xC000006A.

### 04. SYSTEM Service Logon

![SYSTEM service logon](evidence/day-09-04-event-4624-system-service-logon.png)

Logon Type 5 identified unrelated service activity.

### 05. Successful Employee Authentication

![Cached interactive logon](evidence/day-09-05-event-4624-jsmith-cached-logon.png)

Logon Type 11 recorded successful cached interactive authentication.

## Verified Outcome

Correlated a failed interactive logon and successful cached interactive logon involving the same account and endpoint, eight seconds apart.

The sequence aligned with controlled lab activity. No credential compromise or security incident was established.

Domain controller authentication and Kerberos activity were not validated.

## Competencies Demonstrated

- Windows Security event analysis
- Authentication failure code interpretation
- Logon type differentiation
- Authentication event correlation
- Evidence based investigation disposition

## Supporting Documentation

[Investigation Notes](investigation-notes.md)
