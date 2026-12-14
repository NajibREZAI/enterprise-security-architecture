# Backup Security and Disaster Recovery

**Organisation:** FinRetail Global Pty Ltd  
**Designed by:** Najib Rezai

![Azure Backup](https://img.shields.io/badge/Azure-Backup-0078D4?style=for-the-badge)
![BCDR](https://img.shields.io/badge/Security-BCDR-663399?style=for-the-badge)
![Resilience](https://img.shields.io/badge/Security-Cyber_Resilience-2E8B57?style=for-the-badge)

---

## 1. Business Requirement

FinRetail Global experienced a ransomware incident
affecting 35 employee laptops and one file server.

The incident resulted in four days of recovery
and an estimated AUD $250,000 business impact.

The proposed architecture improves backup security,
disaster recovery and business continuity to reduce
the impact of future cybersecurity incidents.

## 2. Security Objectives

- Protect critical business data from destruction.
- Prevent unauthorised backup deletion.
- Reduce ransomware recovery time.
- Maintain recoverable copies of essential information.
- Establish measurable recovery objectives.
- Regularly validate restoration capabilities.

---

## 3. Proposed Backup Architecture

```mermaid
flowchart TD

    A["Production Systems"]

    A --> B["Azure Virtual Machines"]
    A --> C["Azure SQL Database"]
    A --> D["File and Storage Services"]
    A --> E["On-Premises Infrastructure"]

    B --> F["Supported Azure Backup Services"]
    C --> G["Database Native Backup and PITR"]
    D --> F
    E --> H["Approved On-Premises Backup Solution"]

    F --> I["Protected Backup Vaults"]
    H --> J["Isolated or Immutable Backup Copies"]

    I --> K["Backup Security Controls"]
    K --> L["Immutability / Soft Delete"]
    K --> M["Restricted RBAC / Resource Guard"]

    L --> N["Isolated Recovery Environment"]
    M --> N
    J --> N
    G --> N

    N --> O["Integrity and Security Validation"]
    O --> P["Controlled Service Restoration"]

    style A fill:#0078D4,color:#ffffff
    style I fill:#663399,color:#ffffff
    style N fill:#b45309,color:#ffffff
    style P fill:#166534,color:#ffffff
```

Backup mechanisms are selected according to workload
type, service compatibility and recovery requirements.

---

## 4. Proposed Backup Strategy

The design follows the 3-2-1-1-0 backup principle.

| Principle | Requirement |
|---|---|
| 3 | Maintain three copies of critical information, including production |
| 2 | Use two distinct storage media or technologies |
| 1 | Maintain one off-site backup copy |
| 1 | Maintain one immutable, offline or isolated backup copy |
| 0 | Target zero errors in verified recovery testing |

Backup coverage must be assessed for Azure resources,
on-premises systems and Microsoft 365 information.

## 5. Backup Security Controls

| Security Control | Purpose |
|---|---|
| Immutable Backups | Prevent premature deletion or modification |
| Soft Delete | Recover supported deleted backup items |
| Multi-User Authorisation | Protect critical backup administration operations |
| Separate Backup Permissions | Reduce impact of compromised administrators |
| Encryption | Protect backup confidentiality |
| Backup Monitoring | Identify failed or interrupted backups |
| Geographic Redundancy | Support recovery from regional disruption |
| Restoration Testing | Verify that backup data is recoverable |

Backup immutability will be assessed before enabling
irreversible production settings.

---

## 6. Recovery Objectives

RPO defines the maximum acceptable data loss.

RTO defines the targeted maximum restoration time.

| Critical System | Proposed RPO | Proposed RTO |
|---|---|---|
| Mobile Banking API and transaction data | 15 minutes | 2 hours |
| Azure SQL Database | 15 minutes | 2 hours |
| Customer Web Portal | 1 hour | 4 hours |
| Active Directory | 4 hours | 4 hours |
| File and Storage Services | 4 hours | 8 hours |
| Internal HR System | 24 hours | 24 hours |

These objectives require business approval,
dependency assessment and successful testing.

Backup schedules, database recovery features and
replication must support the approved objectives.

## 7. Disaster Recovery Strategy

| Recovery Requirement | Proposed Solution |
|---|---|
| Azure workload recovery | Azure Backup and compatible recovery services |
| Database recovery | Point-in-time restore and approved replication |
| Regional disruption | Cross-region recovery where supported |
| Virtual machine failover | Azure Site Recovery where appropriate |
| Active Directory recovery | Supported system-state and forest recovery procedures |
| Microsoft 365 recovery | Assess native recovery and dedicated backup options |
| Application restoration | Version-controlled infrastructure and deployment configurations |

Replication supports availability but does not
replace independent, recoverable backups.

---

## 8. Ransomware Recovery Workflow

```mermaid
flowchart TD

    A["Ransomware Incident Detected"]
    A --> B["Activate Incident Response"]
    B --> C["Isolate Affected Systems"]
    C --> D["Preserve Evidence and Determine Scope"]
    D --> E["Identify Clean Recovery Points"]
    E --> F["Restore into Isolated Environment"]
    F --> G{"Integrity and Security Validated?"}

    G -->|No| H["Investigate and Select Safe Recovery Point"]
    H --> F

    G -->|Yes| I["Approve Controlled Restoration"]
    I --> J["Monitor Recovered Systems"]
    J --> K["Post-Incident Review"]

    style A fill:#b91c1c,color:#ffffff
    style C fill:#b45309,color:#ffffff
    style F fill:#0078D4,color:#ffffff
    style I fill:#166534,color:#ffffff
    style K fill:#166534,color:#ffffff
```

Recovery must avoid restoring compromised data
or reconnecting infected systems prematurely.

---

## 9. Proposed Recovery Testing

| Test | Expected Outcome |
|---|---|
| File restoration | Selected files restored successfully |
| Database recovery | Approved recovery point restored |
| Virtual machine restoration | Workload restored in isolation |
| Backup deletion attempt | Restricted by configured security controls |
| Backup failure simulation | Monitoring alert generated |
| Disaster recovery exercise | Recovery procedure validated |
| RPO and RTO assessment | Actual recovery performance recorded |

## 10. Proposed Performance Indicators

| Metric | Design Target |
|---|---|
| Critical workload backup coverage | 100% |
| Backup job success rate | At least 99% monthly |
| Critical backup immutability | Enabled where supported |
| Restoration testing | Quarterly |
| Disaster recovery exercise | Annually |
| Recovery objective compliance | Measure against approved RPO and RTO |

## 11. Risk Alignment

| Risk ID | Addressed Risk |
|---|---|
| R-02 | Ransomware |
| R-06 | Sensitive customer data compromise |
| R-08 | Cloud workload compromise |
| R-10 | Inadequate recovery readiness |

[Enterprise Risk Register](../02-risk-assessment/risk-register.md)

## References

- [Azure Backup Security](https://learn.microsoft.com/en-us/azure/backup/secure-backup)
- [Ransomware-Resilient Backup Architecture](https://learn.microsoft.com/en-us/azure/architecture/security/ransomware-resilient-backup-architecture/)

