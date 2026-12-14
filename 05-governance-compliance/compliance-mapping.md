# Enterprise Security Compliance Mapping

**Organisation:** FinRetail Global Pty Ltd  
**Prepared by:** Najib Rezai

![GRC](https://img.shields.io/badge/Security-GRC-0078D4?style=for-the-badge)
![Compliance](https://img.shields.io/badge/Security-Compliance-663399?style=for-the-badge)

---

## 1. Business Requirement

FinRetail Global processes sensitive customer
information and financial transactions.

The security architecture must support appropriate
privacy protection, payment security, risk management
and regulatory accountability.

## 2. Compliance Frameworks

| Framework | Primary Objective |
|---|---|
| ASD Essential Eight | Cybersecurity risk mitigation |
| ASD Essentials | Effective enterprise cybersecurity outcomes |
| ISO/IEC 27001:2022 | Information security management |
| PCI DSS v4.0.1 | Payment account data security |
| Australian Privacy Act 1988 | Personal information protection |
| GDPR | Personal data protection where applicable |

---

## 3. ISO 27001 Control Mapping

| Annex A Control | Proposed Security Solution |
|---|---|
| A.5.15 — Access Control | Entra ID and RBAC |
| A.5.18 — Access Rights | Group-based permissions and access reviews |
| A.8.2 — Privileged Access Rights | PIM and least privilege |
| A.8.5 — Secure Authentication | MFA and Conditional Access |
| A.8.7 — Protection Against Malware | Defender for Endpoint |
| A.8.8 — Management of Technical Vulnerabilities | Vulnerability and patch management |
| A.8.12 — Data Leakage Prevention | Microsoft Purview DLP |
| A.8.13 — Information Backup | Protected backups |
| A.8.15 — Logging | Microsoft Sentinel and audit logs |
| A.8.16 — Monitoring Activities | Defender XDR and SOC monitoring |
| A.8.20 — Networks Security | Azure Firewall and NSGs |
| A.8.22 — Segregation of Networks | Hub-and-spoke segmentation |
| A.8.24 — Use of Cryptography | Encryption and Azure Key Vault |

This is a selected control mapping, not a complete
ISO 27001 conformity assessment.

A formal ISMS, risk treatment process and Statement
of Applicability would also be required.

---

## 4. PCI DSS Control Mapping

| Requirement | Proposed Security Solution |
|---|---|
| 1 — Network Security Controls | Azure Firewall and network segmentation |
| 2 — Secure Configurations | Security baselines and Azure Policy |
| 3 — Protect Stored Account Data | Encryption and data minimisation |
| 4 — Protect Data During Transmission | TLS encryption |
| 5 — Malware Protection | Defender for Endpoint |
| 6 — Secure Systems and Software | Patching and secure development |
| 7 — Restrict Access | RBAC and least privilege |
| 8 — Identity and Authentication | Entra ID, MFA and PIM |
| 9 — Physical Security | Physical access controls and provider assurance |
| 10 — Logging and Monitoring | Microsoft Sentinel |
| 11 — Security Testing | Vulnerability scans and authorised penetration tests |
| 12 — Security Policies and Programmes | Security governance and incident response |

The cardholder data environment and connected systems
must be identified before determining PCI DSS scope.

---

## 5. Australian Privacy Act

| Privacy Requirement | Proposed Control |
|---|---|
| APP 1 — Privacy Governance | Privacy policies and accountability |
| APP 8 — Cross-Border Disclosure | Data flow assessment and overseas access governance |
| APP 11 — Information Security | Encryption, access controls, DLP and monitoring |
| APP 11 — Data Disposal | Approved retention and secure deletion |
| Notifiable Data Breaches Scheme | Breach assessment and notification procedures |

The Colombo branch introduces a requirement to assess
overseas personal information access and disclosures which will need further WORK. 

---

## 6. GDPR Alignment

| GDPR Article | Proposed Security Approach |
|---|---|
| Article 5 | Data minimisation and retention governance |
| Article 25 | Privacy by design and default |
| Article 30 | Processing activity records where required |
| Article 32 | Appropriate security and resilience measures |
| Article 33 | Supervisory authority breach notification |
| Article 34 | Communication of qualifying breaches to affected individuals |

GDPR applicability must be assessed against Article 3.

An international business presence alone does not
automatically establish GDPR applicability.

---

## 7. Data Breach Governance

Potential privacy breaches must be escalated
immediately for investigation and legal assessment.

```mermaid
flowchart TD
    A["Potential Data Breach"]
    A --> B["Contain and Preserve Evidence"]
    B --> C["Compliance and Privacy Assessment"]
    C --> D{"Notification Required?"}
    D -->|Yes| E["Notify Relevant Authority and Individuals"]
    D -->|No| F["Document Assessment"]
    E --> G["Remediation and Review"]
    F --> G

    style A fill:#b91c1c,color:#ffffff
    style C fill:#0078D4,color:#ffffff
    style G fill:#166534,color:#ffffff
```

Under Australia's NDB scheme, suspected eligible
breaches must be assessed promptly, taking reasonable
steps to complete assessment within 30 calendar days.

Eligible breaches must be notified as soon as
practicable, unless an exception applies.

Where GDPR applies, qualifying breaches generally
require supervisory authority notification within
72 hours of awareness, where feasible.

## 8. Compliance Evidence

- Approved security policies.
- Risk register and treatment records.
- Access control and authentication evidence.
- Security monitoring and incident records.
- Vulnerability and patch reports.
- Backup and restoration test results.
- Data protection policy configurations.
- Security assessment findings.

## 9. Assessment Status

This document demonstrates proposed control alignment for educational and demonstration purposes. 

## References

- [ISO/IEC 27001](https://www.iso.org/standard/27001)
- [PCI Security Standards Council](https://www.pcisecuritystandards.org/)
- [Australian Privacy Principles](https://www.oaic.gov.au/privacy/australian-privacy-principles)
- [Notifiable Data Breaches](https://www.oaic.gov.au/privacy/notifiable-data-breaches)
- [GDPR](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng/)
