# Enterprise SOC, SIEM and SOAR Architecture

**Organisation:** FinRetail Global Pty Ltd  
**Designed by:** Najib Rezai

![Sentinel](https://img.shields.io/badge/SIEM-Microsoft_Sentinel-0078D4?style=for-the-badge)
![Defender](https://img.shields.io/badge/XDR-Microsoft_Defender-663399?style=for-the-badge)
![SOAR](https://img.shields.io/badge/Security-SOAR-2E8B57?style=for-the-badge)

---

## 1. Business Requirement

FinRetail Global requires centralised security monitoring
to protect its 500 employees, critical financial applications
and three million customer records.

The organisation currently has basic log collection but
no SIEM, SOAR or formal threat hunting capability.

The proposed SOC architecture improves threat detection,
incident investigation and automated response.

## 2. SOC Architecture

```mermaid
flowchart TD

    A["Microsoft Entra ID"] --> S["Microsoft Sentinel"]
    B["Defender for Endpoint"] --> X["Defender XDR"]
    C["Defender for Office 365"] --> X
    D["Defender for Identity"] --> X

    E["Azure Activity Logs"] --> S
    F["Azure Firewall and WAF"] --> S
    G["Microsoft 365 Audit Logs"] --> S

    X --> S

    S --> K["KQL Analytics Rules"]
    S --> H["Threat Hunting"]
    S --> W["Security Workbooks"]

    K --> I["Security Incidents"]
    I --> SOC["SOC Investigation"]
    I --> SOAR["Automation Rules"]
    SOAR --> P["Logic Apps Playbooks"]

    SOC --> R["Incident Response"]
    P --> R

    style S fill:#0078D4,color:#ffffff
    style X fill:#663399,color:#ffffff
    style I fill:#b45309,color:#ffffff
    style R fill:#166534,color:#ffffff
```

## 3. Proposed Data Sources

| Data Source | Log Table or Integration | Purpose |
|---|---|---|
| Microsoft Entra ID | SigninLogs | Authentication monitoring |
| Microsoft Entra ID | AuditLogs | Identity and permission changes |
| Microsoft 365 | OfficeActivity | Mailbox and collaboration activity |
| Defender for Endpoint | DeviceProcessEvents | Process investigation |
| Defender for Endpoint | DeviceFileEvents | Suspicious file activity |
| Defender for Office 365 | EmailEvents | Email threat investigation |
| Azure | AzureActivity | Resource configuration changes |
| Azure Storage | StorageBlobLogs | Storage access monitoring |
| Defender XDR | Incident integration | Cross-domain threat investigation |

Data availability depends on licensing, connectors,
diagnostic settings and access permissions.

## 4. SOC Operating Model

| Role | Responsibility |
|---|---|
| Security Manager | Incident oversight and escalation |
| SOC Analysts | Alert triage, investigation and response |
| Security Engineers | Detection engineering and security configuration |
| Compliance Officer | Regulatory assessment and evidence management |

The proposed model uses automation to support
the organisation's limited security personnel.

Continuous monitoring does not imply that the
two SOC analysts provide 24/7 staffed coverage.

An after-hours escalation arrangement is recommended.

## 5. Incident Severity Classification

| Severity | Example | Initial Triage Target |
|---|---|---|
| Critical | Active ransomware or confirmed major data breach | 15 minutes |
| High | Suspected account compromise | 30 minutes |
| Medium | Suspicious configuration changes | 4 hours |
| Low | Informational security events | 1 business day |

These are proposed operational targets and require
staffing and management approval.

## 6. SOAR Automation Strategy

| Automation | Proposed Action |
|---|---|
| Incident enrichment | Retrieve relevant user, device and IP information |
| Incident classification | Add severity, tags and investigation context |
| Analyst notification | Notify the responsible security personnel |
| Ticket creation | Create an incident response task |
| Account containment | Request approval to disable compromised accounts |
| Endpoint containment | Request approval to isolate affected devices |

High-impact containment actions require appropriate
permissions, approval and business-impact assessment.

## 7. Proposed SOC Performance Indicators

| Metric | Purpose |
|---|---|
| MTTD | Mean Time to Detect |
| MTTA | Mean Time to Acknowledge |
| MTTC | Mean Time to Contain |
| MTTR | Mean Time to Respond or Recover |
| False Positive Rate | Measure detection quality |
| Log Source Coverage | Measure monitoring visibility |
| Incident Backlog | Measure outstanding investigation workload |

## 8. Cost and Monitoring Governance

- Prioritise security-critical telemetry.
- Avoid unnecessary duplicate log ingestion.
- Apply appropriate retention policies.
- Monitor Sentinel ingestion and automation costs.
- Restrict SOC access using least-privilege RBAC.
- Review detection quality and connector health regularly.

## 9. Related Documentation

- [KQL Detection Rules](kql-detection-rules.md)
- [Incident Response Playbooks](incident-response-playbooks.md)
- [Threat Hunting](threat-hunting.md)
- [Enterprise Risk Register](../02-risk-assessment/risk-register.md)

## References

- [Microsoft Sentinel and Defender XDR Integration](https://learn.microsoft.com/en-us/azure/sentinel/microsoft-365-defender-sentinel-integration)
- [Microsoft Sentinel Automation](https://learn.microsoft.com/en-us/azure/sentinel/automation)

