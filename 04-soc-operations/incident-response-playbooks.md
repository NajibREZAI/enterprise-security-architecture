# Enterprise Incident Response Playbooks

**Organisation:** FinRetail Global Pty Ltd  
**Developed by:** Najib Rezai

---

## 1. Objective

Establish structured incident response procedures
to minimise cybersecurity damage, protect business
information and restore normal operations.

These playbooks address phishing, ransomware
and Azure storage exposure.

---

## Playbook IR-001 — Phishing and Account Compromise

**Priority:** High

**Technologies:** Entra ID, Defender for Office 365,
Defender XDR and Microsoft Sentinel.

| Stage | Response Action |
|---|---|
| Detection | Review phishing alerts or employee reports |
| Investigation | Examine email, sign-ins and mailbox rules |
| Containment | Restrict compromised access and revoke sessions |
| Eradication | Remove malicious rules, reset credentials and remediate messages |
| Recovery | Restore approved account access and monitor activity |
| Review | Document financial exposure and control improvements |

### Proposed Automation

- Enrich incident with affected user information.
- Notify the SOC analyst.
- Create an incident investigation task.
- Request approval for account containment.

---
## Playbook IR-002 — Ransomware

**Priority:** Critical

**Technologies:** Defender for Endpoint, Defender XDR,
Sentinel and approved backup services.

| Stage | Response Action |
|---|---|
| Detection | Review endpoint alerts and suspicious file activity |
| Investigation | Examine process activity and affected systems |
| Containment | Isolate affected devices and restrict malicious communication |
| Eradication | Remove malicious files and remediate identified weaknesses |
| Recovery | Restore verified clean backups |
| Review | Assess business impact and recovery performance |

### Proposed Automation

- Identify affected endpoints.
- Enrich incident with device information.
- Notify the Security Manager.
- Request approval for endpoint isolation.

---

## Playbook IR-003 — Azure Storage Data Exposure

**Priority:** Critical when sensitive data exposure is confirmed.

**Technologies:** Defender for Cloud, Azure Policy,
Azure Monitor and Microsoft Sentinel.

| Stage | Response Action |
|---|---|
| Detection | Identify insecure storage configurations |
| Investigation | Review configuration, activity and access logs |
| Containment | Restrict unauthorised public access |
| Eradication | Correct insecure permissions and configurations |
| Recovery | Restore approved application access |
| Review | Assess affected records and strengthen preventive policies |

### Proposed Automation

- Retrieve affected resource information.
- Identify the resource owner.
- Create a high-priority investigation task.
- Request approval for configuration remediation.

Potential data breaches must be escalated to the
Compliance Officer for regulatory assessment.

---

## 2. SOAR Response Architecture

```mermaid
flowchart TD

    A["Security Incident"]
    A --> B["Sentinel Automation Rule"]
    B --> C["Logic Apps Playbook"]
    C --> D["Incident Enrichment"]
    D --> E["Notify SOC Analyst"]
    E --> F{"Containment Required?"}

    F -->|No| G["Continue Investigation"]
    F -->|Yes| H["Authorised Approval"]

    H --> I["Approved Containment"]
    I --> J["Validate Response Outcome"]
    G --> J

    J --> K["Incident Documentation"]

    style A fill:#b91c1c,color:#ffffff
    style C fill:#0078D4,color:#ffffff
    style H fill:#b45309,color:#ffffff
    style K fill:#166534,color:#ffffff
```

---

## 3. Incident Evidence Requirements

Each incident record should include:

- Incident ID and severity.
- Detection time and investigation timeline in UTC.
- Affected users, devices and resources.
- Relevant alerts, logs and indicators.
- Containment and remediation actions.
- Business impact and recovery status.
- Analyst findings and recommendations.

Evidence must be securely preserved and sanitised
before publication.


## 4. Incident Escalation

| Incident Type | Escalation |
|---|---|
| Account compromise | Identity Administrator and Security Manager |
| Ransomware | Security Manager and Infrastructure Team |
| Cloud data exposure | Cloud Engineer and Compliance Officer |
| Potential privacy breach | Compliance Officer and Management |
| Critical business disruption | Executive Management |

## 5. Automation Safety

High-impact actions require authorised approval,
least-privilege permissions and audit logging.

Emergency accounts and critical production
systems require special handling.

## 6. Implementation Status

These playbooks represent proposed incident
response procedures and automation workflows.

Logic Apps deployment and practical response
validation will be documented separately.



