# Enterprise Cybersecurity Risk Register

**Organisation:** FinRetail Global Pty Ltd  
**Prepared by:** Najib Rezai  
**Assessment:** Current-State Cybersecurity Risk Assessment

---

## 1. Objective

Identify and prioritise cybersecurity risks that threaten
FinRetail Global's business operations, customer information,
financial transactions and critical infrastructure.

The assessment supports risk-based security investment
within the approved AUD $250,000 budget.

## 2. Risk Assessment Methodology

Risk Score = Likelihood × Impact

Both likelihood and impact are rated from 1 to 5.

| Risk Score | Severity |
|---|---|
| 17–25 | 🔴 Critical |
| 10–16 | 🟠 High |
| 5–9 | 🟡 Moderate |
| 1–4 | 🟢 Low |

## 3. Enterprise Risk Register

| ID | Security Risk | Likelihood | Impact | Score | Severity |
|---|---|---:|---:|---:|---|
| R-01 | Phishing and credential compromise | 5 | 5 | 25 | 🔴 Critical |
| R-02 | Ransomware infection | 5 | 5 | 25 | 🔴 Critical |
| R-03 | Azure storage data exposure | 4 | 5 | 20 | 🔴 Critical |
| R-04 | Delayed threat detection | 5 | 4 | 20 | 🔴 Critical |
| R-05 | Privileged account compromise | 4 | 5 | 20 | 🔴 Critical |
| R-06 | Sensitive customer data leakage | 4 | 5 | 20 | 🔴 Critical |
| R-07 | Unmanaged devices and BYOD | 4 | 4 | 16 | 🟠 High |
| R-08 | Cloud workload compromise | 4 | 4 | 16 | 🟠 High |
| R-09 | Regulatory non-compliance | 3 | 5 | 15 | 🟠 High |
| R-10 | Inadequate recovery readiness | 3 | 5 | 15 | 🟠 High |
| R-11 | Unauthorised internal access | 3 | 4 | 12 | 🟠 High |
| R-12 | Unauthorised network access | 3 | 4 | 12 | 🟠 High |

## 4. Proposed Risk Treatment

| Risk ID | Recommended Security Controls | Proposed Risk Owner |
|---|---|---|
| R-01 | MFA, Conditional Access, Defender for Office 365 | Identity and Email Security |
| R-02 | Defender for Endpoint, ASR, protected backups | Endpoint Security |
| R-03 | Azure Policy, CSPM, private endpoints | Cloud Security |
| R-04 | Microsoft Sentinel, Defender XDR, SOAR | SOC Team |
| R-05 | PIM, RBAC, phishing-resistant MFA | Identity Security |
| R-06 | Microsoft Purview DLP, sensitivity labels | Data Governance |
| R-07 | Intune, device compliance, app protection | Endpoint Security |
| R-08 | Defender for Cloud, workload protection | Cloud Security |
| R-09 | Compliance mapping and security assessments | Compliance Officer |
| R-10 | Immutable backups and recovery testing | Infrastructure Team |
| R-11 | RBAC, access reviews and least privilege | Identity Security |
| R-12 | Network segmentation, firewall and secure access | Infrastructure Team |

## 5. Risk Prioritisation

```mermaid
flowchart TD
    A["Enterprise Cybersecurity Risks"]
    A --> B["Critical Risks"]
    A --> C["High Risks"]

    B --> D["Immediate Security Priorities"]
    C --> E["Planned Risk Treatment"]

    D --> F["Identity and Email Security"]
    D --> G["Endpoint Protection"]
    D --> H["Cloud and Data Protection"]
    D --> I["Security Monitoring"]

    E --> J["Secure Remote Working"]
    E --> K["Governance and Resilience"]

    style B fill:#b91c1c,color:#ffffff
    style C fill:#b45309,color:#ffffff
    style D fill:#0078D4,color:#ffffff
```

## 6. Assessment Summary

The assessment identifies:

- 6 Critical risks.
- 6 High risks.
- 12 identified cybersecurity risks.

Immediate priorities include phishing prevention,
ransomware protection, cloud configuration security,
privileged access management and centralised detection.

Risk scores and ownership are proposed design assessments.
Residual risks will be reassessed after control implementation.

---

> This current risk assessment was developed by Najib Rezai
> for enterprise cybersecurity architecture demonstration
> and professional portfolio purposes based on the given fictional business scenario.
