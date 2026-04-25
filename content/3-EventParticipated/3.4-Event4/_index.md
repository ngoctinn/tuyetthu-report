# AWS Cloud Mastery 3

**Date:** April 11, 2026
**Location:** Hall A - FPT University HCMC, Ho Chi Minh City
**Role:** Attendee (FCJ Cloud Intern - Team NeuraX)

## Event Description

"Cloud Mastery 3" was the final meetup in the Cloud Mastery series. The session focused in depth on AWS Networking and Security services, helping interns and developers build secure access control systems, optimize network infrastructure costs, and protect applications from external attacks.

## Main Activities

The event was divided into 3 technical sessions covering network infrastructure, identity and access management, and application firewalls:

**Session 1: VPC Networking - NAT Gateway, Security Group & NACL**  
Detailed analysis of network data flow, the ephemeral port allocation mechanism (1024–65535) of NAT Gateway, and the differences between Zonal and Regional NAT. Deep dive into Security Groups (Stateful, attached at the ENI network layer) versus Network ACLs (Stateless, attached at the Subnet layer, processed in ascending rule order).

**Session 2: IAM Deep Dive, SSO & SCP**
Focused on Identity and Access Management (IAM). Emphasized best practices such as least privilege, avoiding wildcard `*`, and enforcing MFA. Introduced AWS IAM Identity Center (formerly SSO) and distinguished Permission Boundaries from SCPs - Service Control Policies.

**Session 3: Application Security & AWS Firewalls**
Addressed the security challenge of scaling systems to prevent bot or DDoS attacks. Presented 4 core services: AWS WAF, AWS Shield, AWS Network Firewall, and AWS Firewall Manager.

## Outcomes

- **Multi-layer firewall setup:** Gained a clear understanding of how to combine Security Groups for host-level protection with Network ACLs for controlling subnet-level traffic.
- **Secure credentials management:** Minimized the creation and use of long-term access keys and shifted toward short-term credentials via STS and SSO.
- **Avoiding critical security leaks:** Understood the severity of committing `.env` files containing secret keys to GitHub.
- **Protecting scale costs:** Recognized that Auto Scaling without WAF and Shield in front can cause sudden cost spikes during application-layer attacks.
- These lessons applied directly to Lexi's route guard, token handling, least-privilege design, and the separation between frontend env values and backend secrets.
