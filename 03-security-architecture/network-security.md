# Enterprise Network Security Architecture

**Organisation:** FinRetail Global Pty Ltd  
**Designed by:** Najib Rezai

![Azure](https://img.shields.io/badge/Network-Azure-0078D4?style=for-the-badge)
![Firewall](https://img.shields.io/badge/Security-Firewall-663399?style=for-the-badge)
![Zero Trust](https://img.shields.io/badge/Architecture-Zero_Trust-202020?style=for-the-badge)

---

## 1. Business Requirement

FinRetail Global requires secure connectivity
between its corporate offices, Azure workloads,
employees and customer-facing applications.

The proposed network architecture aims to prevent
unauthorised access, restrict lateral movement
and protect sensitive financial systems.

## 2. Network Design Objectives

- Establish network segmentation.
- Protect public-facing applications.
- Restrict direct internet access to sensitive resources.
- Enable secure corporate office connectivity.
- Protect administrative access.
- Monitor suspicious network activity.
- Limit the impact of compromised systems.

---

## 3. Proposed Hub-and-Spoke Architecture

```mermaid
flowchart TD

    INTERNET["Internet Customers"]
    OFFICES["Melbourne / Sydney / Brisbane / Colombo"]

    INTERNET --> WAF["Application Gateway with WAF"]

    subgraph HUB["Hub Virtual Network"]
        VPN["VPN Gateway"]
        FW["Azure Firewall"]
        BASTION["Azure Bastion"]
        DNS["Private DNS Services"]

        VPN --> FW
    end

    OFFICES --> VPN

    subgraph PROD["Production Spoke"]
        WEB["Customer Web Portal"]
        API["Mobile Banking API"]
        PE["Private Endpoint Subnet"]
        NSG1["Network Security Controls"]

        WEB --> API
        API --> PE
    end

    subgraph INTERNAL["Internal Spoke"]
        HR["Internal HR System"]
        NSG2["Network Security Controls"]
    end

    subgraph DEV["Development Spoke"]
        TEST["Development and Test Resources"]
    end

    WAF --> WEB
    WAF --> API

    FW <-->|"Controlled Routing"| PROD
    FW <-->|"Controlled Routing"| INTERNAL
    FW <-->|"Controlled Routing"| DEV

    BASTION -. Approved VM Administration .-> PROD

    PE --> SQL["Azure SQL Database"]
    PE --> STORAGE["Azure Storage"]
    PE --> KV["Azure Key Vault"]

    DNS -. Private Name Resolution .-> PE

    FW -. Security Logs .-> S["Microsoft Sentinel"]
    WAF -. Security Logs .-> S

    style FW fill:#663399,color:#ffffff
    style WAF fill:#0078D4,color:#ffffff
    style PE fill:#166534,color:#ffffff
    style S fill:#153b68,color:#ffffff
```

This is a proposed logical topology. Workload hosting,
routing and private endpoint placement will require
detailed implementation planning.

---

## 4. Proposed Network Segmentation

| Network | Example Address Range | Purpose |
|---|---|---|
| Hub VNet | 10.0.0.0/16 | Shared network and security services |
| Production VNet | 10.1.0.0/16 | Customer-facing applications |
| Internal VNet | 10.2.0.0/16 | Internal business applications |
| Development VNet | 10.3.0.0/16 | Development and testing |

Address ranges are illustrative and must be checked
against existing corporate networks before deployment.

## 5. Proposed Production Subnets

| Subnet | Example Address Range |
|---|---|
| Application Gateway Subnet | 10.1.0.0/24 |
| Web Application Subnet | 10.1.1.0/24 |
| API Application Subnet | 10.1.2.0/24 |
| Private Endpoint Subnet | 10.1.3.0/24 |

Subnet design will be adapted to the selected
Azure workload hosting services.

## 6. Network Security Controls

| Technology | Security Purpose |
|---|---|
| Azure Firewall | Centralised network traffic inspection |
| Network Security Groups | Restrict subnet and interface traffic |
| Web Application Firewall | Protect web applications against common attacks |
| Private Endpoints | Private connectivity to Azure PaaS resources |
| VPN Gateway | Encrypted corporate office connectivity |
| Azure Bastion | Secure administrative access to virtual machines |
| User-Defined Routes | Control workload traffic paths |
| Private DNS | Resolve private resource addresses |
| Azure DDoS Protection | Additional protection for eligible public resources |

Paid services will be evaluated against business
risk, infrastructure requirements and available budget.

---

## 7. Proposed Network Access Matrix

| Source | Destination | Access |
|---|---|---|
| Internet customers | Application Gateway / WAF | HTTPS allowed |
| Internet | Sensitive databases and storage | Denied |
| Application Gateway | Approved application backends | Required application traffic |
| Web application | Banking API | Approved HTTPS traffic |
| Banking API | Azure SQL private endpoint | Required database traffic |
| Approved application | Azure Storage private endpoint | HTTPS with authorisation |
| Corporate offices | Approved internal resources | Controlled VPN access |
| Authorised administrators | VM administration | Via Azure Bastion |
| Development environment | Production environment | Denied by default |
| Unauthorised networks | Internal resources | Denied |

The matrix defines intended access requirements.
Actual firewall rules must reflect approved
application dependencies.

## 8. Secure Remote Working

- Require strong employee authentication.
- Apply Conditional Access policies.
- Validate device compliance.
- Restrict administrative network access.
- Protect business applications on personal devices.
- Provide approved remote connectivity where required.
- Monitor authentication and access activity.

## 9. Network Monitoring

| Monitoring Source | Security Purpose |
|---|---|
| Azure Firewall Logs | Suspicious and denied network traffic |
| WAF Logs | Web application attack detection |
| Virtual Network Flow Logs | Network traffic visibility |
| Azure Activity Log | Network configuration changes |
| VPN Gateway Logs | Connectivity monitoring |
| Defender for Cloud | Cloud network security recommendations |
| Microsoft Sentinel | Centralised security investigation |

## 10. Proposed Validation Tests

| Validation Test | Expected Result |
|---|---|
| Public HTTPS access to customer portal | Allowed through WAF |
| Direct public database access | Denied |
| Approved private endpoint connection | Successful |
| Unauthorised inter-spoke communication | Denied |
| Direct internet RDP or SSH access to VMs | Denied |
| Approved Bastion administration | Successful |
| Suspicious web request | Detected or blocked by WAF |
| Network security logging | Relevant telemetry available |

These are planned security validation activities.

---

## 11. Expected Security Outcomes

- Reduced network attack surface.
- Improved workload isolation.
- Reduced unauthorised lateral movement.
- Stronger web application protection.
- Secure access to sensitive cloud resources.
- Improved network threat detection.

## 12. Risk Alignment

| Risk ID | Addressed Risk |
|---|---|
| R-02 | Ransomware and lateral movement |
| R-03 | Public cloud data exposure |
| R-07 | Unmanaged device access |
| R-08 | Cloud workload compromise |
| R-12 | Unauthorised network access |

[Enterprise Risk Register](../02-risk-assessment/risk-register.md)

---

## References

- [Azure Hub-and-Spoke Network Topology](https://learn.microsoft.com/en-us/azure/networking/design-guide/hub-spoke)
- [Azure Firewall and Application Gateway Architecture](https://learn.microsoft.com/en-us/azure/architecture/example-scenario/gateway/firewall-application-gateway)
- [Azure Zero Trust Network Segmentation](https://learn.microsoft.com/en-us/security/zero-trust/azure-networking-segmentation)
