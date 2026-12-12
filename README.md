# enterprise-security-architecture
Enterprise cybersecurity architecture design covering Zero Trust, Microsoft Defender XDR, Azure security, Sentinel SIEM/SOAR, risk management and regulatory compliance.


# 🛡️ Enterprise Security Architecture

### FinRetail Global — Enterprise Cybersecurity Transformation

**Designed by Najib Rezai**

![Zero Trust](https://img.shields.io/badge/Architecture-Zero_Trust-202020?style=for-the-badge)
![Microsoft Azure](https://img.shields.io/badge/Cloud-Microsoft_Azure-0078D4?style=for-the-badge)
![Microsoft Sentinel](https://img.shields.io/badge/SIEM-Microsoft_Sentinel-663399?style=for-the-badge)
![Defender XDR](https://img.shields.io/badge/XDR-Microsoft_Defender-2563EB?style=for-the-badge)
![Security](https://img.shields.io/badge/Security-Enterprise-2E8B57?style=for-the-badge)
![Project](https://img.shields.io/badge/Project-In_Progress-orange?style=for-the-badge)

---

## 📌 Executive Summary

An enterprise cybersecurity architecture project
designed to transform the security posture of a
simulated financial services and retail technology
organisation.

The project addresses identity security, endpoint
protection, cloud security, network security,
security operations, data protection, regulatory
compliance and cybersecurity risk management.

The proposed architecture follows Zero Trust
principles and prioritises security investments
within an approved AUD $250,000 budget.

---

## 🏢 Organisation Profile

| Attribute | Details |
|---|---|
| Organisation | FinRetail Global Pty Ltd |
| Industry | Financial Services & Retail Technology |
| Headquarters | Melbourne, Australia |
| Branch offices | Sydney, Brisbane, Colombo |
| Employees | 500 |
| Annual revenue | AUD $120 million |
| Daily transactions | 250,000 |
| Customer records | 3 million |
| Security personnel | 6 |
| Improvement budget | AUD $250,000 |

---

## ⚠️ Business Security Challenges

The organisation has experienced three major
cybersecurity incidents.

| Incident | Business Impact |
|---|---|
| Phishing and mailbox compromise | AUD $75,000 |
| Public Azure storage exposure | 120,000 customer records exposed |
| Ransomware attack | AUD $250,000 and four days of recovery |

These incidents highlight significant weaknesses
in identity security, cloud configuration,
endpoint protection and security monitoring.

---

## 🎯 Security Objectives

- Implement Zero Trust Architecture.
- Reduce phishing-related incidents.
- Strengthen identity and privileged access security.
- Improve endpoint detection and response.
- Protect sensitive customer information.
- Secure Azure infrastructure and workloads.
- Enable secure remote working.
- Implement centralised security monitoring.
- Support regulatory compliance.
- Prioritise security investments within budget.

---

## 🏗️ Proposed Enterprise Architecture

```mermaid
flowchart TD

    A["Employees / Administrators / Contractors"]
    A --> B["Microsoft Entra ID"]

    B --> C["MFA / Conditional Access / PIM"]
    C --> D["Zero Trust Access Evaluation"]

    D --> E["Endpoint Security"]
    D --> F["Cloud and Network Security"]
    D --> G["Email and Collaboration Security"]
    D --> H["Data Protection"]
    D --> I["Hybrid Active Directory"]

    E --> E1["Defender for Endpoint / Intune"]
    F --> F1["Defender for Cloud / Azure Policy"]
    G --> G1["Defender for Office 365"]
    H --> H1["Microsoft Purview"]
    I --> I1["Defender for Identity"]

    E1 --> X["Defender XDR"]
    G1 --> X
    I1 --> X

    X --> S["Microsoft Sentinel"]
    F1 --> S
    H1 -. Supported Audit Telemetry .-> S

    S --> T["KQL / SIEM / SOAR / Threat Hunting"]
    T --> U["SOC Investigation and Response"]

    V["Governance / Risk / Compliance"] -.-> D
    V -.-> U

    style B fill:#0078D4,color:#ffffff
    style D fill:#202020,color:#ffffff
    style X fill:#663399,color:#ffffff
    style S fill:#153b68,color:#ffffff
    style U fill:#166534,color:#ffffff
```

The diagram represents the proposed target
architecture, not a fully deployed environment.

---

## 💻 Proposed Technology Stack

| Security Domain | Technologies |
|---|---|
| Identity | Microsoft Entra ID, MFA, Conditional Access |
| Privileged Access | Microsoft Entra PIM, RBAC |
| Hybrid Identity | Active Directory, Defender for Identity |
| Endpoint | Microsoft Defender for Endpoint |
| Device Management | Microsoft Intune |
| Email Security | Microsoft Defender for Office 365 |
| Cloud Security | Microsoft Defender for Cloud, Azure Policy |
| Network Security | Azure Firewall, WAF, Private Endpoints |
| Data Protection | Microsoft Purview, DLP, Sensitivity Labels |
| Extended Detection | Microsoft Defender XDR |
| Security Operations | Microsoft Sentinel |
| Threat Detection | KQL, Analytics Rules, MITRE ATT&CK |
| Automation | Azure Logic Apps, SOAR Playbooks |

---

## 📂 Project Roadmap

| Phase | Project Activity | Status |
|---|---|---|
| 01 | Business Requirements | In Progress |
| 02 | Risk Assessment and Gap Analysis | Planned |
| 03 | Zero Trust and Identity Architecture | Planned |
| 04 | Endpoint and Email Security | Planned |
| 05 | Cloud and Network Security | Planned |
| 06 | Data Protection and Resilience | Planned |
| 07 | SOC, SIEM and SOAR | Planned |
| 08 | Governance and Compliance | Planned |
| 09 | Budget and Implementation Roadmap | Planned |
| 10 | Practical Validation and Portfolio Completion | Planned |

---

## 📋 Compliance and Security Frameworks

- ASD Essential Eight.
- ISO/IEC 27001.
- PCI DSS.
- Australian Privacy Act.
- General Data Protection Regulation (GDPR).
- Zero Trust Security Architecture.
- MITRE ATT&CK.

Framework mapping will be used to demonstrate
control alignment rather than formal certification
or legal compliance.

---

## 🎓 Skills Demonstrated

- Enterprise Security Architecture
- Cybersecurity Risk Assessment
- Identity and Access Management
- Privileged Access Management
- Cloud Security Architecture
- Endpoint Detection and Response
- SIEM and SOAR
- Threat Detection and Hunting
- Incident Response
- Security Governance
- Cybersecurity Budget Planning
- Technical Documentation

---

## 🔗 Related Cybersecurity Projects

[Microsoft Entra Identity Security](https://github.com/NajibREZAI/microsoft-entra-identity-security)

My previous project explores enterprise identity
provisioning, group-based access, privileged
identity management, Conditional Access and
SharePoint security.

---

## 👨‍💻 Author

**Najib Rezai**

Cybersecurity | Security Operations | Cloud Security |
Identity Security | Enterprise Security Architecture

---

## Disclaimer

This project is developed by Najib Rezai for
educational, practical demonstration and
professional cybersecurity portfolio purposes.

It is based on the Enterprise Security Architecture
Design Case Study from the Zero to Cybersecurity Hero
workshop.

The project uses a simulated enterprise scenario
and authorised cybersecurity lab environments.

Proposed architecture, practical implementation
and verified security outcomes are documented
separately. No production access or formal
compliance certification is claimed.
