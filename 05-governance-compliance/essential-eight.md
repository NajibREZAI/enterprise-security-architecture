# Essential Eight and ASD Essentials

**Organisation:** FinRetail Global Pty Ltd  
**Designed by:** Najib Rezai

![ASD](https://img.shields.io/badge/Framework-Essential_Eight-0078D4?style=for-the-badge)
![Security](https://img.shields.io/badge/Security-Control_Assurance-2E8B57?style=for-the-badge)

---

## 1. Business Objective

Strengthen FinRetail Global's cybersecurity posture
by aligning its proposed security architecture with
Australian Signals Directorate (ASD) guidance.

The initial assessment focuses on reducing phishing,
ransomware, credential compromise and unauthorised access.

## 2. Essential Eight Maturity Model

| Level | Description |
|---|---|
| Level 0 | Security weaknesses remain |
| Level 1 | Protection against basic adversary tradecraft |
| Level 2 | Protection against more capable adversaries |
| Level 3 | Protection against advanced adversary tradecraft |

**Proposed design target:** Maturity Level Two.

**Current maturity:** Not formally assessed.

All eight mitigation strategies must be assessed
before an overall maturity level can be claimed.

---

## 3. Essential Eight Control Mapping

| Mitigation Strategy | Current-State Gap | Proposed Solution |
|---|---|---|
| Application Control | Not documented | App Control for Business |
| Patch Applications | Patch management not documented | Intune and vulnerability management |
| Restrict Microsoft Office Macros | Macro restrictions not documented | Office policies and Intune |
| User Application Hardening | Hardening not documented | Security baselines and browser policies |
| Restrict Administrative Privileges | No PIM | Entra PIM, RBAC and separate admin accounts |
| Patch Operating Systems | Patch management not documented | Windows Update for Business and Azure Update Manager |
| Multifactor Authentication | Administrators only | Conditional Access and phishing-resistant MFA |
| Regular Backups | Daily backups; recovery assurance unknown | Protected backups and restoration testing |

The technologies contribute to the required security
outcomes but do not independently establish maturity.

---

## 4. Proposed Implementation and Evidence

| Strategy | Evidence Required |
|---|---|
| Application Control | Enforcement policies and blocked application tests |
| Patch Applications | Vulnerability reports and remediation records |
| Office Macros | Macro restriction configuration and test results |
| Application Hardening | Security baseline and configuration reports |
| Administrative Privileges | Role assignments, PIM records and access reviews |
| Operating System Patching | Patch compliance and remediation reports |
| MFA | Authentication policies and sign-in test results |
| Regular Backups | Backup reports and successful restoration tests |

## 5. ASD Essentials Transition

IMPORTANT TO KNOW FOR OUR PROJECT AND IMPLEMENTATION:
ASD introduced the Essentials series in October 2026,
evolving the Essential Eight into a broader,
outcome-based cybersecurity framework.

The proposed transition includes:

- Mapping existing controls to applicable domains.
- Assessing governance and security culture.
- Strengthening visibility and incident response.
- Reviewing identity and boundary services.
- Evaluating actual control effectiveness.
- Maintaining evidence of security outcomes.

Existing Essential Eight controls provide a foundation
but do not automatically establish ASD Essentials alignment.

---

## 6. Control Assurance Lifecycle

```mermaid
flowchart LR
    A["Assess Security Gaps"]
    A --> B["Design Controls"]
    B --> C["Implement Controls"]
    C --> D["Validate Effectiveness"]
    D --> E["Review Evidence"]
    E --> F["Continuous Improvement"]
    F --> A

    style A fill:#b45309,color:#ffffff
    style C fill:#0078D4,color:#ffffff
    style F fill:#166534,color:#ffffff
```

## 7. Assessment Status

The proposed architecture supports Essential Eight
and ASD Essentials alignment.

Formal maturity assessment and practical validation
remain outstanding at this STAGE !

## References

- [ASD Essential Eight Maturity Model](https://www.cyber.gov.au/publication/essential-eight-maturity-model)
- [Essential Eight Assessment Process Guide](https://www.cyber.gov.au/publication/essential-eight-assessment-process-guide)
- [Transitioning to ASD Essentials](https://www.cyber.gov.au/essentials/publication/transitioning-from-the-essential-eight)
