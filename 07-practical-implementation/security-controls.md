# Practical Security Control Implementation

**Organisation:** FinRetail Global Pty Ltd  
**Prepared by:** Najib Rezai

---

## 1. Objective

Validate representative security controls from the
proposed enterprise cybersecurity architecture.

## 2. Practical Security Exercises

| ID | Security Control | Validation Method | Status |
|---|---|---|---|
| SC-01 | Conditional Access | What If evaluation | Pending |
| SC-02 | Endpoint Detection | Authorised Defender detection test | Pending |
| SC-03 | Email Security | Protection policy review | Pending |
| SC-04 | Azure Storage Security | Configuration assessment | Pending |
| SC-05 | Password Spraying Detection | Synthetic KQL query | Pending |
| SC-06 | Mailbox Forwarding Detection | Synthetic KQL query | Pending |

## 3. Detection Engineering

KQL test scenarios are designed to demonstrate:

- Authentication log analysis.
- Potential password spraying detection.
- Suspicious mailbox rule detection.
- Detection threshold tuning.
- Positive and negative security testing.
- False positive considerations.

Synthetic test results validate detection logic,
not production telemetry collection or SIEM deployment.

[View Detection Engineering](../04-soc-operations/kql-detection-rules.md)

## 4. Implementation Methodology

```mermaid
flowchart LR
    A["Select Security Control"]
    A --> B["Authorised Lab Test"]
    B --> C["Capture Evidence"]
    C --> D["Evaluate Results"]
    D --> E["Document Findings"]
    E --> F["Improve Security Design"]

    style B fill:#0078D4,color:#ffffff
    style E fill:#663399,color:#ffffff
    style F fill:#166534,color:#ffffff
```

## 5. Evidence

Supporting evidence is maintained in the sanitised
screenshots directory after tests are performed.

[View Security Evidence](../screenshots-sanitised/)

## 6. Limitations

The full enterprise environment is simulated.
--
