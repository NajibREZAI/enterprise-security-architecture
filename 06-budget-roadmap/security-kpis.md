# Cybersecurity Performance Indicators

**Organisation:** FinRetail Global Pty Ltd  
**Prepared by:** Najib Rezai

![KPI](https://img.shields.io/badge/Security-KPI-0078D4?style=for-the-badge)
![SOC](https://img.shields.io/badge/Operations-SOC-663399?style=for-the-badge)

---

## 1. Objective

Establish measurable cybersecurity performance indicators
to evaluate security control effectiveness, operational
performance, business resilience and investment outcomes.

## 2. Identity and Endpoint Security KPIs

| Metric | Proposed Target | Data Source |
|---|---|---|
| Workforce MFA coverage | 100% of applicable users | Entra ID |
| Routine standing privileged access | Minimise | Entra PIM |
| Privileged access reviews | Monthly | Entra ID Governance |
| Supported endpoint EDR coverage | 100% | Defender for Endpoint |
| Corporate device compliance | At least 95% | Microsoft Intune |
| Supported laptop encryption | 100% | Intune reports |

## 3. Cloud and Data Protection KPIs

| Metric | Proposed Target | Data Source |
|---|---|---|
| Unapproved public sensitive storage | Zero | Azure Policy |
| Critical cloud security findings | Track and reduce | Defender for Cloud |
| Critical resource logging coverage | 100% of approved scope | Azure Monitor |
| Sensitive data classification | 100% of identified critical data assets | Purview and data inventory |
| Confirmed unauthorised data disclosures | Target zero | DLP and incident records |
| Critical workload backup coverage | 100% | Backup reports |

## 4. SOC Performance KPIs

| Metric | Proposed Target |
|---|---|
| Critical incident triage | Within 15 minutes during covered hours |
| High-severity incident triage | Within 30 minutes during covered hours |
| Mean Time to Detect (MTTD) | Reduce against established baseline |
| Mean Time to Acknowledge (MTTA) | Reduce against established baseline |
| Mean Time to Contain (MTTC) | Reduce against established baseline |
| Detection false positive rate | Measure and reduce |
| Critical log source coverage | 100% of approved scope |
| Threat hunting | Weekly |

After-hours incident response requires an approved
escalation arrangement.

## 5. Business Resilience KPIs

| Metric | Proposed Target |
|---|---|
| Backup success rate | At least 99% monthly |
| Backup restoration testing | Quarterly |
| Disaster recovery exercise | Annually |
| Critical banking service RTO | 2 hours |
| Critical transaction data RPO | 15 minutes |
| Recovery objective compliance | Measure against approved targets |

## 6. Governance and Financial KPIs

| Metric | Proposed Target |
|---|---|
| Critical risk treatment | All assigned an owner and approved treatment |
| Risk register review | Monthly |
| Security awareness training | 100% workforce completion |
| Security policy review | Annually |
| Security expenditure | Within AUD $250,000 |
| Board security reporting | Quarterly |

## 7. KPI Measurement Methodology

| KPI | Calculation |
|---|---|
| MFA Coverage | Protected applicable users / applicable users x 100 |
| EDR Coverage | Onboarded supported devices / supported devices x 100 |
| Device Compliance | Compliant corporate devices / in-scope corporate devices x 100 |
| Backup Success Rate | Successful backup jobs / scheduled backup jobs x 100 |
| MTTD | Average time from earliest known malicious activity to detection |
| MTTA | Average time from detection to acknowledgement |
| MTTC | Average time from detection to containment |
| False Positive Rate | False-positive alerts / reviewed alerts x 100 |
| Budget Variance | Actual expenditure - approved budget |

Measurement periods and data scope must remain consistent.

Unknown incident start times should be documented rather
than treated as zero detection time.

## 8. Executive Reporting

```mermaid
flowchart TD
    A["Security Telemetry"]
    A --> B["KPI Measurement"]
    B --> C["Security Performance Dashboard"]
    C --> D["Security Manager Review"]
    D --> E["Board Reporting"]
    E --> F["Risk Treatment and Investment Decisions"]
    F --> A

    style B fill:#0078D4,color:#ffffff
    style E fill:#663399,color:#ffffff
    style F fill:#166534,color:#ffffff
```

## 9. Measurement Status

All KPIs represent proposed security performance targets.

Actual baselines, measured results and control
effectiveness require practical implementation
and validation.

---

## Related Documentation

- [Budget Allocation](budget-allocation.md)
- [Implementation Roadmap](implementation-roadmap.md)
- [Enterprise Risk Register](../02-risk-assessment/risk-register.md)
- [SOC Architecture](../04-soc-operations/siem-soar-architecture.md)
