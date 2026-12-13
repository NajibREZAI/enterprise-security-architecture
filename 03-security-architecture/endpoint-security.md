# Enterprise Endpoint Security Architecture

**Organisation:** FinRetail Global Pty Ltd  
**Designed by:** Najib Rezai

![Defender](https://img.shields.io/badge/Microsoft-Defender_for_Endpoint-0078D4?style=for-the-badge)
![Intune](https://img.shields.io/badge/Microsoft-Intune-663399?style=for-the-badge)
![EDR](https://img.shields.io/badge/Security-EDR-2E8B57?style=for-the-badge)

---

## 1. Business Requirement

FinRetail Global requires an enterprise endpoint security
solution to protect employee devices, servers and sensitive
business information.

A previous ransomware incident affected 35 employee laptops
and one file server, resulting in AUD $250,000 in business
impact and four days of recovery.

The proposed architecture strengthens endpoint prevention,
detection, investigation and response capabilities.

## 2. Endpoint Environment

| Device Type | Quantity |
|---|---:|
| Windows 11 laptops | 420 |
| Windows servers | 30 |
| Linux servers | 20 |
| Corporate mobile devices | 50 |
| Total managed device scope | 520 |

Personal mobile devices are also permitted, but the
organisation has no formal BYOD policy.

## 3. Current Security Gaps

- Basic antivirus protection.
- No Endpoint Detection and Response (EDR).
- No centralised endpoint monitoring.
- No device compliance policies.
- No formal BYOD security policy.

## 4. Proposed Endpoint Architecture

```mermaid
flowchart TD

    A["Windows 11 Corporate Devices"]
    B["Windows and Linux Servers"]
    C["Corporate and Personal Mobile Devices"]

    A --> I["Microsoft Intune"]
    C --> I

    I --> P["Security and Compliance Policies"]
    P --> CA["Entra Conditional Access"]

    A --> D["Defender for Endpoint"]
    B --> D

    D --> X["Microsoft Defender XDR"]
    D -->|"Device Risk Signals"| I

    X --> S["Microsoft Sentinel"]
    S --> SOC["SOC Investigation and Response"]

    style I fill:#0078D4,color:#ffffff
    style D fill:#2563eb,color:#ffffff
    style X fill:#663399,color:#ffffff
    style S fill:#153b68,color:#ffffff
    style SOC fill:#166534,color:#ffffff
```

Server onboarding and protection require separate
licensing and platform-specific configuration.

## 5. Proposed Endpoint Security Controls

| Security Control | Business Purpose |
|---|---|
| Defender Antivirus | Prevent known malware infections |
| Endpoint Detection and Response | Detect and investigate suspicious activity |
| Attack Surface Reduction | Restrict high-risk application behaviour |
| Tamper Protection | Protect security settings from unauthorised changes |
| BitLocker | Protect data on Windows devices |
| Host Firewall | Restrict unauthorised network connections |
| Vulnerability Management | Identify and prioritise security weaknesses |
| Patch Management | Reduce exposure to known vulnerabilities |
| Endpoint Isolation | Contain compromised devices |

## 6. Microsoft Intune Device Compliance

| Compliance Requirement | Proposed Configuration |
|---|---|
| Disk encryption | Required on applicable corporate devices |
| Antivirus | Enabled and up to date |
| Firewall | Enabled |
| Operating system | Supported and patched |
| Secure Boot | Required where supported |
| Device risk level | Low or below for sensitive applications |
| Mobile devices | Appropriate PIN and app protection |

Non-compliant devices will be restricted from sensitive
business applications through Conditional Access.

## 7. Attack Surface Reduction Strategy

| Proposed ASR Control | Security Purpose |
|---|---|
| Block Office applications from creating child processes | Reduce malicious document execution |
| Block executable content from email and webmail | Reduce malware delivery |
| Block credential stealing from LSASS | Protect operating system credentials |
| Block abuse of vulnerable signed drivers | Reduce kernel-level attack exposure |
| Use advanced ransomware protection | Restrict ransomware-related behaviour |

ASR rules will initially be evaluated in Audit mode
before approved rules are moved into Block mode.

## 8. Ransomware Detection and Response

```mermaid
flowchart LR

    A["Suspicious Endpoint Activity"]
    A --> B["Defender for Endpoint Alert"]
    B --> C["Defender XDR Incident"]
    C --> D["SOC Investigation"]
    D --> E["Endpoint Containment"]
    E --> F["Remediation and Recovery"]
    F --> G["Post-Incident Review"]

    style A fill:#b91c1c,color:#ffffff
    style B fill:#0078D4,color:#ffffff
    style E fill:#b45309,color:#ffffff
    style G fill:#166534,color:#ffffff
```

Containment actions must be authorised and evaluated
against potential business disruption.

## 9. Proposed Deployment Strategy

1. Confirm licensing and device compatibility.
2. Establish a representative endpoint pilot group.
3. Enrol supported corporate devices into Intune.
4. Onboard devices into Defender for Endpoint.
5. Deploy security baselines and compliance policies.
6. Evaluate ASR rules in Audit mode.
7. Validate detection and containment capabilities.
8. Gradually expand approved security policies.

## 10. Security Validation

| Validation Test | Expected Outcome |
|---|---|
| Endpoint onboarding | Device visible in Defender inventory |
| Security telemetry | Endpoint events available for investigation |
| Device encryption | Encryption status reported correctly |
| Non-compliant device | Sensitive application access restricted |
| Approved benign detection test | Test alert generated |
| ASR audit test | Relevant audit event recorded |
| Endpoint isolation test | Authorised lab device isolated and restored |

All tests represent planned validation activities.

## 11. Proposed Performance Indicators

| Security Metric | Target |
|---|---|
| Supported corporate endpoint EDR coverage | 100% |
| Corporate device compliance | At least 95% |
| Supported corporate laptop encryption | 100% |
| Critical security alerts | Prioritised SOC investigation |
| Ransomware containment | Reduce time to containment |

Targets are proposed and have not yet been measured.

## 12. Risk Alignment

| Risk ID | Addressed Risk |
|---|---|
| R-02 | Ransomware |
| R-04 | Delayed threat detection |
| R-07 | Unmanaged devices and BYOD |
| R-10 | Inadequate recovery readiness |
| R-12 | Unauthorised network access |

[Enterprise Risk Register](../02-risk-assessment/risk-register.md)

## References

- [Microsoft Defender for Endpoint](https://learn.microsoft.com/en-us/defender-endpoint/microsoft-defender-endpoint)
- [Microsoft Intune Endpoint Security](https://learn.microsoft.com/en-us/intune/intune-service/protect/endpoint-security)
- [Attack Surface Reduction](https://learn.microsoft.com/en-us/defender-endpoint/overview-attack-surface-reduction)
> the proposed target architecture.

