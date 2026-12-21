# Secure-Azure-SME-Infrastructure
## Project Objective
The objective of this project is to design, deploy and manage a secure cloud infrastructure for a small and medium-sized enterprise (SME) using Microsoft Azure.

The project aims to demonstrate practical knowledge of Azure services and core cloud computing concepts through the implementation of a business-oriented infrastructure that incorporates network architecture, compute resources, redundancy, backup and disaster recovery, monitoring, centralised logging and security.

The infrastructure will be designed to address essential enterprise requirements, including service availability, data protection, operational visibility, network security and infrastructure management.

Through this project, I aim to demonstrate my ability to plan, deploy, configure, secure, monitor and maintain Azure resources while applying cloud computing principles and industry-relevant infrastructure management practices.

## Architecture Diagram 

## 🛠 Tech Stack

- **Networking – Azure Virtual Network (VNet), Subnets and Network Security Groups (NSGs)**

  Azure Virtual Network provides the logical network foundation for the cloud infrastructure, allowing Azure resources to communicate securely. Subnets divide the virtual network into smaller network segments for better organisation and isolation. Network Security Groups (NSGs) contain inbound and outbound security rules that allow or deny network traffic based on defined conditions.

- **Compute – Azure Virtual Machines**

  Azure Virtual Machines provide the computing resources required to host business workloads and applications. They offer control over the operating system, compute capacity, networking and system configuration.

- **Backup and Recovery – Recovery Services Vault and Azure Backup**

  Recovery Services Vault and Azure Backup provide data protection for virtual machines. They enable scheduled backups, retention management and recovery points that can be used to restore workloads following accidental deletion, system failure or data loss.

- **Monitoring – Azure Monitor Agent (AMA) for Linux**

  Azure Monitor Agent collects monitoring data from Linux virtual machines, including performance and operational information. It works with Data Collection Rules (DCRs) to determine what data is collected and where it is sent.

- **Diagnostics and Logging – Log Analytics Workspace**

  Log Analytics Workspace provides a central location for collecting, storing and analysing monitoring logs. It supports Kusto Query Language (KQL), which can be used to investigate system activity, monitor resource health and troubleshoot infrastructure issues.

- **Storage – Azure Blob Storage**

  Azure Blob Storage provides scalable object storage for unstructured data such as business documents, files, backups and application data. Storage access can be controlled through Azure RBAC, managed identities, network restrictions and other security mechanisms.
