# Cybersecurity Lab Environment

**Organisation:** FinRetail Global Pty Ltd  
**Designed by:** Najib Rezai

---

## 1. Lab Objective

Demonstrate representative enterprise cybersecurity
controls within an authorised, simulated environment.

The lab supports practical validation of selected
security architecture decisions without requiring
a full-scale production deployment.

## 2. Proposed Lab Technologies

| Technology | Validation Purpose |
|---|---|
| Microsoft Entra ID | Identity and access security |
| Microsoft 365 | Email and collaboration protection |
| Microsoft Defender XDR | Threat detection and investigation |
| Microsoft Defender for Endpoint | Endpoint security testing |
| Microsoft Azure | Cloud resource security |
| Microsoft Sentinel | SIEM and detection engineering |
| Azure Data Explorer | KQL query validation |
| Microsoft Purview | Information protection |

Technology availability depends on the authorised
lab environment and available licensing.

## 3. Validation Scope

- Identity and authentication policy evaluation.
- Endpoint security configuration and detection.
- Email protection configuration review.
- Azure resource security assessment.
- KQL detection and threat hunting logic.
- Security control effectiveness assessment.

## 4. Lab Architecture

```mermaid
flowchart TD
    A["Authorised Lab Environment"]
    A --> B["Test Identities and Devices"]
    A --> C["Test Cloud Resources"]
    A --> D["Synthetic Security Logs"]

    B --> E["Microsoft Security Controls"]
    C --> E
    D --> F["KQL Detection Testing"]

    E --> G["Security Validation"]
    F --> G
    G --> H["Sanitised Evidence"]
    H --> I["Portfolio Documentation"]

    style A fill:#0078D4,color:#ffffff
    style G fill:#663399,color:#ffffff
    style I fill:#166534,color:#ffffff
```

## 5. Lab Safety and Evidence -- Fictional identities for lab and demonstration purposes.

- Use fictional employee identities.
- Use synthetic data instead of customer information.
- Perform tests only on authorised systems.
- Avoid unnecessary cloud expenditure.
- Remove credentials and sensitive identifiers.
- Document actual and expected test results.
- Distinguish simulations from enforced controls.

## 6. Supporting Practical Project

My previous Microsoft Entra Identity Security
project provides supporting practical experience
with IAM, Conditional Access, PIM and SharePoint.

[Microsoft Entra Identity Security](https://github.com/NajibREZAI/microsoft-entra-identity-security)

## 7. Implementation Status

The enterprise architecture is a proposed target state.

Individual lab activities will be recorded as tested,
partially tested or deferred according to available
resources and supporting evidence. (Please see my other repositories for now) 
