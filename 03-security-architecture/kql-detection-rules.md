# KQL Security Detection Engineering

**Organisation:** FinRetail Global Pty Ltd  
**Developed by:** Najib Rezai

![KQL](https://img.shields.io/badge/Language-KQL-0078D4?style=for-the-badge)
![Sentinel](https://img.shields.io/badge/SIEM-Microsoft_Sentinel-663399?style=for-the-badge)
![MITRE](https://img.shields.io/badge/Framework-MITRE_ATT%26CK-202020?style=for-the-badge)

---

## 1. Detection Engineering Objective

Develop risk-based security detections using Kusto
Query Language (KQL) to identify suspicious identity,
email, endpoint and cloud activities.

The detections are designed around FinRetail Global's
previous cybersecurity incidents and identified risks.

---

## DET-001 — Repeated Failed Authentication

**Platform:** Microsoft Sentinel

**Severity:** High

**MITRE ATT&CK:** T1110 — Brute Force

**Objective:** Identify repeated invalid credential
attempts against an employee account.

```kql
SigninLogs
| where TimeGenerated >= ago(15m)
| where ResultType == "50126"
| summarize
    FailedAttempts = count(),
    FirstSeen = min(TimeGenerated),
    LastSeen = max(TimeGenerated)
    by UserPrincipalName, IPAddress
| where FailedAttempts >= 10
| order by FailedAttempts desc
```

### Investigation

- Review the source IP address.
- Examine the user's authentication history.
- Check whether a successful sign-in followed.
- Assess whether the activity is legitimate or suspicious.

**Proposed frequency:** Every 5 minutes.

---

## DET-002 — Potential Password Spraying

**Platform:** Microsoft Sentinel

**Severity:** High

**MITRE ATT&CK:** T1110.003 — Password Spraying

**Objective:** Identify a source IP associated with
failed authentication attempts across multiple accounts.

```kql
SigninLogs
| where TimeGenerated >= ago(30m)
| where ResultType == "50126"
| summarize
    TargetedUsers = dcount(UserPrincipalName),
    FailedAttempts = count(),
    Accounts = make_set(UserPrincipalName, 100)
    by IPAddress
| where TargetedUsers >= 5
    and FailedAttempts >= 10
| order by TargetedUsers desc
```

### Investigation

- Review targeted accounts.
- Investigate subsequent successful sign-ins.
- Assess whether the IP belongs to a shared corporate network.
- Escalate confirmed suspicious authentication activity.

Shared gateways and legitimate application activity
may produce false positives.

**Proposed frequency:** Every 10 minutes.

---

## DET-003 — Suspicious Mailbox Forwarding

**Platform:** Microsoft Sentinel

**Severity:** High

**MITRE ATT&CK:** T1114.003 — Email Forwarding Rule

**Objective:** Identify mailbox rule changes involving
forwarding or redirection.

```kql
OfficeActivity
| where TimeGenerated >= ago(1h)
| where OfficeWorkload =~ "Exchange"
| where Operation in~ ("New-InboxRule", "Set-InboxRule")
| where Parameters contains "ForwardTo"
    or Parameters contains "RedirectTo"
    or Parameters contains "ForwardAsAttachmentTo"
| project
    TimeGenerated,
    UserId,
    Operation,
    ClientIP,
    Parameters
| order by TimeGenerated desc
```

### Investigation

- Identify the forwarding destination.
- Verify whether the rule was authorised.
- Review recent account sign-ins.
- Assess possible unauthorised information disclosure.
- Remove malicious rules following approval.

This detection identifies candidate forwarding changes;
it does not automatically prove external forwarding
or mailbox compromise.

**Proposed frequency:** Every 15 minutes.

---

## DET-004 — Azure Storage Configuration Change

**Platform:** Microsoft Sentinel

**Severity:** Medium

**Objective:** Detect successful changes to Azure
Storage account configurations for investigation.

```kql
AzureActivity
| where TimeGenerated >= ago(1h)
| where OperationNameValue
    =~ "Microsoft.Storage/storageAccounts/write"
| where ActivityStatusValue =~ "Success"
| project
    TimeGenerated,
    Caller,
    CallerIpAddress,
    OperationNameValue,
    ActivityStatusValue,
    ResourceId,
    ResourceGroup
| order by TimeGenerated desc
```

### Investigation

- Identify the administrator or service identity.
- Review the associated change request.
- Check anonymous blob access settings.
- Check public network access settings.
- Review Defender for Cloud recommendations.

A storage configuration change is not proof
of public exposure. Actual resource settings
must be examined separately.

**Proposed frequency:** Every 15 minutes.

---

## DET-005 — Ransomware-Like File Activity

**Platform:** Microsoft Defender XDR Advanced Hunting

**Severity:** High

**MITRE ATT&CK:** T1486 — Data Encrypted for Impact

**Objective:** Identify unusually large volumes
of file modifications and renaming activity.

```kql
DeviceFileEvents
| where Timestamp >= ago(15m)
| where ActionType in ("FileModified", "FileRenamed")
| summarize
    FileEvents = count(),
    UniqueFiles = dcount(
        strcat(FolderPath, "\\", FileName)
    ),
    FirstSeen = min(Timestamp),
    LastSeen = max(Timestamp)
    by DeviceId, DeviceName,
       InitiatingProcessFileName
| where FileEvents >= 100
    and UniqueFiles >= 50
| order by FileEvents desc
```

### Investigation

- Examine the initiating process.
- Review the device timeline.
- Investigate associated Defender alerts.
- Assess whether the process is legitimate.
- Consider authorised endpoint isolation.

This is a behavioural hunting query and a
candidate detection, not proof of ransomware.

Backup, synchronisation and deployment tools
may generate similar activity.

Aggregated Defender file events may require
additional query logic.

---

## 2. Detection Validation Strategy

| Detection | Proposed Validation |
|---|---|
| DET-001 | Controlled invalid sign-in attempts in a lab |
| DET-002 | Synthetic authentication records |
| DET-003 | Approved test mailbox rule |
| DET-004 | Authorised lab storage configuration change |
| DET-005 | Benign bulk file changes in an isolated lab |

## 3. Detection Tuning

- Establish normal activity baselines.
- Adjust thresholds according to observed telemetry.
- Configure appropriate entity mappings.
- Group or deduplicate repeated alerts.
- Review false positives.
- Test positive and negative scenarios.
- Document rule changes and investigation outcomes.

## 4. Implementation Status

These KQL queries represent proposed detection logic.

They have been designed using documented Microsoft
log schemas but have not yet been executed or
validated against this project's live lab data.

DET-005 requires additional event identifiers and
rule-specific validation before conversion into
an automated Defender custom detection.

## References

- [SigninLogs Schema](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/signinlogs)
- [OfficeActivity Schema](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/officeactivity)
- [AzureActivity Schema](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/azureactivity)
- [Defender Advanced Hunting Schema](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-schema-tables)
- [MITRE ATT&CK](https://attack.mitre.org/)
