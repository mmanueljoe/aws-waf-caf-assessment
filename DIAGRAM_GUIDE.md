# Architecture Diagram Guide

## How to Read This Diagram

The diagram shows a **two-tier web application** deployed on AWS with high availability. Here's how to understand it:

### Top-to-Bottom Flow (Traffic Path)

1. **Internet** (top) - Users access your application
2. **CloudFront CDN** - Caches static content globally
3. **AWS WAF** - Protects against web attacks
4. **Application Load Balancer** - Distributes traffic across servers
5. **EC2 Web Servers** - Your application runs here (in both AZs)
6. **ElastiCache Redis** - Caches data to reduce database load
7. **RDS Database** - Stores your data (with backup in AZ2)

### Left-to-Right Structure

- **Left side**: `Availability Zone 1`
- **Right side**: `Availability Zone 2`
- The two AZs mirror each other so the application can keep running if one AZ has a problem.

### Color Coding

- **Light green boxes**: Public subnets (can receive internet-facing traffic)
- **Light yellow boxes**: Private subnets (application servers, no direct internet)
- **Light pink boxes**: Database subnets (most secure, no internet access)
- **Light blue container**: VPC (your entire network boundary)

### Key Components Explained

**Application Load Balancer (ALB)**
- Single ALB spans both Availability Zones
- Automatically sends traffic to healthy servers
- If one AZ fails, traffic goes to the other AZ

**EC2 Instances**
- Web servers running your application
- Auto Scaling Group adds/removes servers based on traffic
- Deployed in private subnets (more secure)

**ElastiCache Redis**
- Fast memory cache
- Reduces database queries
- Improves performance

**RDS Multi-AZ**
- Primary database in AZ1
- Standby database in AZ2 (automatic backup)
- If primary fails, standby takes over automatically

**NAT Gateway**
- Allows private servers to access internet (for updates)
- But blocks internet from accessing private servers

### Why Two Availability Zones?

If one data center has problems (power, network, etc.), your application keeps running from the other AZ. This provides **99.9% availability** instead of 99.5%.

### Security Layers

1. **WAF** - Blocks malicious web requests
2. **Public Subnets** - Only ALB and NAT Gateway (minimal exposure)
3. **Private Subnets** - Application servers (no direct internet)
4. **Database Subnets** - Most secure, only accessible from application servers

### AWS Services (Bottom)

These services work across the entire architecture:
- **CloudWatch**: Monitors everything
- **CloudTrail**: Logs all actions
- **IAM**: Controls who can access what
- **KMS**: Encrypts data
- And more...

## Quick Reference

**Question**: Where does user traffic go?
**Answer**: Internet → CloudFront → WAF → ALB → EC2 → ElastiCache → RDS

**Question**: What happens if AZ1 fails?
**Answer**: ALB automatically routes traffic to AZ2. RDS standby becomes primary.

**Question**: Why so many components?
**Answer**: Each component solves a specific problem:
- CloudFront = fast global access
- WAF = security
- ALB = load balancing and failover
- Auto Scaling = handles traffic spikes
- ElastiCache = performance
- Multi-AZ = high availability
