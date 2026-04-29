## Week 2: Core Infrastructure

**Date:** 16/03/2026 - 22/03/2026  
**Total Time:** 32 hours (4.5 working days)

### Week 2 Objectives:

* **Database Deployment:** Create RDS MySQL instance, configure backup, setup security
* **Load Balancing:** Create Application Load Balancer, configure target groups, listener
* **Team Support:** Help team fix RDS connection issues, debug problems
* **Event Participation:** AWS Community Day to update new features, form Lexi ideas
* **Advanced Monitoring:** Create CloudWatch custom metrics, build dashboard
* **Auto Scaling:** Configure Auto Scaling Groups, scaling policies
* **Draft Proposal:** Start drafting proposal for Lexi project

### Work Content:

| Day | Task | Start Date | End Date | Status | References |
| --- | --- | --- | --- | --- | --- |
| **Monday** | **Deploy RDS Database** (6h) <br> - Create RDS instance: MySQL 8.0, db.t3.micro, multi-AZ <br> - Configure RDS backup: 7 days retention, backup window <br> - Configure RDS security: Security group, parameter group <br> - Create database, user, password <br> - Test connection: MySQL client, test connection | 16/03/2026 | 16/03/2026 | ✅ Completed | [Amazon RDS](https://docs.aws.amazon.com/rds/)<br>[RDS Best Practices](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_BestPractices.html) |
| **Tuesday** | **Create Application Load Balancer** (4h) <br> - Create ALB: public subnets <br> - Configure target groups: HTTP:80, health check <br> - Configure listener: Port 80 → target group <br> - Test ALB: Test load balancing | 17/03/2026 | 17/03/2026 | ✅ Completed | [Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/)<br>[Target Groups](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-target-groups.html) |
| **Wednesday** | **Team Support & Event Participation** (5h) <br> - Support team fix RDS issues: Debug connection issues <br> - Participate in AWS Community Day: Networking, Lexi ideas <br> - Document ideas from event | 18/03/2026 | 18/03/2026 | ✅ Completed | [AWS Community](https://aws.amazon.com/developer/community/) |
| **Thursday** | **Configure CloudWatch Metrics & Dashboard** (5h) <br> - Create CloudWatch Custom Metrics: CPU, Memory, Disk <br> - Build CloudWatch Dashboard: RDS, ALB, EC2 metrics <br> - Configure alarms: RDS CPU > 80%, ALB latency > 1s | 19/03/2026 | 19/03/2026 | ✅ Completed | [CloudWatch Metrics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/working_with_metrics.html)<br>[CloudWatch Dashboards](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Dashboards.html) |
| **Friday** | **Configure Auto Scaling** (5h) <br> - Create Auto Scaling Groups: Launch template, min 1, max 3 <br> - Create Scaling Policies: CPU-based (target 70%), scale up/down <br> - Test Auto Scaling: Trigger scaling, verify behavior | 20/03/2026 | 20/03/2026 | ✅ Completed | [Auto Scaling Groups](https://docs.aws.amazon.com/autoscaling/ec2/userguide/auto-scaling-groups.html)<br>[Scaling Policies](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scaling-target-tracking.html) |
| **Saturday** | **Testing & Documentation** (2h) <br> - Test Load Balancer: Test traffic distribution <br> - Test Auto Scaling: Verify scaling behavior <br> - Document configuration | 21/03/2026 | 21/03/2026 | ✅ Completed | [AWS Documentation](https://docs.aws.amazon.com/) |
| **Sunday** | **Summary & Week 3 Preparation** (2h) <br> - Review Week 2 checklist <br> - Document issues & lessons learned <br> - Prepare resources for Week 3 <br> - Update documentation | 22/03/2026 | 22/03/2026 | ✅ Completed | [AWS Well-Architected](https://aws.amazon.com/architecture/well-architected/) |

### 🎓 AWS Services Learned:

| Service | Purpose | Result |
|---------|---------|--------|
| **RDS** | Relational database | ✅ MySQL instance |
| **Load Balancer** | Load balancing | ✅ ALB + Target Groups |
| **Auto Scaling** | Auto scaling | ✅ Scaling Groups |
| **CloudWatch** | Monitoring | ✅ Metrics + Dashboard |
| **EC2** | Virtual servers | ✅ Web server |

### Results:

* **Database Deployment:**
  * ✅ RDS MySQL instance created (db.t3.micro, multi-AZ)
  * ✅ RDS backup configured (7 days retention)
  * ✅ RDS security configured (Security group, parameter group)
  * ✅ Database, user, password created
  * ✅ RDS connection tested successfully

* **Load Balancing & High Availability:**
  * ✅ Application Load Balancer created
  * ✅ Target Groups configured (HTTP:80, health check)
  * ✅ Listener configured (Port 80 → target group)
  * ✅ Load Balancer tested successfully

* **Team Support & Event:**
  * ✅ Team supported fixing RDS issues
  * ✅ Participated in AWS Community Day
  * ✅ Lexi ideas formed from event

* **Monitoring & Observability:**
  * ✅ CloudWatch Custom Metrics created (CPU, Memory, Disk)
  * ✅ CloudWatch Dashboard built (RDS, ALB, EC2 metrics)
  * ✅ Alarms configured (RDS CPU > 80%, ALB latency > 1s)

* **Auto Scaling:**
  * ✅ Auto Scaling Groups created (min 1, max 3)
  * ✅ Scaling Policies configured (CPU-based, target 70%)
  * ✅ Auto Scaling tested successfully

### Lessons Learned:

* **Lesson 1: RDS vs DynamoDB** - RDS is relational database, requires management, high cost. DynamoDB is NoSQL, auto-scaling, pay-per-request. For Lexi, DynamoDB is better choice due to auto-scaling needs. Solution: Use DynamoDB for learning data, RDS for user data. Result: Flexible database architecture, optimized cost.

* **Lesson 2: Load Balancer & Auto Scaling** - Load Balancer distributes traffic, Auto Scaling automatically scales. Combining both creates high availability. For Lexi, API Gateway auto-scales. Solution: Use API Gateway + Lambda for backend. Result: Backend has automatic scaling capability.

* **Lesson 3: CloudWatch Metrics & Dashboards** - Real-time monitoring, automatic alerts. Create custom metrics to track business metrics. Solution: Create dashboard for each team (Frontend, Backend, DevOps). Result: Full system visibility.

* **Lesson 4: AWS Well-Architected Framework** - 6 Pillars: Operational Excellence, Security, Reliability, Performance, Cost, Sustainability. Reliability: Multi-AZ, Auto Scaling. Performance: Load Balancer, Caching. Cost: RDS vs DynamoDB trade-off. Solution: Apply framework to Lexi design. Result: Lexi has solid architecture.

### Week 3 Plan:

* **AWS Security:** Learn Cognito, Identity Center, KMS, Security Hub
* **IAM Policies:** Research IAM policies, permission boundaries, geographic limits
* **Security Hub:** Activate AWS Security Hub, setup security baseline
* **Draft Proposal:** Continue drafting Lexi project proposal
* **Explore Lambda:** Discover AWS Lambda, API Gateway for backend

---

## 📊 Week 2 Statistics:

| Criteria | Value |
|----------|-------|
| **Total Time** | 32 hours |
| **Working Days** | 7 days |
| **AWS Services** | 5 services |
| **Activities** | 20+ activities |
| **Feasibility** | ✅ 95% |

---

**Updated:** 29/04/2026  
**Status:** ✅ Completed
