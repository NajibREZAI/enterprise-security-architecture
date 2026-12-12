# Business Requirements — FinRetail Global

**Security Architecture Design | Najib Rezai**

---

## 1. Business Overview

FinRetail Global Pty Ltd is a simulated financial services
and retail technology organisation experiencing rapid business
growth and increasing cybersecurity threats.

The organisation requires a modern enterprise security
architecture to protect its customers, employees, financial
transactions and critical business systems.

| Organisation Profile | Details |
|---|---|
| Industry | Financial Services & Retail Technology |
| Headquarters | Melbourne, Australia |
| Branch Offices | Sydney, Brisbane, Colombo |
| Employees | 500 |
| Annual Revenue | AUD $120 million |
| Daily Transactions | 250,000 |
| Customer Records | 3 million |
| Security Team | 6 professionals |
| Security Budget | AUD $250,000 |

---

## 2. Current Technology Environment

| Domain | Existing Infrastructure |
|---|---|
| Identity | Active Directory, Microsoft Entra ID |
| Licensing | Microsoft 365 E5 |
| Endpoints | 420 Windows 11 laptops |
| Servers | 30 Windows and 20 Linux servers |
| Mobile | 50 corporate mobile devices and BYOD |
| Cloud | Microsoft Azure |
| Collaboration | Exchange, SharePoint, OneDrive, Teams |
| Critical Applications | Customer portal, banking API, HR system |
| Databases | Azure SQL and Storage Accounts |

---

## 3. Business Problems

The organisation has experienced three significant
cybersecurity incidents.

| Incident | Business Impact |
|---|---|
| Phishing and mailbox compromise | AUD $75,000 financial impact |
| Public Azure storage exposure | 120,000 records exposed for 12 days |
| Ransomware | AUD $250,000 impact and four days of recovery |

These incidents demonstrate weaknesses in identity security,
cloud configuration, endpoint protection and threat detection.

**Combined known financial impact: AUD $325,000**, excluding
the financial impact of the data exposure incident.

---

## 4. Current Security Gaps

| Security Domain | Identified Weakness |
|---|---|
| Identity | No Conditional Access or PIM; limited MFA |
| Endpoint | No EDR or device compliance |
| Email | Mailbox compromise and phishing exposure |
| Cloud | No CSPM or workload protection |
| SOC | No SIEM, SOAR or threat hunting |
| Data Protection | No DLP or sensitivity labels |
| Remote Access | No formal BYOD policy |

---

## 5. Management Requirements

The Board has instructed the Cybersecurity Architecture
Team to address the following business requirements.

| ID | Business Requirement | Proposed Security Solution |
|---|---|---|
| BR-01 | Implement Zero Trust | Entra ID, MFA, PIM, Conditional Access |
| BR-02 | Reduce phishing incidents | Defender for Office 365 |
| BR-03 | Improve detection and response | Sentinel, Defender XDR, EDR |
| BR-04 | Protect sensitive customer data | Purview, DLP, encryption |
| BR-05 | Enable secure remote working | Intune, device compliance, Conditional Access |
| BR-06 | Meet compliance requirements | Governance, auditing and control assessments |

---

## 6. Regulatory and Security Requirements

The architecture must support alignment with:

- Australian Privacy Act
- ASD Essential Eight
- ISO/IEC 27001
- PCI DSS
- GDPR

Framework alignment and applicable regulatory obligations
will be assessed separately. Formal compliance certification
is outside the scope of this project.

---

## 7. Project Constraints

- Maximum cybersecurity budget: AUD $250,000.
- Limited security team of six professionals.
- Existing hybrid cloud and on-premises infrastructure.
- Minimise disruption to business operations.
- Prioritise existing Microsoft 365 E5 capabilities.
- Protect customer information and financial transactions.

---

## 8. Business-to-Security Architecture

```mermaid
flowchart LR
    A["Business Risks"] --> B["Security Requirements"]
    B --> C["Zero Trust Architecture"]

    C --> D["Identity Security"]
    C --> E["Endpoint Protection"]
    C --> F["Cloud Security"]
    C --> G["Data Protection"]
    C --> H["Security Operations"]

    D --> I["Reduced Business Risk"]
    E --> I
    F --> I
    G --> I
    H --> I

    style A fill:#b91c1c,color:#ffffff
    style C fill:#0078D4,color:#ffffff
    style I fill:#166534,color:#ffffff
```

---

## 9. My Responsibilities

As the security architecture designer, my responsibilities
within this simulated project include:

- Assessing the existing security posture.
- Identifying and prioritising cybersecurity risks.
- Designing an enterprise Zero Trust architecture.
- Selecting appropriate Microsoft security technologies.
- Designing SOC monitoring and incident response capabilities.
- Allocating the AUD $250,000 security budget.
- Mapping security controls to compliance requirements.
- Validating selected controls in an authorised lab.

---

## 10. Expected Business Outcomes

- Reduced exposure to phishing and ransomware.
- Improved identity and privileged access security.
- Stronger protection of customer and financial information.
- Faster threat detection and incident response.
- Improved cloud security posture.
- Secure employee remote access.
- Better security governance and accountability.

These are proposed business outcomes, subject to
implementation and effectiveness validation.

---

> **Project Disclaimer:** This enterprise security architecture
> project is developed by **Najib Rezai** for educational,
> practical demonstration and professional cybersecurity
> portfolio purposes within a simulated enterprise environment.

**Case Study Source:** Zero to Cybersecurity Hero —
Enterprise Security Architecture Design Workshop.
