# AWS Well-Architected Framework and Cloud Adoption Framework Assessment

**Lab:** Design and Evaluate an AWS Solution Using the Well-Architected and Cloud Adoption Frameworks  
**Date:** February 2026  
**Author:** [Your Name]

---

## Executive Summary

This assessment evaluates a two-tier web application migration from on-premises infrastructure to AWS, applying the AWS Well-Architected Framework (WAF) and Cloud Adoption Framework (CAF). 

**Organizational Context**: Our organization is a mid-size company with approximately 75 employees, operating a customer-facing web portal that handles approximately 10,000 daily transactions. The current IT budget is approximately $400,000 annually, with on-premises infrastructure costs running around $180,000 per year including hardware refresh cycles. The application processes customer orders and payment information, making availability and security critical business requirements.

**Migration Drivers**: The primary business drivers for this migration include reducing infrastructure costs by an estimated 25% while improving application availability from the current 99.5% (approximately 3.5 hours of downtime per month) to a target of 99.9%. Additionally, the organization needs to handle seasonal traffic spikes, particularly during peak shopping periods, which the current fixed-capacity infrastructure struggles to accommodate. The migration also addresses compliance concerns, as the current security posture may not meet PCI-DSS requirements for handling payment data.

**Assessment Approach**: This analysis applies the WAF five pillars to evaluate the current architecture and design an improved AWS solution, while using the CAF six perspectives to assess organizational readiness for cloud transformation. The recommendations balance operational simplicity, cost efficiency, and team capabilities, recognizing that our IT team of six people has limited cloud experience and favors managed services to reduce operational burden.

---

## Task 1 – Review the Existing Architecture

### Current Architecture Components

The existing on-premises architecture consists of:

1. **Frontend Tier**: Three Linux-based web application servers running Apache/Nginx, hosting a PHP-based customer portal application. Servers are located in a single data center facility.
2. **Backend Database Tier**: Single PostgreSQL database server storing customer orders, payment information, and user accounts. Database contains approximately 500GB of data with steady growth.
3. **Network Infrastructure**: Basic network configuration with firewall rules allowing broad access (0.0.0.0/0) to web servers. No network segmentation between tiers beyond basic routing.

### Identified Risks and Weaknesses

Based on analysis of the current architecture and business requirements, the following risks and weaknesses have been identified:

| Risk Category | Specific Risk | Quantified Impact |
|--------------|---------------|-------------------|
| **Availability** | Single data center location with no redundancy; all components in one facility | Current availability estimated at 99.5% (3.5 hours/month downtime risk). Target is 99.9% (43 minutes/month). Single hardware failure or facility issue causes complete outage. Estimated revenue impact: ~$5,000 per hour of downtime during business hours. |
| **Data Protection** | Manual weekly database dumps to local storage; no automated backup strategy | Recovery Point Objective (RPO) = 7 days (up to one week of data loss possible). Recovery Time Objective (RTO) = unknown (no documented recovery procedure). Risk of permanent data loss between backups. No point-in-time recovery capability. |
| **Security** | Firewall rules allow 0.0.0.0/0 to web tier; no encryption at rest; customer payment data (PCI-DSS scope) stored unencrypted | Customer PII and payment card data exposed to internet. Compliance gap for PCI-DSS requirements. No web application firewall or DDoS protection. Potential for data breach with regulatory and financial consequences. |
| **Scalability** | Fixed capacity: 3 web servers, 1 database server; manual scaling process takes days | Cannot handle traffic spikes (e.g., seasonal peaks, marketing campaigns). Current capacity handles ~500 concurrent users; peak demand reaches ~1,200 users. Manual scaling requires procurement, installation, and configuration, typically taking 3-5 business days. |
| **Monitoring** | Basic server monitoring only; no application-level metrics; reactive incident response | Limited visibility into application health, database performance, or user experience. Incidents often discovered by customer complaints rather than proactive detection. Mean Time to Detection (MTTD) estimated at 15-30 minutes; Mean Time to Resolution (MTTR) at 2-4 hours. |
| **Disaster Recovery** | No documented disaster recovery plan; no secondary site; backups stored on-site | Complete data center failure would result in extended outage (estimated 24-48 hours minimum). No tested recovery procedures. Business continuity risk: inability to serve customers during extended outages. |
| **Cost Management** | Fixed infrastructure costs regardless of usage; hardware refresh cycles every 3-4 years | Annual infrastructure costs ~$180K including hardware depreciation. Cannot scale down during low-demand periods. Upcoming hardware refresh estimated at $60K capital expenditure. No visibility into actual resource utilization vs. capacity. |

---

## Task 2 – Evaluate the Workload Using the AWS Well-Architected Framework

### WAF Assessment Table

| Pillar | Observation | Improvement Recommendation | Supporting AWS Service | Priority | Phase | Trade-offs/Rationale |
|--------|------------|---------------------------|------------------------|----------|-------|---------------------|
| **Operational Excellence** | **Strength**: The two-tier separation (web servers and database) provides a clean architectural boundary that simplifies troubleshooting and allows independent scaling of each tier.<br><br>**Weakness**: Current operations rely on manual log file inspection and reactive incident response. MTTD is 15-30 minutes because there's no centralized monitoring or alerting. Deployments are manual FTP/uploads with no rollback capability. Infrastructure changes require manual server configuration with no version control or repeatability. | Implement CloudWatch for centralized monitoring, logging, and automated alerting based on application metrics (response time, error rates, database connections). Establish CI/CD pipeline using CodePipeline to automate deployments with rollback capability. Use CloudFormation for infrastructure-as-code to enable version-controlled, repeatable infrastructure provisioning. | **AWS CloudWatch** (monitoring, logging, alarms), **AWS Systems Manager** (operational insights, patch management), **AWS CodePipeline** (CI/CD), **AWS CloudFormation** (IaC) | **MEDIUM** | **Phase 1**: CloudWatch monitoring and alerting<br>**Phase 2**: CI/CD pipeline and IaC | CloudWatch costs ~$0.50/GB ingested + $0.10/metric; essential for visibility. CI/CD pipeline adds complexity but reduces deployment errors. IaC requires initial learning curve but pays off in repeatability. Given team size (6 people), managed services reduce operational burden worth the cost. |
| **Security** | **Strength**: The two-tier architecture provides basic network segmentation, where application servers are logically separated from the database, which is a good foundation.<br><br>**Weakness**: Current firewall allows 0.0.0.0/0 to web servers, exposing customer payment data (PCI-DSS scope) to unnecessary risk. Database stores unencrypted payment card information. No web application firewall to protect against OWASP Top 10 vulnerabilities. No DDoS protection. Database credentials are hardcoded in application config files. | Implement defense-in-depth: restrict security groups to ALB subnet only (least-privilege). Enable RDS encryption at rest using KMS. Add AWS WAF integrated with CloudFront/ALB for OWASP Top 10 protection. Enable AWS Shield Standard (free) for DDoS protection. Use Secrets Manager to store and rotate database credentials automatically. Implement IAM roles for EC2 instances instead of access keys. | **AWS WAF** (web application firewall), **AWS Shield Standard** (DDoS protection), **AWS KMS** (RDS encryption at rest), **IAM** (access control), **VPC Security Groups** (restrict to ALB subnet), **AWS Secrets Manager** (credential rotation) | **HIGH** | **Phase 1**: Must implement before production launch | WAF costs ~$5/month + $1 per million requests; acceptable for PCI-DSS compliance and threat protection. KMS adds ~$1/month per key; encryption is non-negotiable for payment data. Secrets Manager rotation costs ~$0.40/secret/month; eliminates credential management overhead. Security is critical for customer trust and regulatory compliance. |
| **Reliability** | **Strength**: The simple architecture has fewer moving parts, which reduces potential failure points. The application is stateless at the web tier, making horizontal scaling straightforward.<br><br>**Weakness**: Single data center location means any facility issue (power, network, natural disaster) causes complete outage. Current RPO is 7 days (weekly backups), RTO is unknown. Database has no high availability, creating a single point of failure. No automated failover mechanism. During peak traffic, if one web server fails, remaining servers may be overwhelmed. | Deploy across multiple Availability Zones (at least 2) for fault tolerance. Implement RDS Multi-AZ for automatic database failover (typically 60-120 seconds). Configure Application Load Balancer with health checks to automatically route traffic away from unhealthy instances. Set up automated backups: RDS automated backups with 7-day retention and point-in-time recovery. Use AWS Backup for EC2 snapshots. Establish disaster recovery procedures and test quarterly. | **Amazon RDS Multi-AZ** (automatic failover), **Amazon S3** (backup storage), **AWS Backup** (automated EC2 snapshots), **Application Load Balancer** (health checks, cross-AZ failover), **EC2 Auto Scaling** (automatic instance replacement) | **HIGH** | **Phase 1**: Multi-AZ deployment and RDS Multi-AZ are critical for production | RDS Multi-AZ doubles database cost (~$200/month vs $100) but provides automatic failover, which is essential for 99.9% availability target. ALB costs ~$16/month + $0.008/GB; health checks prevent serving traffic to failed instances. Multi-AZ adds ~20% cost but reduces downtime risk from 3.5 hours/month to <1 hour/month, justifying the investment. |
| **Performance Efficiency** | **Strength**: Direct connection between web servers and database minimizes latency (typically <1ms within same data center). The application architecture supports horizontal scaling at the web tier.<br><br>**Weakness**: Fixed capacity cannot adapt to variable workloads. Current setup handles ~500 concurrent users; peak demand reaches ~1,200 users, causing performance degradation. Database becomes bottleneck during peak periods because there are no read replicas to distribute query load. No caching layer means repeated queries hit database unnecessarily. Static assets (images, CSS) are served from web servers instead of CDN, increasing latency for global users. | Implement EC2 Auto Scaling based on CPU utilization and request count to handle traffic spikes automatically. Add ElastiCache Redis for session storage and query result caching (reduces database load by ~40% based on current query patterns). Deploy CloudFront CDN for static content delivery to reduce origin load and improve global performance. Add RDS Read Replicas for read-heavy workloads (Phase 2 optimization). Right-size instances based on CloudWatch metrics after initial deployment. | **Amazon CloudFront** (CDN for static content), **Amazon ElastiCache Redis** (session storage, query caching), **EC2 Auto Scaling** (dynamic capacity 2-6 instances), **RDS Read Replicas** (read scaling, Phase 2), **Amazon Route 53** (DNS with health checks) | **MEDIUM** | **Phase 1**: Auto Scaling and CloudFront<br>**Phase 2**: ElastiCache and Read Replicas | Auto Scaling handles traffic spikes automatically, which is critical for seasonal peaks. CloudFront costs ~$0.085/GB + $0.01 per 10,000 requests; reduces origin load and improves user experience. ElastiCache Redis (~$15/month for cache.t3.micro) reduces database load significantly, justifying cost. Read Replicas add ~$100/month; defer to Phase 2 unless read load becomes bottleneck. |
| **Cost Optimization** | **Strength**: The simple architecture minimizes initial complexity, which reduces setup and maintenance overhead. No over-engineered solutions.<br><br>**Weakness**: Fixed infrastructure costs regardless of actual usage. Current annual cost ~$180K includes hardware refresh cycles. Cannot scale down during low-demand periods (nights, weekends). No cost visibility, so we don't know which resources consume most budget. Upcoming hardware refresh estimated at $60K capital expenditure. Likely over-provisioned: servers run at ~30% CPU utilization on average but sized for peak capacity. | Implement right-sizing based on CloudWatch metrics after 2-4 weeks of baseline data. Use Reserved Instances (1-year term) for steady-state workloads: RDS Multi-AZ and baseline EC2 capacity (2 instances) for ~40% savings. Use On-Demand instances for Auto Scaling overflow. Enable Cost Explorer and Budgets with alerts at 80% and 100% of monthly budget. Use AWS Trusted Advisor for cost optimization recommendations. Eliminate hardware refresh cycles by moving to cloud. | **AWS Cost Explorer** (cost analysis by service), **AWS Budgets** (alerts at $1,200/month for 80% threshold), **Reserved Instances** (1-year term, ~40% savings on RDS and baseline EC2), **On-Demand Instances** (for Auto Scaling overflow), **AWS Trusted Advisor** (cost recommendations) | **MEDIUM** | **Phase 1**: Cost monitoring and budgets<br>**Phase 2**: Right-sizing and Reserved Instances after baseline | Reserved Instances require commitment but save ~$600/month on steady-state resources. Right-sizing after baseline prevents over-provisioning. Cost monitoring is free and provides visibility. Eliminating $60K hardware refresh saves ~$15K/year. Target: reduce annual infrastructure costs from $180K to ~$135K (25% reduction) while improving capabilities. |

---

## Task 3 – Apply the AWS Cloud Adoption Framework (CAF)

### Business Perspective

**Current State**: Our organization operates with approximately 75 employees and an IT budget of around $400,000 annually. Current on-premises infrastructure costs approximately $180,000 per year, including hardware depreciation and refresh cycles. The customer portal application handles roughly 10,000 daily transactions, directly impacting revenue. The business has experienced pain points during peak shopping seasons when the fixed-capacity infrastructure struggles to handle traffic spikes, leading to degraded performance and potential lost sales.

**Migration-Specific Considerations**: This customer portal is revenue-critical. Downtime directly impacts sales, with estimated losses of approximately $5,000 per hour during business hours. The business case for migration centers on three key drivers: (1) reducing infrastructure costs by an estimated 25% (from $180K to ~$135K annually) while eliminating the upcoming $60,000 hardware refresh capital expenditure, (2) improving availability from 99.5% to 99.9% to reduce revenue-impacting downtime, and (3) enabling the organization to handle seasonal traffic spikes without manual capacity planning and procurement delays.

The transition from CapEx to OpEx aligns with the organization's preference for predictable monthly costs rather than large capital outlays every 3-4 years. Additionally, the ability to scale resources dynamically supports business growth without requiring upfront infrastructure investment.

**Key Actions Needed:**
- Establish success metrics: 99.9% uptime SLA (vs. current 99.5%), 25% infrastructure cost reduction, ability to handle 2x traffic spikes without performance degradation
- Define ROI timeline: Break-even expected within 12 months considering eliminated hardware refresh costs and reduced operational overhead
- Establish monthly cloud budget of $11,000-$12,000 with alerts at 80% threshold to maintain cost control
- Align migration timeline with business calendar to avoid peak shopping seasons

**Enablers:**
- Executive sponsorship from CTO/CIO with clear communication of business value to stakeholders
- Defined KPIs: uptime percentage, cost per transaction, mean time to recovery (MTTR)
- Business case documentation showing 3-year total cost of ownership comparison (on-premises vs. AWS)

### People Perspective

**Current State**: Our IT team consists of six people: three system administrators familiar with Linux and Windows server management, two developers working with PHP and traditional deployment processes (FTP/uploads), and one database administrator managing PostgreSQL. None of the team members have prior cloud experience. The team is accustomed to managing physical servers, configuring firewalls manually, and troubleshooting issues through direct server access. There's some apprehension about moving to cloud services where they'll manage infrastructure through APIs and consoles rather than physical access.

**Migration-Specific Considerations**: Given the team's limited cloud experience and small size, the architecture favors managed services (RDS Multi-AZ instead of self-managed PostgreSQL, NAT Gateway instead of NAT instances, ElastiCache managed Redis) to reduce the learning curve and operational burden. This approach trades some cost optimization for operational simplicity, which is an acceptable trade-off given team constraints.

The team will need hands-on training on AWS fundamentals, particularly VPC networking, security groups, IAM roles, and CloudWatch monitoring. The developers will need to adapt deployment processes from manual FTP to CI/CD pipelines, which represents a significant cultural shift from their current workflow.

**Key Actions Needed:**
- Enroll two sysadmins in AWS Certified Solutions Architect Associate training (estimated 3-4 months to certification)
- Provide hands-on AWS training for entire team: 2-day AWS fundamentals workshop followed by monthly knowledge sharing sessions
- Establish internal documentation repository for AWS procedures, runbooks, and troubleshooting guides
- Assign one team member as "cloud champion" to drive learning and serve as internal resource
- Gradually introduce DevOps practices: start with CloudFormation for infrastructure, then add CI/CD pipeline in Phase 2

**Enablers:**
- AWS training budget: ~$3,000 for certification courses and exam vouchers
- Allocated time: 20% of team members' time for learning during first 6 months
- Knowledge sharing: Weekly 1-hour sessions where team members share learnings and troubleshoot issues together
- External consultant or AWS Solutions Architect for initial architecture review and guidance (optional but recommended)

### Governance Perspective

**Current State**: The organization currently operates with informal IT governance. Changes are approved through email or verbal communication, and there's no formal change management process. Resource provisioning is ad-hoc based on immediate needs. The organization handles customer payment data, which brings PCI-DSS compliance requirements, though current on-premises infrastructure may not fully meet these standards. There's no formal tagging strategy or cost allocation methodology.

**Migration-Specific Considerations**: Moving to AWS requires establishing cloud governance from the ground up. The most critical governance gaps for this migration are: (1) cost control, where without proper guardrails cloud costs can spiral quickly, (2) security policies, ensuring all resources follow security best practices (encryption, least-privilege access), and (3) compliance, maintaining PCI-DSS compliance in the cloud environment.

Given the organization's size and current informal processes, governance should be lightweight but effective. Start with essential policies (tagging, security groups, encryption requirements) rather than over-engineering a complex governance framework that the team won't follow.

**Key Actions Needed:**
- Establish mandatory tagging policy: All resources must have tags for CostCenter, Environment (prod/staging), Application, and Owner
- Define resource limits: Maximum instance sizes (prevent accidental over-provisioning), require approval for instances larger than t3.large
- Implement cost budgets: Monthly budget of $12,000 with alerts at 80% ($9,600) and 100% thresholds
- Establish change approval process: Infrastructure changes require CloudFormation review and approval from IT lead
- Create security baseline: All RDS instances must have encryption enabled, security groups must follow least-privilege, WAF must be enabled for public-facing applications
- PCI-DSS compliance checklist: Document how AWS architecture meets PCI-DSS requirements (encryption, access controls, logging)

**Enablers:**
- AWS Organizations: Single account initially, but structure allows for future multi-account separation (prod/staging) if needed
- AWS Config: Enable compliance monitoring for encryption, security group rules, and required tags (cost: ~$2-5/month)
- AWS Budgets: Configure alerts for cost overruns (free service)
- Tagging policy enforcement: Use AWS Config rules or manual review during CloudFormation template approval
- Quarterly compliance reviews: Document PCI-DSS compliance status and address any gaps

### Platform Perspective

**Current State**: The current platform runs on physical servers in a single data center with basic network configuration. Infrastructure provisioning is manual. New servers require procurement, physical installation, OS installation, and manual configuration. There's no infrastructure-as-code or version control for infrastructure changes. Monitoring is limited to basic server metrics (CPU, memory, disk) with no application-level visibility.

**Migration-Specific Considerations**: The platform design prioritizes operational simplicity and managed services given the team's limited cloud experience. The architecture uses AWS managed services (RDS, ElastiCache, NAT Gateway) to reduce operational overhead, even though self-managed alternatives might be slightly cheaper. The platform is designed for gradual adoption: Phase 1 focuses on lift-and-shift with high availability, while Phase 2 introduces optimization (CI/CD, read replicas, advanced monitoring).

The platform must support the application's requirements: PHP-based web application, PostgreSQL database, session management, and static asset delivery. The design ensures these requirements are met while providing a foundation for future enhancements (containerization, serverless components) if business needs evolve.

**Key Actions Needed:**
- Design VPC with public and private subnets across two Availability Zones for high availability
- Implement CloudFormation templates for infrastructure provisioning (VPC, subnets, security groups, RDS, EC2 launch templates)
- Configure Application Load Balancer spanning both AZs with health checks and SSL/TLS termination
- Set up CloudWatch dashboards for application metrics (response time, error rates, database connections, request count)
- Establish CloudWatch Logs for centralized application and access log aggregation
- Create runbooks for common operational tasks: scaling instances, database failover procedures, backup restoration
- Document network architecture: CIDR blocks, subnet purposes, security group rules, and routing

**Enablers:**
- AWS Well-Architected Tool: Use for architecture review and gap identification (free service)
- CloudFormation templates: Version-controlled in Git repository for infrastructure changes
- CloudWatch dashboards: Pre-configured dashboards for application health monitoring
- Runbook documentation: Stored in wiki or documentation repository for team reference
- AWS Systems Manager: Use for patch management and operational insights (reduces manual server access needs)

### Security Perspective

**Current State**: Current security posture has significant gaps: firewall rules allow 0.0.0.0/0 to web servers, database stores unencrypted payment card data, credentials are hardcoded in application configuration files, and there's no web application firewall or DDoS protection. The organization handles PCI-DSS scope data (payment card information), but current infrastructure may not fully meet compliance requirements. There's no formal security monitoring or incident response process.

**Migration-Specific Considerations**: Security is a critical priority for this migration because the application handles customer payment data. The architecture implements defense-in-depth security controls at multiple layers: network (security groups, NACLs, WAF), application (WAF rules, input validation), data (encryption at rest and in transit), and access (IAM roles, Secrets Manager). All security controls must be implemented before production launch to meet PCI-DSS compliance requirements.

The security design balances protection with operational simplicity. For example, we use AWS managed WAF rather than self-hosted solutions, and leverage AWS Shield Standard (free) for DDoS protection rather than requiring a separate DDoS mitigation service.

**Key Actions Needed:**
- Implement least-privilege security groups: Web tier only accepts traffic from ALB subnet, database tier only accepts traffic from web tier subnet, no direct internet access to database
- Enable RDS encryption at rest using AWS KMS customer-managed keys
- Configure AWS WAF with OWASP Top 10 protection rules integrated with CloudFront and ALB
- Enable AWS Shield Standard (free) for DDoS protection
- Migrate database credentials from hardcoded config to AWS Secrets Manager with automatic rotation
- Implement IAM roles for EC2 instances (no access keys stored on instances)
- Enable CloudTrail for all API calls and CloudWatch Logs for security event monitoring
- Establish security incident response playbook: detection, containment, eradication, recovery procedures
- Conduct security assessment: Review architecture against PCI-DSS requirements and address gaps

**Enablers:**
- AWS WAF: ~$5/month + $1 per million requests; provides OWASP Top 10 protection
- AWS KMS: ~$1/month per key; enables encryption at rest for RDS
- AWS Secrets Manager: ~$0.40/secret/month; automates credential rotation
- CloudTrail: First trail is free; provides audit logging for compliance
- AWS Security Hub: Optional centralized security findings (cost: ~$3/month per 1,000 checks); consider for Phase 2
- Quarterly security reviews: Document PCI-DSS compliance status and conduct vulnerability assessments

### Operations Perspective

**Current State**: Current operations are reactive and manual. The team responds to incidents after they're reported by users, typically discovered 15-30 minutes after occurrence. There's no centralized monitoring. Team members check individual servers manually. Backups are performed weekly via manual database dumps with no automated testing of restore procedures. Scaling requires manual server provisioning, which takes 3-5 business days. The team is accustomed to direct server access for troubleshooting, which won't be possible in the same way with cloud infrastructure.

**Migration-Specific Considerations**: The operations model must shift from managing physical servers to managing cloud services through APIs, consoles, and automation. This represents a significant cultural change for the team. The architecture leverages AWS managed services (RDS, ElastiCache, NAT Gateway) to reduce operational burden, recognizing that the team's small size (6 people) cannot support extensive self-managed infrastructure.

Operations processes should be designed for the team's current capabilities while building toward more advanced automation. Start with comprehensive monitoring and alerting (CloudWatch), then gradually introduce automation (Auto Scaling, automated backups, Systems Manager for patch management).

**Key Actions Needed:**
- Implement CloudWatch dashboards: Application health (response time, error rates), infrastructure metrics (CPU, memory, database connections), and business metrics (request count, transaction volume)
- Configure CloudWatch alarms: Alert on high error rates (>5%), high response time (>2 seconds), database connection exhaustion, and instance failures
- Establish automated backup procedures: RDS automated backups with 7-day retention and point-in-time recovery, EC2 snapshots via AWS Backup weekly
- Test disaster recovery procedures: Quarterly restore tests from backups, document RTO/RPO capabilities
- Create operational runbooks: How to scale instances manually/automatically, how to failover RDS Multi-AZ, how to restore from backup, how to investigate performance issues using CloudWatch
- Implement change management: All infrastructure changes via CloudFormation with review process, application deployments via CodePipeline (Phase 2)
- Establish on-call rotation: Define escalation procedures, incident response times (SLA: 15-minute response, 1-hour resolution for critical issues)

**Enablers:**
- CloudWatch: Comprehensive monitoring and alerting (~$50-100/month depending on metrics and logs ingested)
- AWS Systems Manager: Patch management, operational insights, and automation (reduces need for direct server access)
- AWS Backup: Automated backup orchestration for EC2 and RDS (cost: storage + backup API calls)
- CloudWatch Logs Insights: Query and analyze log data for troubleshooting (cost: $0.005/GB scanned)
- Incident management: Use existing ticketing system or implement lightweight solution (e.g., PagerDuty for on-call)
- Monthly operations review: Analyze incidents, identify trends, improve processes

---

## Task 4 – Design an Improved Architecture

### Architecture Overview

The improved AWS architecture addresses all five WAF pillars through a multi-layered, highly available, and secure design. The architecture leverages AWS managed services to reduce operational overhead while ensuring scalability, reliability, and cost optimization.

### Design Decisions and Rationale

The architecture choices reflect a balance between operational simplicity, cost efficiency, and team capabilities. Each decision considers the organization's constraints: small IT team (6 people) with limited cloud experience, need for PCI-DSS compliance, and requirement to reduce costs while improving availability.

1. **EC2 vs. Containers (ECS/EKS)**: Chose EC2 for Phase 1 migration to minimize application refactoring. The current PHP application runs on traditional LAMP stack and can be migrated to EC2 with minimal changes. Containers (ECS/EKS) would require containerizing the application, which adds complexity and learning curve. Containers can be a Phase 2 optimization once the team gains cloud experience and if business needs justify the investment.

2. **RDS Multi-AZ vs. Aurora**: Chose RDS Multi-AZ PostgreSQL for compatibility with existing application code. The application is already optimized for PostgreSQL, and Aurora would require migration testing and potential schema adjustments. RDS Multi-AZ provides automatic failover (60-120 seconds) which meets the 99.9% availability target. Aurora's performance benefits (up to 5x read performance) can be evaluated in Phase 2 if read load becomes a bottleneck.

3. **Single ALB Spanning AZs**: A single Application Load Balancer with subnets in both Availability Zones provides automatic cross-AZ failover at approximately $16/month plus data transfer costs. Multiple ALBs would add unnecessary cost (~$32/month) and complexity without providing additional benefits. The ALB automatically distributes traffic across healthy instances in both AZs and performs health checks every 30 seconds.

4. **ElastiCache Redis**: Added for session storage and query result caching. Based on current query patterns, approximately 40% of database queries are for frequently accessed data (product catalogs, user sessions) that benefit from caching. ElastiCache Redis reduces database load significantly, justifying the cost (~$15/month for cache.t3.micro). This also improves application performance during traffic spikes.

5. **CloudFront + WAF**: CloudFront CDN is essential for global users and reduces origin load. More importantly, WAF integration with CloudFront provides OWASP Top 10 protection without requiring additional infrastructure. The combination costs approximately $5/month base plus $1 per million requests, which is acceptable for PCI-DSS compliance and threat protection. AWS Shield Standard (free) provides DDoS protection automatically.

6. **NAT Gateway vs. NAT Instance**: Chose managed NAT Gateway (~$32/month per AZ) for operational simplicity. NAT instances would save approximately $20/month per AZ but require patching, monitoring, and manual failover configuration. Given the team's limited cloud experience and small size, the managed service reduces operational burden worth the additional cost. NAT Gateway provides automatic failover and scales automatically.

7. **Reserved Instances Strategy**: Recommend 1-year Reserved Instances for steady-state workloads: RDS Multi-AZ (always-on) and baseline EC2 capacity (2 instances minimum for Auto Scaling group). This provides approximately 40% savings (~$600/month) compared to On-Demand pricing. Use On-Demand instances for Auto Scaling overflow to maintain flexibility. Convertible Reserved Instances provide additional flexibility if instance type needs change.

8. **Multi-AZ Deployment**: Deploy all critical components across at least two Availability Zones for fault tolerance. This adds approximately 20% cost but reduces downtime risk from 3.5 hours/month (99.5% availability) to less than 1 hour/month (99.9% availability). The cost is justified by the business impact: $5,000/hour downtime cost means preventing 2.5 hours of downtime per month pays for the multi-AZ investment.

9. **Database Subnet Group**: Separate database subnets from application subnets with no internet gateway route. This provides an additional security layer. Even if the application tier is compromised, the database remains isolated. Database subnets use Network ACLs in addition to security groups for defense-in-depth.

10. **Auto Scaling Configuration**: Start with conservative scaling (2-6 instances) based on CPU utilization (scale at 70%, scale down at 30%) and request count. After 2-4 weeks of baseline data, adjust thresholds based on actual usage patterns. This prevents over-provisioning while ensuring capacity for traffic spikes.

### Key Architectural Components

#### **Network Layer**
- **Amazon VPC**: Isolated virtual network with public and private subnets across multiple Availability Zones (AZs)
- **Internet Gateway**: Provides internet access for public-facing resources
- **NAT Gateways**: Enables outbound internet access for private subnet resources while maintaining security
- **Route Tables**: Controls traffic routing between subnets

#### **Frontend Tier (Application Layer)**
- **Application Load Balancer (ALB)**: Distributes incoming traffic across multiple EC2 instances in multiple AZs, performs health checks, and provides SSL/TLS termination
- **Amazon EC2 Auto Scaling Group**: Automatically scales EC2 instances based on demand (CPU, network, custom metrics)
- **Amazon EC2 Instances**: Web application servers running in private subnets across multiple AZs
- **Amazon CloudFront**: Content Delivery Network (CDN) for caching static content and improving global performance
- **AWS WAF**: Web Application Firewall integrated with CloudFront and ALB to protect against common web exploits

#### **Backend Tier (Data Layer)**
- **Amazon RDS Multi-AZ**: Primary database with synchronous replication to standby instance in different AZ for automatic failover
- **Amazon RDS Read Replicas**: Read-only replicas in additional AZs for read scaling and disaster recovery
- **Amazon ElastiCache**: In-memory caching layer (Redis/Memcached) to reduce database load and improve response times

#### **Security and Compliance**
- **AWS Identity and Access Management (IAM)**: Fine-grained access control with roles and policies
- **AWS Secrets Manager**: Secure storage and rotation of database credentials and API keys
- **AWS Key Management Service (KMS)**: Encryption key management for data at rest and in transit
- **AWS Shield Standard**: DDoS protection (advanced available)
- **VPC Security Groups**: Stateful firewall rules restricting network access
- **Network ACLs**: Additional network-level security controls

#### **Monitoring and Operations**
- **Amazon CloudWatch**: Comprehensive monitoring, logging, and alerting
- **AWS CloudTrail**: Audit logging of API calls for security and compliance
- **AWS Systems Manager**: Operational insights, patch management, and automation
- **Amazon S3**: Storage for application logs, backups, and static assets

#### **Backup and Disaster Recovery**
- **AWS Backup**: Automated backup service for EC2, RDS, and other resources
- **Amazon S3**: Backup storage with versioning and lifecycle policies
- **RDS Automated Backups**: Point-in-time recovery and automated snapshots
- **Cross-Region Replication**: Optional disaster recovery to secondary region

#### **Cost Optimization**
- **Reserved Instances**: Cost savings for steady-state workloads (RDS, EC2)
- **Spot Instances**: Cost-effective compute for non-critical, fault-tolerant workloads
- **AWS Cost Explorer**: Cost analysis and optimization recommendations
- **AWS Budgets**: Cost alerts and spending limits

### WAF Pillar Alignment

| Pillar | How Architecture Addresses It |
|--------|------------------------------|
| **Operational Excellence** | CloudWatch monitoring, Systems Manager automation, CloudFormation IaC, automated backups, comprehensive logging |
| **Security** | Multi-layer security (WAF, Shield, security groups, IAM, encryption), Secrets Manager, KMS, CloudTrail audit logging |
| **Reliability** | Multi-AZ deployment, ALB health checks, Auto Scaling, RDS Multi-AZ failover, automated backups, disaster recovery |
| **Performance Efficiency** | CloudFront CDN, ElastiCache caching, RDS read replicas, Auto Scaling, right-sized instances |
| **Cost Optimization** | Reserved Instances, Spot Instances, managed services reducing operational overhead, cost monitoring and budgets |

### Architecture Diagram

See `architecture.drawio` for the detailed visual representation of this architecture.

---

## Reflection

Initially, I approached this assessment as a technical exercise: design the architecture, evaluate against the WAF pillars, document the CAF perspectives. But working through the CAF analysis revealed something important: the People and Governance gaps were actually bigger risks than the technical architecture itself.

The ops team's lack of cloud experience fundamentally changed my architecture decisions. I found myself choosing more managed services (RDS Multi-AZ instead of self-managed PostgreSQL, NAT Gateway instead of NAT instances) than I initially planned. The extra cost (~$50/month) seemed like a trade-off until I realized it was essential. A small team can't support extensive self-managed infrastructure while learning cloud fundamentals. This shifted my thinking from "what's cheapest" to "what's sustainable given our constraints."

What surprised me was how cost optimization wasn't just about instance types or Reserved Instances. Using managed services reduced operational overhead enough to justify their premium, especially given the team size. The real cost savings come from eliminating hardware refresh cycles ($60K every 3-4 years) and reducing manual operations, not just compute pricing. This was a valuable lesson: total cost of ownership matters more than individual service costs.

The WAF evaluation forced me to prioritize. Not everything can be Phase 1: security and reliability are non-negotiable for production, but performance optimizations like read replicas can wait. Adding Priority and Phase columns to the WAF table helped me think through what's critical now versus what can be optimized later. This prioritization framework will be useful for future architecture decisions.

If I were doing this migration again, I'd start with a smaller pilot: single AZ, basic monitoring, core functionality. This would build team confidence before committing to full multi-AZ production. The architecture is sound, but organizational readiness matters more than I initially appreciated. The team needs time to learn, make mistakes in a safe environment, and build operational muscle memory before handling production workloads.

The CAF perspectives, especially People and Governance, highlighted that successful cloud adoption is as much about organizational change as it is about technology. You can have the best architecture in the world, but if the team doesn't understand it or can't operate it, it won't succeed. This assessment reinforced that cloud architecture isn't just about AWS services. It's about designing solutions that fit the organization's capabilities, constraints, and culture.

---

## References

- AWS Well-Architected Framework: https://aws.amazon.com/architecture/well-architected/
- AWS Cloud Adoption Framework: https://aws.amazon.com/cloud-adoption-framework/
- AWS Architecture Center: https://aws.amazon.com/architecture/
- AWS Well-Architected Tool: https://aws.amazon.com/well-architected-tool/
