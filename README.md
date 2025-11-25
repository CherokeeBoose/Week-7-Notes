# AWS Systems Management Study Guide
## Table of Contents
Understanding Systems Management on AWS
Systems Manager Capability Categories
Setting Up AWS Systems Manager
SSM Agent
Quick Setup
Systems Manager Documents
Operations Management Capabilities
Relevance for Application Developers
Summary of Developer Responsibilities
Best Practices and Considerations
Additional Resources
---
# Understanding Systems Management on AWS
## Definition
Systems management refers to the full lifecycle of operating, monitoring, securing, and maintaining the infrastructure that supports business applications on AWS.
## Core Components
Compute resources
Storage
Network
Configuration components
## AWS Systems Manager Features
Detect and resolve operational issues
Configure and update infrastructure
Manage application configuration
Access and control compute nodes
Maintain compliance and security posture
## Why Developers Should Care
Modern application development overlaps with operations (DevOps), particularly in highly automated, cloud-native environments.
**Documentation:** 
https://docs.aws.amazon.com/systems-manager/
---
# Systems Manager Capability Categories
## 1. Operations Management
Tools that detect, investigate, and resolve incidents and operational issues.
### Includes
Incident Manager
OpsCenter
Explorer
CloudWatch Dashboards hosted by Systems Manager
### Example Use Case
An unresponsive EC2 instance triggers a CloudWatch alarm, which automatically creates an incident and engages responders.
**Documentation:** 
https://docs.aws.amazon.com/systems-manager/latest/userguide/operations-management.html
---
## 2. Application Management
Tools that organize application resources and manage configuration.
### Includes
Application Manager
AWS AppConfig
Parameter Store
### Example Use Case
Storing environment-specific database connection strings in Parameter Store allows clean separation of dev, test, and production without code changes.
**Documentation:** 
https://docs.aws.amazon.com/systems-manager/latest/userguide/application-management.html 
https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html
---
## 3. Change Management
Tools that plan, automate, and approve infrastructure changes.
### Includes
Change Manager
Systems Manager Automation
Change Calendar
Maintenance Windows
### Example Use Case
Automatically patching OS packages on all EC2 instances during a scheduled maintenance window.
**Documentation:** 
https://docs.aws.amazon.com/systems-manager/latest/userguide/change-management.html 
https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-automation.html
---
## 4. Node Management
Tools for administering compute nodes (EC2, on-premises, hybrid).
### Includes
Fleet Manager
Compliance
Inventory
Session Manager
Run Command
State Manager
Distributor
### Example Use Case
Using Run Command to securely execute commands on thousands of instances—without SSH.
**Documentation:** 
https://docs.aws.amazon.com/systems-manager/latest/userguide/node-management.html
---
# Example End-to-End Workflow Using Systems Manager
### Workflow Components
Automation generates authorized custom AMIs on a schedule.
Automation runbooks deploy applications onto EC2 instances.
Parameter Store provides environment-specific configuration.
Session Manager enables secure access without opening SSH ports.
Run Command allows secure execution of administrative tasks.
This combination orchestrates deployment, configuration, and operational control across EC2 fleets.
---
# Setting Up AWS Systems Manager
## Required Prerequisites for EC2
IAM permissions for Systems Manager access
SSM Agent installed on the instance
Instance profile IAM role (e.g., AmazonSSMManagedInstanceCore)
Outbound HTTPS access (port 443)
Optional: VPC endpoints for SSM
**Documentation:** 
https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-setting-up.html
---
# SSM Agent
The Systems Manager Agent is required for most Systems Manager features.
## Key Points
Preinstalled on many Amazon Linux, Windows, and macOS AMIs
Must be running and able to reach SSM endpoints
Common issues involve missing IAM roles or blocked network egress
## Troubleshooting Example
sudo systemctl status amazon-ssm-agent
**Documentation:** 
https://docs.aws.amazon.com/systems-manager/latest/userguide/ssm-agent.html
---
# Quick Setup
## Purpose
Quick Setup enables baseline configuration for Systems Manager across multiple accounts and Regions.
## Key Features
Automatically configures IAM roles
Ensures consistent, compliant configuration
Reduces drift
Enables patching, inventory collection, and monitoring at scale
Uses AWS CloudFormation StackSets
**Documentation:** 
https://docs.aws.amazon.com/systems-manager/latest/userguide/quick-setup.html
---
# Systems Manager Documents
## Overview
SSM Documents define the actions Systems Manager performs.
## Types
Automation documents
Run Command documents
Session documents
## Example Use Case
Using a Run Command document to install a web server on EC2 instances.
**Documentation:** 
https://docs.aws.amazon.com/systems-manager/latest/userguide/sysman-ssm-docs.html
---
# Operations Management Capabilities
## Incident Manager
### Purpose
Manage the full incident lifecycle.
### Key Features
Response plans
Automated responder engagement
Runbook execution
ChatOps integrations (Slack, Chime, Teams)
Post-incident analysis
**Documentation:** 
https://docs.aws.amazon.com/systems-manager/latest/userguide/incident-manager.html
---
## OpsCenter
### Purpose
Centralized visibility and remediation of OpsItems.
### Capabilities
Shows related resources
Displays CloudTrail, Config, and CloudWatch data
EventBridge-integrated OpsItem creation
Executes automation runbooks
**Documentation:** 
https://docs.aws.amazon.com/systems-manager/latest/userguide/OpsCenter.html
---
## Systems Manager Explorer
### Purpose
Aggregated operational dashboard.
### Features
Drag-and-drop widgets
Aggregates OpsData (OpsItems, compliance, patching, inventory)
Cross-account, cross-Region visibility
**Documentation:** 
https://docs.aws.amazon.com/systems-manager/latest/userguide/explorer.html
---
## CloudWatch Dashboards Hosted by Systems Manager
### Purpose
Build application-specific dashboards with metrics and alarms.
### Example Use Case
Monitoring latency, error rates, throughput, CPU utilization, and DB health from one dashboard.
**Documentation:** 
https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Dashboards.html
---
# Relevance for Application Developers
## Key Areas of Understanding
How applications move from development to production
How automated deployments and configuration work
How incidents are detected and escalated
How parameters, secrets, and configs are managed
How to securely access production resources
How to write automation runbooks supporting DevOps workflows
Developers increasingly participate in operational automation and reliability engineering.
---
# Summary of Developer Responsibilities
| Systems Manager Capability | Developer Use Case |
|----------------------------|--------------------|
| Parameter Store | Store configuration values, secrets, feature flags |
| Session Manager | Secure, auditable, SSH-less EC2 access |
| Run Command | Execute administrative tasks at scale |
| Automation | Deploy applications, build AMIs |
| State Manager | Enforce configuration at scale |
| OpsCenter | Investigate operational issues |
| Incident Manager | Participate in incident response |
---
# Best Practices and Considerations
## Security
Use proper IAM permissions
Enable VPC endpoints for SSM
Follow least privilege
Encrypt sensitive parameters
Enable logging and monitoring
## Operational Excellence
Automate whenever possible
Implement proper error handling
Maintain documentation
Use version control for SSM documents
Ensure backup and disaster recovery plans
## Performance Efficiency
Monitor and optimize resource usage
Use appropriate instance types
Implement scaling mechanisms
Optimize network traffic
## Cost Optimization
Monitor usage
Implement tagging
Choose correct pricing models
Automate to reduce operational overhead
---
# Additional Resources
## Documentation
Systems Manager User Guide 
  https://docs.aws.amazon.com/systems-manager/latest/userguide/
Systems Manager API Reference 
  https://docs.aws.amazon.com/systems-manager/latest/APIReference/
CloudWatch User Guide 
  https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/
## Tools and Services
AWS CLI
AWS SDKs
AWS CloudFormation
CloudWatch
AWS Config
## Training and Support
AWS Training and Certification
AWS Professional Services
AWS Partner Network
---
# Conclusion
AWS Systems Manager is essential for modern cloud application developers. It provides the tools necessary to manage, monitor, and maintain applications in AWS with strong security, reliability, and operational efficiency.
