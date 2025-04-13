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

