# Enterprise Cybersecurity Budget Allocation

**Organisation:** FinRetail Global Pty Ltd  
**Prepared by:** Najib Rezai  
**Approved Budget:** AUD $250,000

![Budget](https://img.shields.io/badge/Budget-AUD_250K-2E8B57?style=for-the-badge)
![Strategy](https://img.shields.io/badge/Security-Risk_Based_Investment-0078D4?style=for-the-badge)

---

## 1. Business Justification

FinRetail Global has experienced significant cybersecurity
incidents involving phishing, ransomware and cloud data exposure.

| Previous Incident | Business Impact |
|---|---|
| Phishing and mailbox compromise | AUD $75,000 |
| Ransomware | AUD $250,000 |
| Cloud data exposure | 120,000 records exposed |
| Combined known financial impact | AUD $325,000 |

The approved AUD $250,000 budget will support a risk-driven
security transformation focused on prevention, detection,
response and business resilience.

## 2. Proposed Budget Allocation

| Security Domain | Allocation | Percentage |
|---|---:|---:|
| Identity and Access Security | $25,000 | 10% |
| Endpoint and Email Security | $40,000 | 16% |
| Cloud and Network Security | $45,000 | 18% |
| SOC, SIEM and SOAR | $55,000 | 22% |
| Data Protection and Recovery | $25,000 | 10% |
| Implementation and Training | $25,000 | 10% |
| Compliance and Assessments | $15,000 | 6% |
| Contingency Reserve | $20,000 | 8% |
| **Total** | **$250,000** | **100%** |

```mermaid
pie showData
    title Proposed Cybersecurity Budget
    "Identity Security" : 25000
    "Endpoint and Email" : 40000
    "Cloud and Network" : 45000
    "SOC and SIEM" : 55000
    "Data Protection" : 25000
    "Implementation and Training" : 25000
    "Compliance" : 15000
    "Contingency" : 20000
```

## 3. Initial and Operational Costs

| Security Domain | Initial Deployment | Year 1 Operations | Total |
|---|---:|---:|---:|
| Identity Security | $20,000 | $5,000 | $25,000 |
| Endpoint and Email | $25,000 | $15,000 | $40,000 |
| Cloud and Network | $15,000 | $30,000 | $45,000 |
| SOC and SIEM | $15,000 | $40,000 | $55,000 |
| Data Protection | $10,000 | $15,000 | $25,000 |
| Implementation and Training | $25,000 | $0 | $25,000 |
| Compliance | $15,000 | $0 | $15,000 |
| **Subtotal** | **$125,000** | **$105,000** | **$230,000** |

**Contingency:** $20,000  
**Total proposed expenditure:** $250,000  
**Unallocated budget:** $0

Initial costs cover domain-specific deployment activities.
The shared implementation allocation covers cross-domain
coordination, documentation and employee training.

## 4. Investment Justification

| Investment | Business Risk Addressed |
|---|---|
| Entra ID, MFA and PIM | Credential theft and excessive privileges |
| Defender for Endpoint | Ransomware and endpoint compromise |
| Defender for Office 365 | Phishing and mailbox compromise |
| Azure Policy and Defender for Cloud | Cloud misconfiguration |
| Azure Firewall and Private Endpoints | Unauthorised network access |
| Microsoft Sentinel | Delayed threat detection |
| Microsoft Purview | Sensitive information disclosure |
| Protected Backups | Operational disruption and data loss |

## 5. Microsoft Licensing Strategy

FinRetail Global already maintains Microsoft 365 E5 licensing.

Existing entitlements should be assessed before additional
security subscriptions are purchased.

| Technology | Proposed Cost Approach |
|---|---|
| Entra ID P2 | Utilise existing eligible licensing |
| Defender for Endpoint | Utilise eligible user licences |
| Defender for Office 365 | Utilise existing eligible licensing |
| Microsoft Intune | Utilise included capabilities |
| Microsoft Purview | Confirm workload-specific entitlements |
| Server Protection | Assess separate licensing |
| Defender for Cloud | Budget for selected paid plans |
| Microsoft Sentinel | Estimate ingestion and retention costs |
| Azure Network Services | Estimate resource consumption |
| Azure Backup | Estimate protected workloads and storage |

## 6. Sentinel Cost Management

Sentinel operating costs depend on data ingestion,
retention, pricing tiers and automation usage.

| Daily Log Volume | Annual Log Volume |
|---|---:|
| 5 GB | 1,825 GB |
| 10 GB | 3,650 GB |
| 20 GB | 7,300 GB |

Actual chargeable volumes depend on eligible licensing
benefits, selected data sources and pricing arrangements.

A pilot deployment will establish realistic consumption
before organisation-wide rollout.

## 7. Financial Governance

- Review actual expenditure monthly.
- Configure Azure Cost Management budgets and alerts.
- Avoid unnecessary duplicate log ingestion.
- Prioritise existing Microsoft 365 capabilities.
- Require management approval for additional expenditure.
- Maintain an 8% contingency reserve.
- Reforecast recurring costs before annual renewal.

## 8. Budget Assumptions

- Figures represent proposed planning allocations.
- Existing employee salaries and E5 subscriptions are excluded.
- Additional services and external implementation support are included.
- The budget covers the first 12 months of improvements.
- GST treatment must be confirmed before procurement.
- Vendor quotations and actual Azure usage remain outstanding.
- Ongoing costs beyond Year 1 require separate approval.

## References

- [Microsoft Enterprise Security Plans](https://www.microsoft.com/en-au/security/pricing/enterprise-plans)
- [Azure Pricing Calculator](https://azure.microsoft.com/en-au/pricing/calculator/)
- [Microsoft Sentinel Cost Planning](https://learn.microsoft.com/en-us/azure/sentinel/billing)
