# 🎯 Enterprise Threat Hunting

**Organisation:** FinRetail Global Pty Ltd  
**Developed by:** Najib Rezai

![Threat Hunting](https://img.shields.io/badge/SOC-Threat_Hunting-0078D4?style=for-the-badge)
![KQL](https://img.shields.io/badge/Language-KQL-663399?style=for-the-badge)

---

## 1. Objective

Proactively investigate suspicious activity
that may not have generated existing alerts.

Threat hunting is based on security hypotheses,
business risks and available telemetry.

---

## Hunt 01 — Unusual Authentication Activity

**Platform:** Microsoft Sentinel

**Hypothesis:** A compromised identity may authenticate
from multiple unfamiliar IP addresses.

```kql
SigninLogs
| where TimeGenerated >= ago(7d)
| where ResultType == "0"
| summarize
    UniqueIPs = dcount(IPAddress),
    IPAddresses = make_set(IPAddress, 100),
    SuccessfulSignIns = count()
    by UserPrincipalName
| where UniqueIPs >= 5
| order by UniqueIPs desc
```

### Investigation

- Compare IP addresses with normal user behaviour.
- Review locations and device information.
- Identify approved VPN or remote working activity.
- Investigate unexplained authentication patterns.

Multiple IP addresses alone do not establish
account compromise.

---

## Hunt 02 — Suspicious Office Process Activity

**Platform:** Microsoft Defender XDR Advanced Hunting

**Hypothesis:** Malicious documents may cause Office
applications to launch unusual command interpreters.

**MITRE ATT&CK:** T1059 — Command and Scripting Interpreter

```kql
DeviceProcessEvents
| where Timestamp >= ago(7d)
| where InitiatingProcessFileName in~
    ("winword.exe", "excel.exe", "powerpnt.exe")
| where FileName in~
    ("powershell.exe", "pwsh.exe", "cmd.exe",
     "wscript.exe", "cscript.exe")
| project
    Timestamp,
    DeviceName,
    AccountName,
    InitiatingProcessFileName,
    FileName,
    ProcessCommandLine
| order by Timestamp desc
```

### Investigation

- Review parent and child process relationships.
- Examine process command lines.
- Review device timelines and related security alerts.
- Determine whether the activity has a legitimate purpose.

---

## Hunt 03 — Phishing Emails Delivered to Users

**Platform:** Microsoft Defender XDR Advanced Hunting

**Hypothesis:** Some phishing messages may have
reached employee mailboxes and require investigation.

**MITRE ATT&CK:** T1566 — Phishing

```kql
EmailEvents
| where Timestamp >= ago(7d)
| where ThreatTypes contains "Phish"
| where DeliveryAction =~ "Delivered"
| project
    Timestamp,
    NetworkMessageId,
    SenderFromAddress,
    RecipientEmailAddress,
    Subject,
    ThreatTypes,
    DeliveryAction
| order by Timestamp desc
```

### Investigation

- Identify affected recipients.
- Review message URLs and attachments.
- Investigate Safe Links click events.
- Review subsequent account sign-in activity.
- Check whether post-delivery remediation occurred.
- Escalate suspected account compromise.

---

## 2. Threat Hunting Methodology

```mermaid
flowchart LR

    A["Develop Hypothesis"]
    A --> B["Identify Data Sources"]
    B --> C["Execute KQL Query"]
    C --> D["Investigate Results"]
    D --> E{"Suspicious Activity?"}

    E -->|Yes| F["Create or Escalate Incident"]
    E -->|No| G["Document Findings"]

    F --> H["Improve Detection Logic"]
    G --> H

    style A fill:#0078D4,color:#ffffff
    style F fill:#b91c1c,color:#ffffff
    style H fill:#166534,color:#ffffff
```

## 3. Hunt Documentation Template

| Field | Investigation Record |
|---|---|
| Hunt ID | Najib-1125 |
| Date | Today 14.12.2026 |
| Analyst | Najib |
| Hypothesis | Pending/awaiting data |
| Data Source | Pending/awaiting data |
| Query | Pending/awaiting data |
| Findings | Pending/awaiting data |
| False Positives | Pending/awaiting data |
| Conclusion | Pending/awaiting data |
| Recommended Action | NOT yet decided/known |

## 4. Proposed Hunting Schedule

| Hunt | Frequency |
|---|---|
| Identity threats | Weekly |
| Endpoint threats | Weekly |
| Email threats | Weekly |
| Cloud configuration risks | Weekly |
| Emerging threat indicators | As required |

## 5. Implementation Status

Hunting queries represent planned investigations.

Actual findings, evidence and confirmed incidents
will be documented only after authorised lab testing.

## References

- [Microsoft Defender Advanced Hunting](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-overview)
- [MITRE ATT&CK](https://attack.mitre.org/)
