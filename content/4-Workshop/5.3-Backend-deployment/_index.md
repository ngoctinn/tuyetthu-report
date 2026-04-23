---
title : "Lexi backend deployment"
date : 2026-04-21 
weight : 3 
chapter : false
pre : " <b> 4.3. </b> "
---

#### Lexi backend overview
The Lexi backend is the technical core of the system. It is responsible for authentication, profile data, and API access, and it is organized with AWS SAM so business logic stays separated from AWS infrastructure. This section explains how the deployed backend produces the outputs needed for frontend integration, and it includes:
- A database module for DynamoDB.
- An auth module for Amazon Cognito.
- A central API Gateway.
- Lambda functions for `GET /profile` and `PATCH /profile`.

The backend exposes a clean API surface that the Next.js frontend can consume without exposing internal implementation details. This is the point where the backend design becomes a real contract for the application.

After this step, Lexi has the key outputs needed for the frontend, including the API URL, UserPoolId, and UserPoolClientId.

This section follows the real delivery sequence: first provision the infrastructure, then deploy the stack, then test the endpoints, and finally save the outputs that unlock frontend integration.

#### Why this step matters
Without this backend layer, the frontend would only have mock data. The deployment step creates the real contract between auth, profile storage, and the application shell.

#### Content

- [Deploy the backend stack](5.3.1-deploy-backend-stack/)
- [Test the backend APIs](5.3.2-test-backend-api/)