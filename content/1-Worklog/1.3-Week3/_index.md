### Week 3 Objectives

* Complete Module 5: security service theory (Cognito, Identity Center, KMS, Security Hub).
* Practice IAM policies, permission boundaries, and geographic restrictions in depth.
* Enable AWS Security Hub and establish the first security baseline.
* Prepare the foundation for Lexi's auth and access control layer.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1-2 | - Lab 25: Amazon FSx File System <br>&emsp; + Fix the old Lambda runtime (upgrade nodejs12.x -> nodejs20.x) <br>&emsp; + Set throughput quotas and alerts in CloudWatch (up to 400MB) <br> - Learn the Shared Responsibility model | 03/02/2026 | 04/02/2026 | [Lab 25](https://000025.awsstudygroup.com/) |
| 3 | - Module 5 theory: Amazon Cognito, Identity Center (SSO), AWS KMS, Security Hub <br> - Lab 14: Import an external VM as an AMI (Kernel issue on Ubuntu 24.04, so we fell back to Ubuntu 22.04) | 05/02/2026 | 05/02/2026 | [Lab 14 Part 1](https://000014.awsstudygroup.com/) |
| 4 | - Lab 14: Export EC2 back to an .OVA file <br> - Lab 18: Enable AWS Security Hub and review with AWS Config | 06/02/2026 | 06/02/2026 | [Lab 14 Part 2](https://000014.awsstudygroup.com/) <br> [Lab 18](https://000018.awsstudygroup.com/) |
| 5 | - Lab 22: Write a Lambda to auto-check tags for EC2 on/off <br> - Lab 28/30: Enforce IAM rules so actions are only allowed in `ap-southeast-1` <br> - Lab 18 Report: Security score reached 85% (heavily penalized because an IAM user still had admin rights) <br> - Lab 33: Manage KMS keys | 07/02/2026 | 07/02/2026 | [Lab 22](https://000022.awsstudygroup.com/) <br> [Lab 28](https://000028.awsstudygroup.com/) <br> [Lab 30](https://000030.awsstudygroup.com/) <br> [Lab 33](https://000033.awsstudygroup.com/) |
| 6 | - Lab 44: Restrict role time and IP access <br> - Lab 48: Remove access keys and use IAM Roles directly from EC2 to access S3 <br> - Microsoft workload: Fix AD issues and remove the emergency volume from EC2 | 09/02/2026 | 09/02/2026 | [Lab 44](https://000044.awsstudygroup.com/) <br> [Lab 48](https://000048.awsstudygroup.com/) |

### Week 3 Achievements

* **Runtime Modernization:**
  * Debugged and fixed the Lambda source code (nodejs12.x -> nodejs20.x) to complete Lab 25 (Amazon FSx).

* **Access Control Guardrails:**
  * Strictly limited actions to `ap-southeast-1` (Labs 28/30).
  * Removed access keys entirely and switched to IAM instance profiles (Lab 48).
  * Restricted role access by time and IP (Lab 44).

* **Security Review:**
  * Enabled AWS Security Hub (Lab 18), reached an 85% security score, and identified the areas that still needed to be tightened for Lexi's auth layer.

### Challenges & Lessons

* **Challenges:**
  * VM Import/Export (Lab 14) failed on Ubuntu 24.04 because of an incompatible kernel, so we had to fall back to Ubuntu 22.04 LTS.
  * We were warned that enabling AWS Organizations would remove Free Tier eligibility, so Lab 12 (SCPs) was skipped to protect the team budget.
* **Lessons Learned:**
  * Security Hub reflects the real security posture — Least Privilege is a continuous discipline, not a default setting.
  * Always check kernel compatibility before importing a VM, and check the Free Tier impact before enabling organization-level services.

### Next Week Plan

* Study AWS WAF, CloudFront, Route 53, and Amazon Bedrock.
* Prepare the security and networking foundation for Lexi.
