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

