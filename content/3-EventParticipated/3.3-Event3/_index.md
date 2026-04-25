# AWS Cloud Mastery 2

**Date:** April 4, 2026
**Location:** Hall A - FPT University HCMC, Ho Chi Minh City
**Role:** Attendee (FCJ Cloud Intern - Team NeuraX)

## Event Description

"Cloud Mastery 2" was a technical knowledge-sharing meetup for cloud and software engineering topics, bringing together FCJ community members. The event focused on system deployment, performance optimization with modern programming languages, and infrastructure automation through Infrastructure as Code (IaC) tools.

## Main Activities

The event was divided into 3 technical sessions:

**Session 1: Container Orchestration & Kubernetes**
Introduced the path from Docker and Docker Compose to Kubernetes in enterprise systems. The session went deep into K8s structure (Control Plane, Worker Node, Pod, ConfigMap, Secret) and compared the tradeoff between using managed Amazon EKS (less operational work, more flexibility) and self-hosted Kubernetes (more complex, but potentially cheaper).

**Session 2: Functional Programming with Elixir & IoT Applications**  
Presented Elixir and the BEAM VM, whose strengths are concurrency and fault tolerance. The talk demonstrated thousands of independent lightweight processes with minimal CPU usage, plus a real-world demo in a Smart Greenhouse project using MQTT.

**Session 3: Infrastructure as Code (IaC) Tools**  
Compared three major IaC tools: AWS CloudFormation (YAML/JSON templates), AWS CDK (developer-friendly programming-language constructs), and Terraform (multi-cloud, HCL-based state management). The session included a demo of hosting a static S3 website with Terraform plus LocalStack on a local machine.

## Outcomes

- Better understanding of Kubernetes architecture: I could see when Docker stops being enough and when Kubernetes becomes the right next step. It also became clear that Amazon EKS is the best fit for teams that do not want to run a very complex self-managed platform.
- Elixir in distributed systems: I understood the "let it crash" philosophy and the power of supervisor processes, which let IoT backends recover quickly without taking down the entire server.
- Choosing the right IaC tool: I could clearly separate CloudFormation, CDK (language-native developer ergonomics), and Terraform (strong multi-cloud and state management).
- The IaC and deployment comparisons made it easier to keep Lexi simple with Next.js and AWS SAM instead of moving too early to a container-heavy architecture.
- Safe infrastructure workflow: I understood why plan/validation should happen before apply in Terraform, why state files and secrets must stay out of GitHub, and why module boundaries matter for reuse.
