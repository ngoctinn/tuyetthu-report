---
title: "Workshop"
date: 2026-04-21
weight: 4
chapter: false
pre: " <b> 4. </b> "
---
{{% notice warning %}}
⚠️ **Note:** The information below is for reference purposes only. Please **do not copy verbatim** for your report, including this warning.
{{% /notice %}}

# Building and Integrating the Lexi Platform

#### Overview

This workshop documents the hands-on work done while building the Lexi internship project. The goal is to connect the backend and frontend components, verify the AWS serverless foundation, and make sure the application flow works end to end.

Rather than presenting a generic AWS lab, this section follows the same delivery order used in the project itself: setup first, backend deployment next, frontend integration after that, and finally access control and cleanup.

The workshop focuses on the main parts of Lexi:
- `lexi-be` as the AWS SAM backend
- `lexi-fe` as the Next.js frontend
- Amazon Cognito for authentication
- DynamoDB for profile data
- API Gateway and Lambda for backend access

During the workshop, the project is reviewed from the architecture level down to the implementation level so that the final application structure is easy to understand and explain in the report.

This workshop is included as a supporting AWS learning lab in the internship report. It helps reinforce core AWS networking and security concepts that were useful while working on the Lexi project.

Each section is kept intentionally small and practical so the reader can follow the path from environment preparation to final handover without losing the project context.

#### Content

1. [Workshop overview](5.1-Workshop-overview/)
2. [Project setup](5.2-Prerequisite/)
3. [Backend architecture](5.3-Backend-deployment/)
4. [Frontend integration](5.4-Frontend-integration/)
5. [Authentication and data access](5.5-Policy/)
6. [Cleanup and report notes](5.6-Cleanup/)