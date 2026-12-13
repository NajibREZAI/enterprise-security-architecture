# Enterprise Identity Security Architecture

**Organisation:** FinRetail Global Pty Ltd  
**Designed by:** Najib Rezai

![Entra ID](https://img.shields.io/badge/Microsoft-Entra_ID-0078D4?style=for-the-badge)
![IAM](https://img.shields.io/badge/Security-IAM-663399?style=for-the-badge)
![PIM](https://img.shields.io/badge/Access-PIM-2E8B57?style=for-the-badge)

---

## 1. Business Requirement

FinRetail Global requires secure identity management
for 500 users across its hybrid on-premises and
cloud environment.

A previous credential-based phishing incident
resulted in an estimated AUD $75,000 financial impact.

The proposed architecture strengthens authentication,
controls administrative privileges and protects
business resources from unauthorised access.

## 2. Current Identity Environment

| Component | Existing Configuration |
|---|---|
| On-Premises Identity | Active Directory Forest |
| Domain Controllers | 4 |
| Operating System | Windows Server 2022 |
| Cloud Identity | Microsoft Entra ID |
| Licensing | Microsoft 365 E5 |
| MFA | Administrators only |
| Conditional Access | Not implemented |
| PIM | Not implemented |

---

## 3. Proposed Hybrid Identity Architecture

```mermaid
flowchart TD

    AD["Active Directory — 4 Domain Controllers"]

    AD --> SYNC["Microsoft Entra Connect Sync"]
    SYNC -->|"Password Hash Synchronisation"| E["Microsoft Entra ID"]

    ST["Staging Sync Server"] -. Proposed Failover .-> SYNC

    E --> MFA["Strong Authentication"]
    E --> CA["Conditional Access"]
    E --> PIM["Privileged Identity Management"]
    E --> IP["Identity Protection"]

    MFA --> A["Secure Access Evaluation"]
    CA --> A
    IP --> A

    A --> AUTH["Resource Authorisation"]
    PIM --> AUTH

    AUTH --> M["Microsoft 365"]
    AUTH --> AZ["Azure Resources"]
    AUTH --> APP["Business Applications"]

    E --> LOG["Entra Audit and Sign-in Logs"]
    AD --> MDI["Defender for Identity"]
    MDI --> XDR["Defender XDR"]

    LOG --> S["Microsoft Sentinel"]
    XDR --> S

    style AD fill:#475569,color:#ffffff
    style E fill:#0078D4,color:#ffffff
    style PIM fill:#663399,color:#ffffff
    style S fill:#153b68,color:#ffffff
```

Password Hash Synchronisation is proposed to
support resilient cloud authentication.

The existing synchronisation configuration
must be assessed before migration.

---

## 4. Identity Population and Access Strategy

| User Category | Number | Proposed Access Model |
|---|---:|---|
| Employees | 450 | Standard role-based access |
| IT Administrators | 15 | Separate administrative accounts and PIM |
| Developers | 20 | Scoped development resource access |
| Contractors | 10 | Time-limited and restricted access |
| Executives | 5 | Enhanced authentication and threat protection |
| Total | 500 | Centralised identity governance |

---

## 5. Proposed Conditional Access Policies

| Policy | Target | Security Requirement |
|---|---|---|
| CA-01-Require-MFA | Workforce users | Require MFA |
| CA-02-Admin-Strong-Auth | Administrators | Phishing-resistant MFA |
| CA-03-Block-Legacy-Auth | Applicable users | Block legacy authentication |
| CA-04-Require-Compliant-Device | Sensitive corporate applications | Require compliant devices |
| CA-05-Contractor-Access | Contractors | MFA and restricted application scope |
| CA-06-Risky-SignIn | Applicable users | Risk-based authentication |
| CA-07-BYOD-Protection | Personal mobile devices | Require app protection where supported |

### Safe Deployment Strategy

1. Confirm licensing and authentication prerequisites.
2. Establish emergency access accounts.
3. Test policies against pilot groups.
4. Use Report-only mode and What If evaluation.
5. Review sign-in logs and business impact.
6. Enforce approved policies gradually.
7. Maintain monitoring and rollback procedures.

---

## 6. Privileged Identity Management

Administrative access will follow the
Just-in-Time (JIT) access model.

| Security Setting | Proposed Configuration |
|---|---|
| Role assignment | Eligible wherever appropriate |
| Activation duration | Maximum 2 hours for routine roles |
| Authentication | Strong authentication |
| Justification | Required |
| Approval | Required for selected high-impact roles |
| Notifications | Enabled |
| Access reviews | Monthly |

```mermaid
flowchart LR

    A["Administrator"]
    A --> B["Eligible Role"]
    B --> C["Activation Request"]
    C --> D["Authentication and Justification"]
    D --> E["Approval if Required"]
    E --> F["Temporary Administrative Access"]
    F --> G["Activation Expires"]

    style B fill:#0078D4,color:#ffffff
    style F fill:#166534,color:#ffffff
    style G fill:#475569,color:#ffffff
```

Emergency access accounts are treated separately
from routine administrative role activation.

---

## 7. Proposed Role-Based Access Control

| Business Role | Intended Permissions |
|---|---|
| SOC Analyst | Security Reader or scoped investigation permissions |
| Security Engineer | Approved eligible security administration |
| Help Desk | Scoped help desk permissions |
| Developer | Scoped development resource permissions |
| Cloud Administrator | Eligible Azure resource administration |
| Contractor | Approved application-specific access |
| Standard Employee | Authorised business resources only |

Actual role assignments will depend on business
requirements and effective-access validation.

---

## 8. Emergency Access and Hybrid Identity Security

- Maintain two dedicated cloud-only emergency access accounts.
- Protect them with independent phishing-resistant authentication.
- Exclude them from policies that could cause administrative lockout.
- Monitor and regularly test emergency account access.
- Deploy Defender for Identity for supported AD infrastructure.
- Protect and monitor domain controllers and synchronisation servers.
- Restrict privileged on-premises administrative access.
- Use managed identities for supported Azure workloads.

---

## 9. Identity Security Monitoring

| Event | Monitoring Source |
|---|---|
| Failed or suspicious sign-ins | Entra Sign-in Logs |
| Unexpected group changes | Entra Audit Logs |
| Risky identities | Entra Identity Protection |
| Privileged role activations | PIM Audit History |
| Active Directory threats | Defender for Identity |
| Cross-domain security incidents | Defender XDR |
| Identity-related detections | Microsoft Sentinel |

---

## 10. Proposed Validation Tests

| Test | Expected Result |
|---|---|
| Standard employee authentication | MFA required |
| Legacy authentication attempt | Blocked |
| Unmanaged device accessing sensitive application | Restricted |
| Administrator without activated role | Privileged action denied |
| Approved PIM activation | Temporary access granted |
| PIM activation expiry | Privileged access expires |
| Emergency access test | Administrative recovery remains possible |
| Suspicious sign-in activity | Detectable security event |

These tests represent planned validation activities.

## 11. Proposed Security Performance Indicators

| Metric | Design Target |
|---|---|
| Workforce MFA coverage | 100% of applicable users |
| Standing routine privileged assignments | Minimise |
| Legacy authentication | Blocked |
| Privileged role reviews | Monthly |
| Emergency access verification | Quarterly |
| Identity log monitoring | Continuous |

These targets are proposed, not measured results.

---

## 12. Supporting Practical Experience

The following project demonstrates my previous
practical experience with Microsoft Entra ID,
identity provisioning, Conditional Access,
group-based access, PIM and SharePoint security.

[Microsoft Entra Identity Security Project](https://github.com/NajibREZAI/microsoft-entra-identity-security)

---

## References

- [Microsoft Entra Hybrid Authentication](https://learn.microsoft.com/en-us/entra/architecture/resilience-in-hybrid)
- [Privileged Identity Management](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure)
- [Emergency Access Accounts](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access)

---
