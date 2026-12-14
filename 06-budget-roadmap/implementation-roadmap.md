# Enterprise Security Implementation Roadmap

**Organisation:** FinRetail Global Pty Ltd  
**Designed by:** Najib Rezai  
**Proposed Duration:** 12 Months

---

## 1. Implementation Objective

Deliver a phased enterprise cybersecurity transformation
that reduces critical business risks while minimising
operational disruption.

The implementation prioritises identity security,
phishing protection, ransomware prevention, cloud
security and centralised threat detection.

## 2. Proposed Implementation Timeline

```mermaid
gantt
    title Enterprise Security Transformation - Illustrative Schedule
    dateFormat YYYY-MM-DD
    axisFormat %b

    section Security Foundation
    Planning and Governance       :a1, 2027-01-01, 2027-02-28
    Identity and Email Security   :a2, 2027-01-01, 2027-03-31

    section Protection
    Endpoint Security             :b1, 2027-02-01, 2027-05-31
    SOC Foundations               :b2, 2027-02-01, 2027-05-31
    Cloud and Network Security    :b3, 2027-03-01, 2027-07-31
    Data Protection and Recovery  :b4, 2027-04-01, 2027-08-31

    section Security Operations
    SOC Automation and Hunting    :c1, 2027-06-01, 2027-10-31

    section Assurance
    Security Validation           :d1, 2027-09-01, 2027-12-31
    Board Handover                :milestone, d2, 2027-12-31, 0d
```

Calendar dates are illustrative planning assumptions.

## 3. Implementation Workstreams

| Workstream | Timeline | Key Deliverables |
|---|---|---|
| Planning and Governance | Months 1–2 | Risk assessment, ownership and licensing review |
| Identity and Email | Months 1–3 | MFA, Conditional Access, PIM and phishing protection |
| Endpoint Security | Months 2–5 | EDR, Intune, ASR and security baselines |
| SOC Foundations | Months 2–5 | Sentinel, data connectors and initial detections |
| Cloud and Network | Months 3–7 | Azure Policy, CSPM, WAF and segmentation |
| Data and Recovery | Months 4–8 | DLP, classification and protected backups |
| SOC Automation | Months 6–10 | SOAR, advanced detections and threat hunting |
| Security Assurance | Months 9–12 | Control testing, risk reassessment and recovery exercises |
| Operational Handover | Month 12 | Documentation, ownership and management reporting |

## 4. Implementation Priorities

| Priority | Business Requirement |
|---|---|
| Critical | Prevent credential compromise and phishing |
| Critical | Establish endpoint threat detection |
| Critical | Prevent sensitive cloud data exposure |
| Critical | Establish centralised security visibility |
| High | Strengthen data protection |
| High | Improve business recovery capabilities |
| High | Establish secure remote access |
| Ongoing | Governance and compliance assurance |

## 5. Key Milestones

| Milestone | Target |
|---|---|
| Security foundations established | Month 3 |
| Endpoint protection and initial SOC monitoring | Month 5 |
| Cloud and network controls deployed | Month 7 |
| Data protection and recovery controls established | Month 8 |
| Advanced SOC capability | Month 10 |
| Security assurance and operational handover | Month 12 |

## 6. Deployment Methodology

```mermaid
flowchart LR
    A["Assess"] --> B["Design"]
    B --> C["Pilot"]
    C --> D["Validate"]
    D --> E{"Approval?"}
    E -->|Yes| F["Phased Deployment"]
    E -->|No| G["Remediate"]
    G --> C
    F --> H["Monitor and Improve"]

    style B fill:#0078D4,color:#ffffff
    style G fill:#b45309,color:#ffffff
    style H fill:#166534,color:#ffffff
```

Security policies must be evaluated in controlled
pilot environments before wider enforcement.

## 7. Implementation Dependencies

- Approved licensing and financial resources.
- Authorised administrative access.
- Accurate asset and identity inventories.
- Documented application and network dependencies.
- Emergency administrative access.
- Security monitoring and rollback procedures.
- Business owner approval and change management.
- External specialist support where required.

## 8. Project Delivery Risks

| Delivery Risk | Mitigation |
|---|---|
| Unexpected cloud expenditure | Budget alerts and consumption monitoring |
| Administrative lockout | Emergency access and staged policy enforcement |
| Application incompatibility | Pilot testing and rollback planning |
| Limited security personnel | Prioritisation and approved external support |
| Business disruption | Controlled change windows |
| Excessive security alerts | Detection tuning and alert prioritisation |

## 9. Implementation Status

This roadmap represents the proposed enterprise
deployment strategy.

Representative controls will be validated separately
within an authorised cybersecurity lab environment.
