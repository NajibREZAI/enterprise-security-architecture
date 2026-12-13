# Enterprise Zero Trust Security Architecture

**Organisation:** FinRetail Global Pty Ltd  
**Designed by:** Najib Rezai

![Zero Trust](https://img.shields.io/badge/Architecture-Zero_Trust-202020?style=for-the-badge)
![Microsoft](https://img.shields.io/badge/Security-Microsoft-0078D4?style=for-the-badge)

---

## 1. Business Objective

Design a modern enterprise security architecture
that protects 500 employees, critical financial
applications and approximately 3 million
customer records.

The architecture addresses previously identified
phishing, ransomware and cloud data exposure
incidents while supporting secure remote working.

## 2. Zero Trust Principles

| Principle | Security Implementation |
|---|---|
| Verify Explicitly | Validate identity, device health and access risk |
| Least Privilege | Grant only necessary permissions |
| Assume Breach | Segment resources and continuously monitor threats |

No user or device receives implicit trust based
solely on its network location.

---

## 3. Proposed Enterprise Architecture

```mermaid
flowchart TD

    U["Employees / Administrators / Contractors"]
    AD["On-Premises Active Directory"]
    D["Corporate and Personal Devices"]

    AD -->|"Identity Synchronisation"| E["Microsoft Entra ID"]
    U --> E

    D --> I["Microsoft Intune"]
    I -->|"Device Compliance"| CA["Conditional Access"]

    E --> CA
    R["Entra Identity Protection"] -->|"Risk Signals"| CA

    CA --> A{"Access Requirements Met?"}

    A -->|No| DENY["Access Denied"]
    A -->|Yes| AUTH["Resource Authorisation"]

    P["PIM / RBAC"] --> AUTH

    AUTH --> M["Microsoft 365"]
    AUTH --> AZ["Azure Resources"]
    AUTH --> B["Business Applications"]

    M --> X["Defender XDR"]
    D --> EP["Defender for Endpoint"]
    EP --> X

    AZ --> C["Defender for Cloud"]

    M --> DP["Microsoft Purview"]

    E --> S["Microsoft Sentinel"]
    X --> S
    C --> S
    DP -. Supported Audit Telemetry .-> S

    S --> SOC["SOC Monitoring and Incident Response"]

    style E fill:#0078D4,color:#ffffff
    style CA fill:#663399,color:#ffffff
    style DENY fill:#b91c1c,color:#ffffff
    style AUTH fill:#166534,color:#ffffff
    style S fill:#153b68,color:#ffffff
    style SOC fill:#166534,color:#ffffff
```

This diagram represents the proposed logical
security architecture and its major integrations.

---

## 4. Security Architecture Domains

| Domain | Proposed Technology | Security Purpose |
|---|---|---|
| Identity | Microsoft Entra ID | Secure authentication |
| Privileged Access | Entra PIM and RBAC | Reduce excessive privileges |
| Devices | Microsoft Intune | Device compliance |
| Endpoint | Defender for Endpoint | Detect and contain threats |
| Email | Defender for Office 365 | Phishing protection |
| Hybrid Identity | Defender for Identity | Active Directory threat detection |
| Cloud | Defender for Cloud | Cloud security posture and workload protection |
| Network | Azure Firewall, WAF, Private Endpoints | Network and application protection |
| Data | Microsoft Purview | Classification and information protection |
| SOC | Microsoft Sentinel and Defender XDR | Detection, investigation and response |

---

## 5. Risk-to-Control Mapping

| Risk ID | Identified Risk | Proposed Control |
|---|---|---|
| R-01 | Credential compromise | MFA and Conditional Access |
| R-02 | Ransomware | EDR, ASR and protected backups |
| R-03 | Azure storage exposure | Azure Policy and private endpoints |
| R-04 | Delayed threat detection | Sentinel and Defender XDR |
| R-05 | Privileged account compromise | PIM and least privilege |
| R-06 | Customer data leakage | Purview DLP |
| R-07 | Unmanaged devices | Intune and Conditional Access |

[View Enterprise Risk Register](../02-risk-assessment/risk-register.md)

---

## 6. Defence-in-Depth Strategy

```mermaid
flowchart TD
    A["Layer 1 — Identity Security"]
    A --> B["Layer 2 — Endpoint and Device Security"]
    B --> C["Layer 3 — Network and Application Security"]
    C --> D["Layer 4 — Cloud Workload Protection"]
    D --> E["Layer 5 — Data Protection"]
    E --> F["Layer 6 — Security Monitoring and Response"]

    style A fill:#0078D4,color:#ffffff
    style B fill:#2563eb,color:#ffffff
    style C fill:#663399,color:#ffffff
    style D fill:#038387,color:#ffffff
    style E fill:#b45309,color:#ffffff
    style F fill:#166534,color:#ffffff
```

Multiple security layers reduce reliance on
individual controls and limit the impact of
a successful security breach.

---

## 7. Architecture Design Decisions

| Decision | Business Justification |
|---|---|
| Microsoft-first architecture | Leverage existing E5 capabilities where licensed |
| Zero Trust access | Reduce implicit trust and credential-based attacks |
| Group-based permissions | Simplify access governance |
| Just-in-Time privileges | Reduce standing administrative access |
| Centralised monitoring | Support the limited security team |
| Phased deployment | Reduce operational disruption |
| Defence-in-depth | Limit the impact of security control failures |

## 8. Expected Business Outcomes

- Reduced identity-based security risks.
- Stronger protection against ransomware.
- Reduced cloud misconfiguration exposure.
- Improved security monitoring and response.
- Secure employee remote access.
- Improved protection of customer information.

## 9. Implementation Status

The architecture represents the proposed
enterprise target state.

Practical implementation and verified security
outcomes will be documented separately.


---

## 🏗️ Security Architecture

| Architecture Domain | Documentation | Status |
|---|---|---|
| Zero Trust Architecture | [View Design](03-security-architecture/zero-trust-architecture.md) | ✅ Designed |
| Hybrid Identity Security | [View Design](03-security-architecture/identity-security.md) | ✅ Designed |
| Endpoint Security | [View Design](03-security-architecture/endpoint-security.md) | ✅ Designed |
| Email Security | [View Design](03-security-architecture/email-security.md) | ✅ Designed |
| Cloud Security | Coming Next | 🟡 Planned |
| Network Security | Coming Next | 🟡 Planned |
| Data Protection | Pending | 🟡 Planned |
| SOC Architecture | Pending | 🟡 Planned |

---


---

## References

- [Microsoft Zero Trust](https://learn.microsoft.com/en-us/security/zero-trust/zero-trust-overview)
- [Zero Trust Security in Azure](https://learn.microsoft.com/en-us/azure/security/fundamentals/zero-trust)

---
