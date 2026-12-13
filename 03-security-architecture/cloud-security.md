# Enterprise Cloud Security Architecture

**Organisation:** FinRetail Global Pty Ltd  
**Designed by:** Najib Rezai

![Azure](https://img.shields.io/badge/Cloud-Microsoft_Azure-0078D4?style=for-the-badge)
![CSPM](https://img.shields.io/badge/Security-CSPM-663399?style=for-the-badge)
![Cloud Security](https://img.shields.io/badge/Security-Cloud_Governance-2E8B57?style=for-the-badge)

---

## 1. Business Requirement

FinRetail Global requires a secure Azure cloud environment
to protect customer information, financial transactions
and critical business applications.

A previous Azure Storage misconfiguration exposed
approximately 120,000 records for 12 days.

The proposed architecture focuses on preventing
cloud misconfigurations, controlling resource access
and improving security visibility.

## 2. Critical Azure Resources

| Resource | Business Purpose |
|---|---|
| Customer Web Portal | Online customer services |
| Mobile Banking API | Financial transactions |
| Internal HR System | Employee information |
| Azure SQL Database | Customer and financial records |
| Azure Storage Accounts | Business documents and data |

## 3. Current Security Gaps

- Basic cloud security protection.
- No established cloud security posture management.
- No advanced workload protection.
- No formal cloud governance framework.
- Previous public exposure of sensitive data.

---

## 4. Proposed Cloud Security Architecture

```mermaid
flowchart TD

    A["Azure Subscription"]

    A --> B["Customer Web Portal"]
    A --> C["Mobile Banking API"]
    A --> D["Internal HR System"]
    A --> E["Azure SQL Database"]
    A --> F["Azure Storage Accounts"]

    P["Azure Policy"] -. Governance .-> A
    R["Entra ID and Azure RBAC"] -. Access Control .-> A
    K["Azure Key Vault"] -. Secrets and Keys .-> A

    E --> PE["Private Network Access"]
    F --> PE

    A --> M["Microsoft Defender for Cloud"]
    M --> CSPM["Security Posture Management"]
    M --> WP["Workload Protection"]

    M --> S["Microsoft Sentinel"]
    L["Azure Activity and Resource Logs"] --> S

    S --> SOC["SOC Investigation and Response"]

    style A fill:#0078D4,color:#ffffff
    style P fill:#663399,color:#ffffff
    style PE fill:#166534,color:#ffffff
    style M fill:#038387,color:#ffffff
    style S fill:#153b68,color:#ffffff
```

The architecture represents the proposed cloud
security and governance model.

---

## 5. Proposed Cloud Security Controls

| Technology | Security Purpose |
|---|---|
| Defender for Cloud | Cloud security posture and workload protection |
| Azure Policy | Prevent and audit insecure configurations |
| Azure RBAC | Enforce least-privilege resource access |
| Private Endpoints | Restrict resource access to private networks |
| Azure Key Vault | Protect secrets, certificates and keys |
| Managed Identities | Reduce dependency on stored credentials |
| Azure Monitor | Centralised infrastructure monitoring |
| Microsoft Sentinel | Security detection and incident response |

## 6. Azure Storage Security Design

| Security Configuration | Proposed Setting |
|---|---|
| Anonymous Blob Access | Disabled |
| Public Network Access | Disabled for sensitive storage |
| Private Endpoint | Enabled |
| Secure Transfer | Required |
| Minimum TLS | TLS 1.2 or stronger where supported |
| Authentication | Microsoft Entra ID preferred |
| Shared Key Access | Disabled where compatible |
| Encryption at Rest | Enabled |
| Diagnostic Logging | Enabled |
| Soft Delete and Versioning | Enabled where appropriate |

Private network connectivity does not replace
authentication and authorisation requirements.

## 7. Azure Policy Governance

| Proposed Policy | Intended Effect |
|---|---|
| Prevent anonymous blob access | Deny |
| Restrict public storage access | Audit, then Deny |
| Require secure transfer | Deny |
| Restrict approved Azure regions | Deny |
| Audit missing private endpoints | Audit |
| Audit missing diagnostic settings | Audit |
| Enforce approved resource tags | Audit or Deny |

Policies will be tested before enforcement to
prevent disruption to legitimate workloads.

Approved exceptions must be documented.

---

## 8. Storage Exposure Prevention

```mermaid
flowchart TD

    A["Storage Access Request"]
    A --> B{"Approved Private Network Path?"}

    B -->|No| C["Network Access Denied"]
    B -->|Yes| D{"Valid Identity and Data Permissions?"}

    D -->|No| C
    D -->|Yes| E["Authorised Storage Access"]

    E --> F["Storage Resource Logs"]
    F --> G["Microsoft Sentinel"]

    style C fill:#b91c1c,color:#ffffff
    style E fill:#166534,color:#ffffff
    style G fill:#153b68,color:#ffffff
```

## 9. Security Monitoring

| Security Event | Monitoring Source |
|---|---|
| Storage configuration changes | Azure Activity Log |
| Insecure resource configurations | Defender for Cloud |
| Unauthorised storage access attempts | Storage resource logs |
| Unexpected Azure role assignments | Azure Activity Log |
| Suspicious workload activity | Licensed Defender workload plans |
| Key Vault access activity | Key Vault diagnostic logs |

## 10. Proposed Validation Tests

| Test | Expected Result |
|---|---|
| Anonymous storage access | Denied |
| Public network access | Denied for sensitive storage |
| Approved private connection | Successful |
| Unauthorised identity access | Denied |
| Prohibited storage configuration | Azure Policy blocks deployment |
| Diagnostic logging | Relevant events available |
| Cloud posture assessment | Misconfigurations identified |

These tests represent planned validation activities.

## 11. Expected Security Outcomes

- Reduced cloud misconfiguration risks.
- Improved customer data protection.
- Reduced public exposure of sensitive resources.
- Stronger cloud access governance.
- Improved cloud threat detection.
- Centralised security visibility.

## 12. Risk Alignment

| Risk ID | Addressed Risk |
|---|---|
| R-03 | Azure storage data exposure |
| R-04 | Delayed threat detection |
| R-06 | Sensitive customer data leakage |
| R-08 | Cloud workload compromise |
| R-09 | Regulatory non-compliance |

[Enterprise Risk Register](../02-risk-assessment/risk-register.md)

---

## References

- [Microsoft Defender for Cloud](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-cloud-introduction)
- [Azure Storage Security](https://learn.microsoft.com/en-us/azure/storage/common/secure-storage)
- [Azure Storage Policy Definitions](https://learn.microsoft.com/en-us/azure/storage/common/policy-reference)

