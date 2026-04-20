---
title : "Backend architecture and deployment"
date : 2024-01-01 
weight : 3 
chapter : false
pre : " <b> 4.3. </b> "
---

#### Lexi backend overview
The Lexi backend is responsible for authentication, profile data, and API access. It is organized with AWS SAM and includes:
- A database module for DynamoDB.
- An auth module for Amazon Cognito.
- A central API Gateway.
- Lambda functions for `GET /profile` and `PATCH /profile`.

The backend exposes a clean API surface that the Next.js frontend can consume without exposing internal implementation details.

#### Content

- [Deploy the backend stack](5.3.1-create-gwe/)
- [Test the backend APIs](5.3.2-test-gwe/)