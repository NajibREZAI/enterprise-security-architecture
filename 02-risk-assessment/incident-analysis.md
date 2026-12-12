# Cybersecurity Incident Analysis

**Organisation:** FinRetail Global Pty Ltd  
**Analysed by:** Najib Rezai

---

## 1. Incident Overview

FinRetail Global has experienced three significant
cybersecurity incidents affecting employee identities,
customer information and business operations.

| Incident | Business Impact |
|---|---|
| Phishing and mailbox compromise | AUD $75,000 |
| Azure storage exposure | 120,000 records exposed |
| Ransomware | AUD $250,000 |

**Combined known financial impact: AUD $325,000**

The financial impact of the storage exposure
incident has not been quantified.

---

## 2. Incident 01 — Phishing and Mailbox Compromise

### Incident Summary

A finance employee entered credentials into
a fraudulent Microsoft 365 login page.

Attackers subsequently gained mailbox access,
created forwarding rules and accessed sensitive
financial communications.

### Identified Security Gaps

- MFA not enforced for standard employees.
- No Conditional Access policies.
- Insufficient centralised threat detection.
- Unauthorised mailbox forwarding activity.

### Recommended Security Controls

| Control Type | Proposed Solution |
|---|---|
| Prevention | MFA and Conditional Access |
| Email Protection | Defender for Office 365 |
| Detection | Suspicious sign-ins and forwarding-rule alerts |
| Investigation | Microsoft Defender XDR and Sentinel |
| Response | Revoke sessions, secure identity and remove malicious rules |

### Business Objective

Reduce credential compromise and prevent
unauthorised mailbox access.

---

## 3. Incident 02 — Azure Storage Exposure

### Incident Summary

An Azure Storage account was accidentally
exposed publicly for 12 days.

Approximately 120,000 records were estimated
to have been exposed, including customer and
financial information.

### Identified Security Gaps

- No cloud security posture management.
- Insufficient configuration governance.
- Lack of proactive exposure monitoring.

### Recommended Security Controls

| Control Type | Proposed Solution |
|---|---|
| Prevention | Azure Policy and restricted public access |
| Access Control | Azure RBAC and private endpoints |
| Detection | Defender for Cloud and storage monitoring |
| Investigation | Azure activity and storage resource logs |
| Response | Restrict access, preserve evidence and assess exposure |

### Business Objective

Prevent unintended public exposure of
sensitive customer information.

---

## 4. Incident 03 — Ransomware

### Incident Summary

A ransomware incident affected 35 employee
laptops and one file server.

The incident resulted in four days of recovery
and an estimated AUD $250,000 business impact.

The initial infection method was not established
in the supplied incident information.

### Identified Security Gaps

- No Endpoint Detection and Response (EDR).
- No centralised endpoint monitoring.
- No SIEM or automated response capabilities.

### Recommended Security Controls

| Control Type | Proposed Solution |
|---|---|
| Prevention | Attack Surface Reduction and patch management |
| Endpoint Protection | Defender for Endpoint |
| Detection | Defender XDR and Microsoft Sentinel |
| Containment | Endpoint isolation and network segmentation |
| Recovery | Protected backups and validated restoration |

### Business Objective

Reduce ransomware exposure, contain affected
systems and improve recovery readiness.

---

## 5. Incident-to-Control Architecture

```mermaid
flowchart TD
    A["Phishing"] --> D["Identity and Email Security"]
    B["Cloud Data Exposure"] --> E["Cloud Security and Governance"]
    C["Ransomware"] --> F["Endpoint Security and Recovery"]

    D --> G["Microsoft Sentinel and Defender XDR"]
    E --> G
    F --> G

    G --> H["Threat Detection"]
    H --> I["SOC Investigation"]
    I --> J["Incident Response"]
    J --> K["Continuous Security Improvement"]

    style A fill:#b91c1c,color:#ffffff
    style B fill:#b91c1c,color:#ffffff
    style C fill:#b91c1c,color:#ffffff
    style G fill:#0078D4,color:#ffffff
    style K fill:#166534,color:#ffffff
```

## 6. Strategic Security Recommendations

- Prioritise the organisation's highest-impact threats.
- Strengthen identity and endpoint security.
- Prevent insecure cloud configurations.
- Establish centralised security monitoring.
- Develop documented incident response playbooks.
- Validate security controls through practical testing.

## 7. Conclusion

The incident analysis supports a risk-driven
security architecture in which technology
investments address identified business threats.

Recommended controls will be incorporated into
the proposed enterprise Zero Trust architecture.
