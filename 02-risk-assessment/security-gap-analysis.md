# 🔍 Enterprise Security Gap Analysis

**Organisation:** FinRetail Global Pty Ltd  
**Prepared by:** Najib Rezai

---

## 1. Objective

Evaluate the organisation's existing cybersecurity
capabilities against the proposed enterprise security
architecture and identify areas requiring improvement.

## 2. Current State VS Target State

| Security Domain | Current State | Proposed Target State | Priority |
|---|---|---|---|
| Identity | MFA for administrators only | MFA, Conditional Access, PIM and RBAC | 🔴 Critical |
| Endpoint | Defender Antivirus | Defender for Endpoint, EDR and ASR | 🔴 Critical |
| Email | Previous mailbox compromise | Defender for Office 365 | 🔴 Critical |
| Cloud | Basic cloud security | Defender for Cloud, CSPM and Azure Policy | 🔴 Critical |
| SOC | Basic log collection | Sentinel, Defender XDR and SOAR | 🔴 Critical |
| Data | No DLP or classification | Purview DLP and sensitivity labels | 🔴 Critical |
| Device Management | No compliance policies | Microsoft Intune | 🟠 High |
| Remote Working | No formal BYOD policy | Conditional Access and app protection | 🟠 High |
| Recovery | Daily backups | Protected backups and recovery testing | 🟠 High |
| Network | Detailed controls not documented | Segmentation, WAF and private endpoints | 🟠 High |
| Compliance | Requirements identified | Control mapping and continuous assessment | 🟠 High |

---

## 3. Security Improvement Strategy

### Identity Security

Introduce stronger authentication and controlled
privileged access to reduce credential-based attacks.

### Endpoint and Email Security

Deploy endpoint detection and response, attack surface
reduction and advanced phishing protection.

### Cloud Security

Prevent insecure configurations and restrict
unauthorised access to sensitive Azure resources.

### Security Operations

Establish centralised monitoring, incident detection,
automated response and threat hunting capabilities.

### Data Protection

Classify sensitive information and prevent
unauthorised disclosure using data protection controls.

---

## 4. Technology Investment Strategy

FinRetail Global already has Microsoft 365 E5 licensing.

Existing security entitlements should be assessed and
utilised before purchasing additional technologies.

Azure consumption, server protection, SIEM ingestion,
network services and implementation costs require
separate budget assessment.

## 5. Expected Security Improvements

| Business Risk | Proposed Improvement |
|---|---|
| Credential compromise | Stronger authentication |
| Ransomware | Earlier detection and containment |
| Cloud data exposure | Preventive configuration controls |
| Delayed incident response | Centralised monitoring and automation |
| Sensitive data leakage | Classification and DLP |
| Unmanaged device access | Device compliance and access restrictions |

## 6. Conclusion

The existing security controls do not adequately
address the organisation's identified threats.

A layered Zero Trust architecture is proposed to
reduce security gaps while maintaining business
continuity and budget constraints.

The target state represents proposed improvements,
not verified implementation outcomes.

---

[Enterprise Risk Register](risk-register.md)

[Security Incident Analysis](incident-analysis.md)
