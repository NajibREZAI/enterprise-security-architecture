# Enterprise Email Security Architecture

**Organisation:** FinRetail Global Pty Ltd  
**Designed by:** Najib Rezai

![Microsoft](https://img.shields.io/badge/Microsoft-Defender_for_Office_365-0078D4?style=for-the-badge)
![Email Security](https://img.shields.io/badge/Security-Email_Protection-663399?style=for-the-badge)

---

## 1. Business Requirement

FinRetail Global requires advanced email security
to protect employees from phishing, malware,
credential theft and business email compromise.

A previous phishing attack compromised a finance
employee's mailbox, allowing attackers to create
forwarding rules and access sensitive invoices.

The incident resulted in an estimated AUD $75,000
financial impact.

## 2. Proposed Email Security Architecture

```mermaid
flowchart TD

    A["Incoming Email"]
    A --> B["Exchange Online Protection"]
    B --> C["Defender for Office 365"]

    C --> D["Anti-Phishing"]
    C --> E["Safe Links"]
    C --> F["Safe Attachments"]

    D --> G["Threat Evaluation"]
    E --> G
    F --> G

    G --> H{"Threat Detected?"}

    H -->|No| I["Email Delivered"]
    H -->|Yes| J["Block or Quarantine"]

    C --> X["Defender XDR"]
    J --> X

    X --> S["Microsoft Sentinel"]
    S --> SOC["SOC Investigation and Response"]

    style B fill:#475569,color:#ffffff
    style C fill:#0078D4,color:#ffffff
    style I fill:#166534,color:#ffffff
    style J fill:#b91c1c,color:#ffffff
    style X fill:#663399,color:#ffffff
    style S fill:#153b68,color:#ffffff
```

The diagram represents conceptual email protection
layers and their integration with security operations.

## 3. Proposed Email Security Controls

| Security Control | Business Purpose |
|---|---|
| Exchange Online Protection | Spam and malware filtering |
| Anti-Phishing | Detect phishing and impersonation |
| Safe Links | Evaluate malicious URLs, including at click time |
| Safe Attachments | Analyse potentially harmful files |
| SPF | Validate authorised sending infrastructure |
| DKIM | Authenticate email using digital signatures |
| DMARC | Enforce domain authentication policy |
| Quarantine | Restrict access to suspicious messages |
| External Forwarding Restrictions | Reduce unauthorised mailbox data forwarding |
| User Reporting | Enable employees to report suspicious email |

## 4. Proposed Protection Policies

| Policy | Target Population | Protection |
|---|---|---|
| Standard Preset Security | General workforce | Baseline recommended protection |
| Strict Preset Security | Finance, executives and selected administrators | Stronger threat protection |
| External Forwarding Control | Corporate mailboxes | Block unauthorised automatic forwarding |
| Domain Authentication | Corporate email domains | SPF, DKIM and DMARC |
| User Reporting | Workforce | Suspicious email reporting |

Policy scope, precedence and business exceptions
must be reviewed before deployment.

## 5. Business Email Compromise Protection

The following controls are proposed to reduce
credential theft and mailbox compromise.

- Phishing-resistant MFA.
- Conditional Access.
- User and domain impersonation protection.
- Mailbox forwarding restrictions.
- Suspicious inbox rule monitoring.
- Sign-in risk detection.
- Independent verification of payment detail changes.
- Employee phishing awareness training.

## 6. Phishing Incident Response

```mermaid
flowchart TD

    A["Suspicious Email or User Report"]
    A --> B["Defender XDR Incident"]
    B --> C["SOC Investigation"]
    C --> D{"Account Compromised?"}

    D -->|Yes| E["Secure Account and Revoke Sessions"]
    D -->|No| F["Review and Remove Malicious Email"]

    E --> G["Review Inbox and Forwarding Rules"]
    G --> H["Assess Data and Financial Exposure"]
    F --> I["Remediation"]
    H --> I

    I --> J["Recovery and Incident Review"]

    style A fill:#b45309,color:#ffffff
    style B fill:#0078D4,color:#ffffff
    style E fill:#b91c1c,color:#ffffff
    style J fill:#166534,color:#ffffff
```

## 7. SOC Detection Opportunities

| Suspicious Activity | Monitoring Source |
|---|---|
| Phishing email delivery | Defender for Office 365 |
| Malicious attachment detection | Safe Attachments |
| Suspicious URL clicks | Safe Links |
| Unexpected mailbox forwarding | Microsoft 365 audit and email telemetry |
| Suspicious account sign-ins | Microsoft Entra Sign-in Logs |
| Account compromise indicators | Defender XDR |
| Correlated security events | Microsoft Sentinel |

Detection rules will be developed during
the SOC architecture phase.

## 8. Proposed Deployment Strategy

1. Review existing email protection policies.
2. Confirm Microsoft 365 security entitlements.
3. Apply Standard protection to a pilot group.
4. Apply Strict protection to selected high-risk users.
5. Configure and validate domain authentication.
6. Restrict unauthorised external forwarding.
7. Enable suspicious email reporting.
8. Monitor policy effectiveness and false positives.
9. Expand approved policies across the organisation.

DMARC enforcement will be introduced gradually
after legitimate sending services are identified.

## 9. Security Validation

| Validation Test | Expected Outcome |
|---|---|
| Standard protection assignment | Intended pilot users covered |
| Strict protection assignment | Selected high-risk users covered |
| Safe Links policy review | Supported URL protection configured |
| Safe Attachments policy review | Attachment analysis configured |
| External forwarding test | Unauthorised forwarding restricted |
| Domain authentication review | SPF, DKIM and DMARC validated |
| Approved phishing simulation | User reporting and response assessed |

Testing will use authorised accounts and benign
security simulation methods.

## 10. Proposed Performance Indicators

| Metric | Design Target |
|---|---|
| Eligible mailbox protection coverage | 100% |
| Selected high-risk user protection | 100% |
| Unauthorised automatic external forwarding | Blocked |
| Corporate domain authentication | All approved domains configured |
| Phishing reporting rate | Improve over baseline |
| Phishing incident response time | Reduce over baseline |

These targets represent intended security outcomes.

## 11. Risk Alignment

| Risk ID | Addressed Risk |
|---|---|
| R-01 | Phishing and credential compromise |
| R-04 | Delayed threat detection |
| R-05 | Privileged account compromise |
| R-06 | Sensitive customer data leakage |

[Enterprise Risk Register](../02-risk-assessment/risk-register.md)

## References

- [Microsoft Defender for Office 365](https://learn.microsoft.com/en-us/defender-office-365/mdo-deployment-guide)
- [Preset Security Policies](https://learn.microsoft.com/en-us/defender-office-365/preset-security-policies)
- [Recommended Email Security Settings](https://learn.microsoft.com/en-us/defender-office-365/recommended-settings-for-eop-and-office365)

