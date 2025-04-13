The built-in capabilities are organized in six functional areas: **Operations**, **Applications**, **Storage**, **Networking**, **Compute**, and **Identity**

# Operations

## Sentinel

Sentinel is a scalable, cloud-native, security information, and event management (SIEM) and security orchestration, automation, and response (SOAR) solution. Provides intelligent security analytics and threat intelligence across the enterprise. Microsoft Sentinel provides a single solution for attack detection, threat visibility - which are features of a SIEM and  proactive hunting, and threat response - features of SOAR.

Sentinel sits on top of Log Analytics Workspace, which collates data from many resources like Network, Entra, Azure, Security Logs, SaaS, On Premise Data etc. Based on all these data, Sentinel adds ML on top of that to make some meaningful dashboard and action on the data 

## Microsoft Defender for Cloud

helps to prevent, detect, and respond to threats with increased visibility into and control over the security of your Azure resources. Microsoft Defender for Cloud provides integrated security monitoring and policy management across all user's Azure subscriptions. Microsoft Defender for Cloud helps detect threats that might otherwise go unnoticed, and works with a broad ecosystem of security solutions. Provides with a single dashboard that surfaces alerts and recommendations that can be acted upon immediately

| Feature/Aspect            | Microsoft Sentinel                                           | Microsoft Defender for Cloud                                      |
|---------------------------|--------------------------------------------------------------|-------------------------------------------------------------------|
| **Description**           | A cloud-native SIEM (Security Information and Event Management) and SOAR (Security Orchestration Automated Response) solution. | A cloud security posture management (CSPM) and workload protection platform (CWPP). |
| **Primary Function**      | Collects, detects, investigates, and responds to security threats across the enterprise. | Provides security management and threat protection across Azure, hybrid, and multi-cloud environments. |
| **Pricing**               | Pay-as-you-go model based on data ingested and analyzed. | Pay-as-you-go model with different pricing tiers based on the level of protection and services used. |
| **Examples**              | - Detecting and responding to potential insider threats. <br> - Investigating and mitigating a ransomware attack. | - Assessing and improving the security posture of Azure resources. <br> - Protecting virtual machines from malware and vulnerabilities. |
| **When to Use**           | - When you need a comprehensive SIEM solution for threat detection and response. <br> - When you require advanced threat hunting and investigation capabilities. | - When you need to continuously assess and improve the security posture of your cloud resources. <br> - When you require integrated threat protection for your workloads. |
| **Integration**           | Integrates with various data sources including Azure, AWS, on-premises, and third-party solutions. | Primarily focused on Azure resources but also supports hybrid and multi-cloud environments. |
| **Key Features**          | - Advanced threat detection with AI and machine learning. <br> - Automated response and orchestration. <br> - Customizable dashboards and reports. | - Continuous security assessment and recommendations. <br> - Integrated threat protection for workloads. <br> - Compliance management and reporting. |

## Azure Resource Manager 

Enables to work with the resources in your solution as a group. You can deploy, update, or delete all the resources for your solution in a single, coordinated operation. Resource Manager provides security, auditing, and tagging features to help you manage your resources after deployment. There are templates that can be created which can run in any environment. Standard security control settings and can be integrated into standardized template-based deployments. Templates reduce the risk of security configuration errors

## Application Insights

It is a flexible Application Performance Management (APM) service designed for web developers. It enables you to monitor your live web applications and automatically detect performance issues. It helps to diagnose problems and gain insights into user interactions. Application Insights generates insightful charts and tables that reveal peak user activity times, app responsiveness, and the performance of any external services it relies on. Also send alerts via emails based on SLOs 

## Azure Advisor

Personalized cloud consultant that helps you to optimize your Azure deployments. It analyzes your resource configuration and usage data. It then recommends solutions to help improve the [Performance](https://learn.microsoft.com/en-us/azure/advisor/advisor-performance-recommendations), [security](https://learn.microsoft.com/en-us/azure/advisor/advisor-security-recommendations), and [reliability](https://learn.microsoft.com/en-us/azure/advisor/advisor-high-availability-recommendations) of your resources while looking for opportunities to [reduce your overall Azure spend](https://learn.microsoft.com/en-us/azure/advisor/advisor-cost-recommendations). Azure Advisor provides security recommendations, which can significantly improve your overall security posture. This uses data which Microsoft Defender for Cloud generates

## Azure Monitor & Monitor Logs

Offers Visualization, query, routing, alerting, auto scale, and automation on data both from the Azure subscription ([Activity Log](https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/platform-logs-overview)) and each individual Azure resource ([Resource Logs](https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/platform-logs-overview)). You can use Azure Monitor to alert you on security-related events that are generated in Azure logs.

| Feature/Aspect            | Azure Monitor                                                | Azure Monitor Logs                                               |
|---------------------------|--------------------------------------------------------------|------------------------------------------------------------------|
| **Description**           | A comprehensive solution for collecting, analyzing, and acting on telemetry from your cloud and on-premises environments. | A feature of Azure Monitor that collects and organizes log and performance data from monitored resources. |
| **Primary Function**      | Provides a unified view of your infrastructure's performance and health, enabling proactive monitoring and alerting. | Enables detailed querying and analysis of log data to gain insights and troubleshoot issues. |
| **Data Types**            | Metrics, logs, and traces.                                   | Primarily log data, including activity logs, diagnostic logs, and performance data. |
| **Data Source**           | Collects data from Azure resources, on-premises environments, and other cloud providers. | Collects log data from Azure resources, on-premises environments, and custom sources. |
| **Usage**                 | - Monitoring the overall health and performance of applications and services. <br> - Setting up alerts and automated actions based on metrics and logs. | - Performing detailed analysis and troubleshooting using log queries. <br> - Creating custom dashboards and reports based on log data. |
| **Integration**           | Integrates with various Azure services, third-party tools, and on-premises systems. | Part of Azure Monitor, integrates seamlessly with other Azure Monitor features and services. |
| **Key Features**          | - Unified monitoring and alerting. <br> - Customizable dashboards. <br> - Automated actions and notifications. | - Advanced log query capabilities with Kusto Query Language (KQL). <br> - Custom log alerts and visualizations. <br> - Integration with Log Analytics workspace. |
| **Pricing**               | Based on the amount of data ingested and retained, as well as the number of alerts and actions. | Based on the amount of log data ingested and retained in the Log Analytics workspace. |

# Applications

## Web Application Firewall (part of Azure Application Gateway)

WAF in Azure Application Gateway provides protection for web applications against common web based attacks like SQL Injection , Cross Site Scripting and session hijacking. It is designed to save against the top 10 vulnerabilities identified by [Open Web Application Security Project (OWASP)](https://owasp.org/www-project-top-ten/). 



## Authentication and Authorization in Azure App Service

Feature to provide applications to sign in users with no logic/code in the application

#Storage

## RBAC

Secures the Storage account with RBAC. Restricting access based on need to know and least privilege security principles is imperative for orgs to enforce security.These access rights are granted by assigning the appropriate Azure role to groups and applications at a certain scope. You can use [Azure built-in roles](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles), such as Storage Account Contributor, to assign privileges to users.   
 
## Shared Access Signature
A [shared access signature (SAS)](https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview) provides delegated access to resources in your storage account. The SAS means that you can grant a client limited permissions to objects in your storage account for a specified period and with a specified set of permissions. You can grant these limited permissions without having to share your account access keys.

## Storage Analytics

Performs logging and provides metrics data for storage account. Can be used to trace requests, usage trend , diagnose issues with storage account,. Storage Analytics logs detailed information about successful and failed requests to a storage service also for SAS requests. 

| Feature/Aspect            | Storage Analytics                                            | Azure Monitor Logs                                               |
|---------------------------|--------------------------------------------------------------|------------------------------------------------------------------|
| **Description**           | A service that provides logging and metrics data for Azure Storage accounts. | A feature of Azure Monitor that collects and organizes log and performance data from monitored resources. |
| **Primary Function**      | Provides detailed logging and metrics for operations on Azure Storage services (Blobs, Tables, Queues, and Files). | Enables detailed querying and analysis of log data to gain insights and troubleshoot issues across various Azure resources. |
| **Data Types**            | Storage service logs and metrics.                            | Log data, including activity logs, diagnostic logs, and performance data. |
| **Data Source**           | Azure Storage services (Blobs, Tables, Queues, and Files).   | Azure resources, on-premises environments, and custom sources.   |
| **Usage**                 | - Monitoring and diagnosing issues with Azure Storage services. <br> - Tracking requests and analyzing storage usage patterns. | - Performing detailed analysis and troubleshooting using log queries. <br> - Creating custom dashboards and reports based on log data. |
| **Integration**           | Integrates with Azure Storage services and can export data to Azure Monitor Logs for further analysis. | Part of Azure Monitor, integrates seamlessly with other Azure Monitor features and services. |
| **Key Features**          | - Detailed logs for read, write, and delete operations. <br> - Metrics for capacity, transactions, and latency. <br> - Configurable retention policies for logs and metrics. | - Advanced log query capabilities with Kusto Query Language (KQL). <br> - Custom log alerts and visualizations. <br> - Integration with Log Analytics workspace. |
| **Pricing**               | Based on the amount of data logged and retained.             | Based on the amount of log data ingested and retained in the Log Analytics workspace. |
| **When to Use**           | - When you need to monitor and diagnose issues specific to Azure Storage services. <br> - When you need detailed logs and metrics for storage operations. | - When you need to perform detailed analysis and troubleshooting across various Azure resources. <br> - When you need to create custom dashboards and alerts based on log data. |

# Networking

## Network Layer Controls
Network access control is the act of limiting connectivity to and from specific devices or subnets and represents the core of network security. The goal of network access control is to make sure that your virtual machines and services are accessible to only users and devices to which you want them accessible.

## Network Security Groups

[Network Security Group (NSG)](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-vnet-plan-design-arm#security) is a basic stateful packet filtering firewall and it enables you to control access based on a five-tuple. NSGs don't provide application layer inspection or authenticated access controls. They can be used to control traffic moving between subnets within an Azure Virtual Network and traffic between an Azure Virtual Network and the Internet.

## Azure Firewall

Azure Firewall is a cloud-native and intelligent network firewall security service that provides threat protection for your cloud workloads running in Azure. It is a fully stateful firewall as a service with built-in high availability and unrestricted cloud scalability. Azure Firewall is centrally managed and enforced, providing a consistent and robust security posture across your Azure Virtual Network (VNet) resources.

Comes in 3 SKUs, Basic , Standard, Premium.

| Feature/Aspect                     | Azure Firewall Basic                                | Azure Firewall Standard                             | Azure Firewall Premium                              |
|------------------------------------|-----------------------------------------------------|----------------------------------------------------|----------------------------------------------------|
| **Description**                    | Entry-level firewall for small and medium-sized businesses. | Comprehensive firewall for most enterprise needs.   | Advanced firewall with enhanced security features. |
| **Target Use Case**                | Small to medium-sized businesses with basic security needs. | Enterprises requiring comprehensive network security. | Enterprises needing advanced threat protection and performance. |
| **Network Filtering**              | Yes                                                 | Yes                                                | Yes                                                |
| **Application Filtering**          | Limited                                             | Yes                                                | Yes                                                |
| **Threat Intelligence**            | No                                                  | Yes                                                | Yes                                                |
| **TLS Inspection**                 | No                                                  | No                                                 | Yes                                                |
| **IDPS (Intrusion Detection and Prevention System)** | No                                                  | No                                                 | Yes                                                |
| **URL Filtering**                  | No                                                  | Yes                                                | Yes                                                |
| **Web Categories**                 | No                                                  | Yes                                                | Yes                                                |
| **Centralized Policy Management**  | Limited                                             | Yes                                                | Yes                                                |
| **High Availability**              | Yes                                                 | Yes                                                | Yes                                                |
| **Scalability**                    | Limited                                             | Yes                                                | Yes                                                |
| **Logging and Analytics**          | Basic logging                                       | Detailed logging                                   | Advanced logging and analytics                     |
| **Pricing**                        | Lower cost, suitable for smaller deployments        | Standard pricing for enterprise deployments        | Higher cost, suitable for advanced security needs  |
 

### Differences

Example 1: Comprehensive Network Security
If your primary requirement is to secure your entire network infrastructure, including non-web traffic, Azure Firewall is the better choice. It provides network-level protection and can handle a variety of protocols and traffic types.
Example 2: Centralized Policy Management
When you need to apply consistent security policies across multiple VNets and regions, Azure Firewall's centralized policy management capabilities make it more suitable than Application Gateway.
Example 3: Hybrid Cloud Security
For securing hybrid cloud environments with VPN or ExpressRoute connections, Azure Firewall offers robust network security features that are more appropriate than the application-focused capabilities of Application Gateway.

| Feature/Aspect            | Azure Firewall                                                | Azure Application Gateway (with WAF)                             |
|---------------------------|--------------------------------------------------------------|------------------------------------------------------------------|
| **Description**           | A cloud-native network security service that provides threat protection for your Azure Virtual Network resources. | An application delivery controller (ADC) that provides load balancing, SSL termination, and web application firewall (WAF) capabilities. |
| **Primary Function**      | Provides comprehensive network security, including both inbound and outbound traffic filtering. | Provides application-level security and load balancing for web applications, protecting against common web vulnerabilities. |
| **Layer of Operation**    | Operates at the network layer (Layer 3 and Layer 4).          | Operates at the application layer (Layer 7).                     |
| **Key Features**          | - Fully stateful firewall <br> - Built-in high availability <br> - Unrestricted cloud scalability <br> - Threat intelligence integration <br> - Network and application filtering <br> - Centralized policy management <br> - Logging and analytics | - Layer 7 load balancing <br> - SSL termination <br> - Web Application Firewall (WAF) <br> - URL-based routing <br> - Session affinity <br> - Autoscaling <br> - Custom error pages |
| **Use Cases**             | - Securing a hub-and-spoke network topology <br> - Protecting hybrid cloud environments <br> - Enforcing network segmentation <br> - Comprehensive network security | - Protecting web applications from common threats (e.g., SQL injection, XSS) <br> - Load balancing web traffic <br> - SSL offloading <br> - URL-based routing for web applications <br> - Enhancing web application performance and availability |
| **Integration**           | Integrates with various Azure services, third-party tools, and on-premises systems. | Integrates with Azure services like Azure Front Door, Azure Traffic Manager, and other Azure networking components. |
| **When to Use**           | - When you need comprehensive network security for both inbound and outbound traffic. <br> - When you require centralized policy management across multiple VNets and regions. <br> - When securing hybrid cloud environments with VPN or ExpressRoute connections. | - When you need to protect web applications from common web vulnerabilities. <br> - When you require load balancing and SSL termination for web applications. <br> - When you need advanced routing capabilities based on URL paths. |



