# Secure Azure Cloud Infrastructure for an SME

![Microsoft Azure](https://img.shields.io/badge/Cloud-Microsoft%20Azure-0078D4?logo=microsoftazure&logoColor=white)
![Linux](https://img.shields.io/badge/OS-Ubuntu-orange?logo=ubuntu&logoColor=white)
![Monitoring](https://img.shields.io/badge/Monitoring-Azure%20Monitor-blue)
![Infrastructure](https://img.shields.io/badge/Infrastructure-Cloud%20Engineering-success)

## 1. Project Overview

This project focuses on designing, deploying and managing a secure cloud infrastructure for a small and medium-sized enterprise (SME) using Microsoft Azure.

The infrastructure is designed to provide a reliable and manageable cloud environment for hosting business workloads while addressing important enterprise requirements such as network security, compute resources, identity and access management, data protection, backup and recovery, monitoring and centralised logging.

The project demonstrates practical knowledge of Azure infrastructure services and core cloud computing concepts through the implementation of a business-oriented cloud environment.

It also explores how cloud infrastructure can improve scalability, operational visibility, security and business continuity compared with traditional on-premises infrastructure.

## 2. Project Objectives

The main objective is to demonstrate the ability to design, deploy, configure, secure, monitor and maintain Azure infrastructure for an SME.

The specific objectives are to:

- Design and implement a logically segmented Azure network.
- Deploy and manage Azure Virtual Machines for business workloads.
- Configure Network Security Groups to control network traffic.
- Implement identity and access management using Microsoft Entra ID and Azure RBAC.
- Apply secure access practices and managed identities where appropriate.
- Configure Azure Blob Storage for business data.
- Implement Azure Backup and recovery procedures.
- Configure Azure Monitor and Azure Monitor Agent for infrastructure monitoring.
- Collect and analyse operational logs using Log Analytics and Kusto Query Language (KQL).
- Investigate infrastructure failures and troubleshoot common cloud issues.
- Explore infrastructure redundancy, availability and disaster recovery.
- Apply cost-management practices to cloud resource deployment.

## 3. Business Scenario

A growing SME requires a cloud infrastructure to support its business operations.

The organisation needs computing resources to host its workloads, secure network connectivity between infrastructure components, centralised storage for business documents, and mechanisms to protect its data against accidental deletion or system failure.

The organisation also needs visibility into infrastructure performance and system activity so that administrators can identify operational problems and respond to potential security or availability issues.

To address these requirements, Microsoft Azure is selected as the cloud platform for designing and implementing the infrastructure.

### Business Requirements

| Requirement | Proposed solution |
|---|---|
| Secure network connectivity | Azure Virtual Network and NSGs |
| Business computing resources | Azure Virtual Machines |
| Network segmentation | Azure subnets |
| Data storage | Azure Blob Storage |
| Identity and access control | Microsoft Entra ID and Azure RBAC |
| Workload authentication | Managed Identity |
| Data protection | Azure Backup |
| Recovery management | Recovery Services Vault |
| Infrastructure monitoring | Azure Monitor |
| Log collection | Azure Monitor Agent |
| Centralised log analysis | Log Analytics Workspace |
| Availability and resilience | Availability options and redundancy design |

## 4. Proposed Architecture

The architecture follows a segmented cloud infrastructure design. Network resources, compute resources, storage, identity management, monitoring and backup services work together to provide a secure and manageable environment.

### Architecture Diagram

![Azure SME Architecture](https://github.com/Adegbenga-111/secure-azure-sme-infrastructure/blob/main/Secure%20Azure%20Cloud%20Infrastructure%20Diagram.png)

*Figure 1: Proposed Azure SME Infrastructure Architecture.*

### Architecture Components

**Networking Layer**

The Azure Virtual Network provides the logical network foundation. Subnets divide the network into smaller segments, while Network Security Groups control inbound and outbound traffic.

**Compute Layer**

Azure Virtual Machines provide the computing resources required to host business workloads and applications.

**Storage Layer**

Azure Blob Storage provides scalable object storage for business documents and unstructured data.

**Identity and Security Layer**

Microsoft Entra ID, Azure RBAC and Managed Identities provide authentication and access control for users and Azure resources.

**Monitoring and Logging Layer**

Azure Monitor Agent collects monitoring data from Linux virtual machines. Log Analytics Workspace provides centralised storage and analysis of collected logs.

**Backup and Recovery Layer**

Azure Backup and Recovery Services Vault provide VM backup, retention management and recovery points to support data protection and business continuity.

## 5. Technology Stack

| Category | Azure services | Purpose |
|---|---|---|
| Networking | Virtual Network, Subnets, NSGs | Network architecture and traffic control |
| Compute | Azure Virtual Machines | Hosting business workloads |
| Identity | Microsoft Entra ID, Azure RBAC | Authentication and access management |
| Workload identity | Managed Identity | Secure resource-to-resource authentication |
| Storage | Azure Blob Storage | Business document storage |
| Backup | Azure Backup, Recovery Services Vault | Data protection and recovery |
| Monitoring | Azure Monitor, Azure Monitor Agent | Infrastructure monitoring |
| Logging | Log Analytics Workspace | Centralised log collection and analysis |
| Query language | KQL | Log investigation and troubleshooting |
| Infrastructure automation | ARM Templates / Bicep | Repeatable infrastructure deployment |

## 6. Network Design

The infrastructure uses an Azure Virtual Network to establish an isolated network environment for cloud resources.

### Proposed Network Configuration

| Resource | Name | Configuration |
|---|---|---|
| Resource Group | rg-az104-sme-lab | Project resource container |
| Virtual Network | vnet-sme-prod | 10.10.0.0/16 |
| Web Subnet | snet-web | 10.10.1.0/24 |
| Application Subnet | snet-app | 10.10.2.0/24 |
| Web NSG | nsg-web | Web traffic filtering |
| Application NSG | nsg-app | Application traffic filtering |

### Network Security Groups

Network Security Groups are used to define inbound and outbound security rules.

The rules determine which network traffic is permitted or denied based on source, destination, port, protocol and priority.

Examples of intended security controls include:

- Restricting SSH access to authorised source IP addresses.
- Allowing only required application traffic between network segments.
- Avoiding unnecessary exposure of internal resources to the internet.
- Applying the principle of least privilege to network access.

### Network Security Considerations

- Avoid exposing SSH directly to the internet wherever possible.
- Restrict administrative access to trusted IP addresses.
- Use separate subnets for different workload roles.
- Review effective security rules when troubleshooting connectivity.
- Remember that NSGs are stateful and that both subnet-level and NIC-level NSGs can affect traffic.

## 7. Compute Infrastructure

Azure Virtual Machines provide the compute resources for hosting the SME's business workloads.

### Virtual Machine Configuration

| Configuration | Value |
|---|---|
| VM Name | vm-sme-app01 |
| Operating System | Ubuntu Linux |
| VM Size | Selected eligible B-series SKU |
| Authentication | SSH public key |
| Network | vnet-sme-prod |
| Subnet | snet-app |
| Boot Diagnostics | Enabled |

The Linux virtual machine is configured to provide a platform for hosting and managing business applications.

### Configuration and Management

The following administrative tasks are included:

- Deploying an Ubuntu Linux virtual machine.
- Configuring SSH key authentication.
- Managing network access through NSGs.
- Installing and configuring required software.
- Monitoring VM performance and availability.
- Investigating system-level issues.
- Managing VM power states to control costs.

## 8. Identity and Access Management

Identity and access management are important components of the infrastructure security design.

Microsoft Entra ID provides identity management, while Azure Role-Based Access Control (RBAC) controls what authenticated users and identities can do within Azure resources.

### Security Implementation

- Apply the principle of least privilege.
- Assign roles according to administrative responsibilities.
- Use Reader access for users who only need to view resources.
- Use Contributor access where resource management is required.
- Use Managed Identities for supported resource-to-resource authentication.
- Avoid embedding passwords, access keys or credentials in scripts.

### Important RBAC Distinction

Azure management-plane roles and data-plane roles serve different purposes.

For example, the Reader role allows a user to view Azure resource configurations, but it does not automatically grant permission to read the contents of Blob Storage.

A role such as Storage Blob Data Reader is required for read access to blob data.

## 9. Storage Implementation

Azure Blob Storage is used to provide scalable object storage for business documents and unstructured data.

### Storage Configuration

| Setting | Configuration |
|---|---|
| Service | Azure Storage Account |
| Account Type | StorageV2 |
| Performance | Standard |
| Replication | LRS (unless a different option is selected) |
| Access Protocol | HTTPS |
| Anonymous Blob Access | Disabled |
| Container | business-documents |

### Storage Security

The storage environment is designed with the following security considerations:

- Disable anonymous public blob access.
- Require secure transfer over HTTPS.
- Apply appropriate Azure RBAC permissions.
- Use managed identities where supported.
- Consider network restrictions and private endpoints where appropriate.

## 10. Backup and Disaster Recovery

Data protection is a critical requirement for business continuity.

Azure Backup and Recovery Services Vault are used to protect supported virtual machine workloads and maintain recovery points.

### Backup Configuration

The backup implementation includes:

- Creating a Recovery Services Vault.
- Configuring a backup policy.
- Enabling backup for the virtual machine.
- Running an initial backup.
- Reviewing available recovery points.
- Examining restore options.
- Testing recovery where the lab budget permits.

### Recovery Objectives

The project explores two important business continuity concepts:

**Recovery Point Objective (RPO):** The maximum acceptable amount of data loss measured in time.

**Recovery Time Objective (RTO):** The target time within which a workload should be restored following an interruption.

The actual RPO and RTO depend on the configured backup frequency, recovery process and infrastructure design.

## 11. Monitoring and Logging

Azure Monitor provides the monitoring framework for collecting and analysing infrastructure performance and operational information.

### Azure Monitor Agent

Azure Monitor Agent (AMA) is deployed on the Linux virtual machine to collect monitoring data.

Data Collection Rules (DCRs) determine what information is collected and where the collected data is sent.

### Log Analytics Workspace

Log Analytics Workspace provides a central location for analysing collected logs using Kusto Query Language (KQL).

### Monitoring Activities

The project includes monitoring and investigation of:

- Virtual machine availability.
- CPU utilisation.
- Memory and system performance data where configured.
- Agent heartbeat.
- System logs.
- Resource activity.
- Operational errors.

### Sample KQL Queries

**1. Check recent VM heartbeat records**

```kusto
Heartbeat
| where TimeGenerated > ago(30m)
| project Computer, TimeGenerated, OSType
| order by TimeGenerated desc
```

**2. Identify the latest heartbeat for each computer**

```kusto
Heartbeat
| summarize LastSeen = max(TimeGenerated) by Computer
| order by LastSeen desc
```

**3. View recent heartbeat records**

```kusto
Heartbeat
| take 20
```

These queries help validate agent data collection and investigate VM reporting status. Results depend on the agent being connected and the relevant data being ingested into the workspace.

### Alerts

Azure Monitor alerts can be configured to identify abnormal resource conditions, such as high CPU utilisation or VM availability issues.

Action Groups can be used to define notification and response mechanisms.

## 12. Security Considerations

Security is incorporated into the infrastructure design rather than treated as a separate activity.

The project applies the following principles:

- Least-privilege access.
- Network segmentation.
- Restricted administrative access.
- Secure authentication.
- Protection of storage resources.
- Centralised monitoring and logging.
- Secure handling of credentials.
- Regular backup and recovery testing.
- Review of resource configurations and permissions.

## 13. Implementation and Validation

The project is implemented in stages to ensure that each infrastructure component is configured and validated before proceeding.

| Phase | Implementation activity | Validation |
|---|---|---|
| 1 | Create Resource Group | Confirm resource group deployment |
| 2 | Configure VNet and subnets | Verify address spaces and subnet configuration |
| 3 | Configure NSGs | Review inbound and outbound rules |
| 4 | Deploy Linux VM | Verify VM status and SSH connectivity |
| 5 | Configure storage | Test authorised storage access |
| 6 | Configure identity and RBAC | Validate assigned permissions |
| 7 | Configure Azure Monitor Agent | Verify agent connectivity and data collection |
| 8 | Configure Log Analytics | Execute KQL queries |
| 9 | Configure Azure Backup | Verify backup job and recovery points |
| 10 | Test recovery and troubleshoot | Document test results and findings |

## 14. Troubleshooting and Technical Challenges

This section documents problems encountered during implementation and how they were investigated and resolved.

Examples of scenarios to document include:

| Scenario | Investigation |
|---|---|
| SSH connection failure | Check NSG rules, VM status and SSH configuration |
| VM missing from monitoring data | Check AMA installation, DCR association and agent connectivity |
| KQL query returns no records | Verify the correct workspace, table and ingestion time |
| Storage access denied | Check RBAC assignments and data-plane permissions |
| Backup failure | Inspect backup job errors, vault configuration and VM eligibility |
| Application connectivity failure | Review subnet configuration, NSGs and service status |

Actual errors, diagnostic commands, screenshots and resolutions should be added as the project progresses.

## 15. Redundancy and High Availability

The project explores how Azure availability and redundancy options can improve infrastructure resilience.

Concepts considered include:

- Availability Zones.
- Availability Sets.
- Storage redundancy options such as LRS, ZRS and GRS.
- Workload replication.
- Backup and recovery.
- Service health monitoring.

A single virtual machine does not provide compute high availability. Multiple instances, suitable traffic distribution and application-level resilience are required for a highly available deployment.

Where the initial lab uses a single VM, multi-instance and zone-based resilience will be documented as an extended architecture or future improvement unless actually deployed and tested.

## 16. Cost Management

Cloud resources are billed according to their configuration, consumption and pricing model.

The project uses a cost-conscious deployment approach to manage Azure trial credits and avoid unnecessary expenditure.

Cost-management practices include:

- Selecting appropriately sized virtual machines.
- Deallocating VMs when they are not required.
- Monitoring storage and backup consumption.
- Avoiding unnecessary log ingestion.
- Reviewing resource usage and estimated costs.
- Removing temporary resources after testing.
- Using Azure Cost Management to review spending.

Note that deallocating a VM does not necessarily stop charges for attached disks, storage, reserved resources or other associated services.

## 17. Lessons Learned

This section will be updated as the project progresses.

Key learning areas include:

- Designing segmented cloud networks.
- Understanding Azure networking and NSG behaviour.
- Deploying and administering Linux virtual machines.
- Understanding Azure management-plane and data-plane permissions.
- Configuring monitoring agents and data collection rules.
- Writing KQL queries for log analysis.
- Configuring backup policies and recovery points.
- Troubleshooting cloud infrastructure.
- Understanding availability, redundancy and disaster recovery.
- Managing cloud resources with cost awareness.

## 18. Future Improvements

Potential enhancements to the infrastructure include:

- Deploying multiple virtual machines across Availability Zones.
- Implementing Azure Application Gateway with Web Application Firewall.
- Configuring Private Endpoints for supported services.
- Implementing Azure Bastion for secure VM administration.
- Automating deployments using Bicep or ARM templates.
- Integrating Microsoft Defender for Cloud.
- Implementing more advanced disaster recovery using Azure Site Recovery.
- Creating automated monitoring and incident response workflows.

These improvements will be evaluated based on business requirements, regional availability and cost.

## 19. Project Evidence

Screenshots and supporting evidence will be maintained in the repository.

Suggested evidence:

| Evidence | Suggested file |
|---|---|
| Azure Resource Group | https://github.com/Adegbenga-111/secure-azure-sme-infrastructure/blob/main/RG.png |
| Virtual Network and subnets | https://github.com/Adegbenga-111/secure-azure-sme-infrastructure/blob/main/vnet.png |
| Network Security Groups | https://github.com/Adegbenga-111/secure-azure-sme-infrastructure/blob/main/nsg.png |
| Linux VM | https://github.com/Adegbenga-111/secure-azure-sme-infrastructure/blob/main/vm.png |
| Storage Account | https://github.com/Adegbenga-111/secure-azure-sme-infrastructure/blob/main/storage%20account.png |
| Azure Monitor Agent | https://github.com/Adegbenga-111/secure-azure-sme-infrastructure/blob/main/montoring%20agent.png |
| Log Analytics  | https://github.com/Adegbenga-111/secure-azure-sme-infrastructure/blob/main/LAW.png |
| Backup configuration | https://github.com/Adegbenga-111/secure-azure-sme-infrastructure/blob/main/Backup.png |
| Recovery points | https://github.com/Adegbenga-111/secure-azure-sme-infrastructure/blob/main/R-vault.png |

## 20. Repository Structure

```text
secure-azure-sme-infrastructure/
│
├── README.md
│
├── architecture/
│   ├── architecture-diagram.png
│   └── network-topology.png
│
├── documentation/
│   ├── project-objective.md
│   ├── network-design.md
│   ├── compute-configuration.md
│   ├── identity-and-access-management.md
│   ├── storage-implementation.md
│   ├── security-implementation.md
│   ├── monitoring-and-logging.md
│   ├── backup-and-disaster-recovery.md
│   ├── redundancy-and-availability.md
│   ├── troubleshooting.md
│   └── lessons-learned.md
│
├── screenshots/
│
├── templates/
│
└── scripts/
```

## 21. Conclusion

This project demonstrates the design and implementation of a secure Azure cloud infrastructure for a small and medium-sized enterprise.

By combining networking, compute, identity management, storage, backup, monitoring and logging, the project explores the practical responsibilities involved in administering and maintaining cloud infrastructure.

It also provides hands-on experience with Azure services, cloud security principles, infrastructure troubleshooting and operational management.

The project will continue to evolve as additional resilience, automation and security capabilities are implemented and validated.

---

**Author:** Gbenga Ayomide Adelaja  
**Cloud Platform:** Microsoft Azure  
**Project Category:** Cloud Infrastructure / Azure Administration  
**Status:** In Progress

**GitHub:** https://github.com/Adegbenga-111
