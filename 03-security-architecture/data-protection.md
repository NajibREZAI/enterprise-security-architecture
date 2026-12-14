# Enterprise Data Protection Architecture

**Organisation:** FinRetail Global Pty Ltd  
**Designed by:** Najib Rezai

![Purview](https://img.shields.io/badge/Microsoft-Purview-0078D4?style=for-the-badge)
![DLP](https://img.shields.io/badge/Security-DLP-663399?style=for-the-badge)
![Data Security](https://img.shields.io/badge/Security-Data_Protection-2E8B57?style=for-the-badge)

---

## 1. Business Requirement

FinRetail Global maintains approximately three million
customer records and processes 250,000 transactions daily.

A previous Azure Storage incident exposed approximately
120,000 records for 12 days.

The proposed architecture aims to protect sensitive
customer information, financial records and confidential
business documents from unauthorised disclosure.

## 2. Current Security Gaps

- No formal data classification framework.
- No sensitivity labels.
- No Data Loss Prevention policies.
- Previous public exposure of sensitive information.
- Data protection monitoring capabilities not established.

---

## 3. Proposed Data Classification Framework

| Classification | Example Information | Required Protection |
|---|---|---|
| Public | Marketing and public announcements | Approved public distribution |
| Internal | Internal procedures and communications | Employee access only |
| Confidential | Financial reports and employee records | Restricted access and controlled sharing |
| Highly Confidential | Customer PII and payment information | Encryption, strict access and DLP |

Classification is based on business sensitivity
and the potential impact of unauthorised disclosure.

---

## 4. Proposed Data Protection Architecture

```mermaid
flowchart TD

    A["Customer and Business Information"]
    A --> B["Data Discovery and Classification"]

    B --> C["Microsoft Purview"]
    C --> D["Sensitivity Labels"]
    C --> E["Data Loss Prevention"]
    C --> F["Information Protection"]

    D --> G["Protected Microsoft 365 Content"]
    E --> G
    F --> G

    H["Azure SQL and Storage"] --> I["Azure Native Security Controls"]
    I --> J["Encryption / RBAC / Private Endpoints"]

    G --> K["Audit and Security Telemetry"]
    J --> K

    K --> L["Microsoft Sentinel"]
    L --> M["SOC Investigation and Response"]

    style C fill:#0078D4,color:#ffffff
    style E fill:#663399,color:#ffffff
    style J fill:#038387,color:#ffffff
    style L fill:#153b68,color:#ffffff
    style M fill:#166534,color:#ffffff
```

Microsoft Purview protects supported information
and services, while Azure-native controls protect
cloud databases and storage infrastructure.

---

## 5. Proposed Sensitivity Labels

| Label | Protection |
|---|---|
| Public | No additional restrictions |
| Internal | Internal distribution only |
| Confidential | Restricted sharing and encryption where required |
| Highly Confidential | Encryption and approved recipient permissions |

Sensitivity labels will be published to pilot users
before wider organisational deployment.

Label behaviour and encryption permissions must
be validated before enforcement.

## 6. Proposed Data Loss Prevention Policies

| Policy | Target Information | Proposed Action |
|---|---|---|
| DLP-01-Customer-PII | Sensitive personal information | Restrict unauthorised external sharing |
| DLP-02-Financial-Data | Sensitive financial information | Block or restrict prohibited transfers |
| DLP-03-Payment-Data | Payment card information | Block unauthorised transmission |
| DLP-04-Confidential-Files | Highly confidential documents | Restrict external sharing |
| DLP-05-Endpoint-Protection | Sensitive files on supported endpoints | Restrict prohibited copying and uploads |

DLP policies will be evaluated in simulation mode
before approved enforcement is introduced.

Exceptions must be documented and authorised.

---

## 7. Data Security Controls

| Control | Business Purpose |
|---|---|
| Encryption at Rest | Protect stored business information |
| Encryption in Transit | Protect information during transmission |
| Azure Key Vault | Secure keys, secrets and certificates |
| RBAC | Restrict access according to business roles |
| Private Endpoints | Reduce public exposure of sensitive Azure resources |
| Sensitivity Labels | Classify and protect supported documents |
| DLP | Reduce unauthorised information transfers |
| Audit Logging | Maintain visibility and accountability |
| Retention Policies | Manage information according to approved requirements |

## 8. Data Security Monitoring

| Security Event | Monitoring Source |
|---|---|
| Sensitive data sharing | Microsoft Purview Audit |
| DLP policy matches | Microsoft Purview DLP |
| Unexpected document access | Microsoft 365 audit logs |
| Suspicious storage access | Azure Storage resource logs |
| Key Vault access | Azure diagnostic logs |
| Correlated security incidents | Microsoft Sentinel |

## 9. Proposed Deployment Strategy

1. Identify sensitive business information.
2. Establish the data classification framework.
3. Configure and publish pilot sensitivity labels.
4. Create DLP policies in simulation mode.
5. Review matches, exceptions and false positives.
6. Validate encryption and resource permissions.
7. Introduce approved enforcement gradually.
8. Review security events and policy effectiveness.

---

## 10. Proposed Validation Tests

| Test | Expected Outcome |
|---|---|
| Apply confidential label | Correct classification and configured protection |
| Unauthorised external sharing | Restricted by applicable policy |
| Approved internal document sharing | Successful |
| Sensitive test data in external email | Detected or blocked |
| Prohibited endpoint file transfer | Restricted where supported |
| Public access to sensitive Azure storage | Denied |
| DLP audit event | Available for investigation |

Validation will use fictional test information only.

## 11. Risk Alignment

| Risk ID | Addressed Risk |
|---|---|
| R-03 | Azure storage data exposure |
| R-06 | Sensitive customer data leakage |
| R-09 | Regulatory non-compliance |
| R-11 | Unauthorised internal access |

[Enterprise Risk Register](../02-risk-assessment/risk-register.md)

## References

- [Microsoft Purview Information Protection](https://learn.microsoft.com/en-us/purview/information-protection)
- [Microsoft Purview Data Loss Prevention](https://learn.microsoft.com/en-us/purview/dlp-learn-about-dlp)

