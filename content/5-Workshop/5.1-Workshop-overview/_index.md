---
title : "Introduction"
date : 2024-01-01 
weight : 1 
chapter : false
pre : " <b> 5.1. </b> "
---

#### Lexi workshop goals
+ Understand how the Lexi backend and frontend are separated.
+ Review how the API Gateway, Lambda, Cognito, and DynamoDB pieces fit together.
+ Validate that the frontend can call backend APIs in a simple and predictable way.

#### Workshop overview
In this workshop, the Lexi project is reviewed as a full-stack application.
+ **`lexi-be`** represents the backend layer deployed with AWS SAM.
+ **`lexi-fe`** represents the frontend layer built with Next.js and React.
+ The integration flow starts from the UI, passes through API Gateway, and reaches Lambda and DynamoDB through authenticated access.

This workshop is used to explain how the project was assembled during the internship and why the chosen AWS services are suitable for a small but real product.

The report does not need a separate workshop diagram here because the main focus is the integration flow between the backend and frontend.