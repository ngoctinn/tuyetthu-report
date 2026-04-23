---
title : "Lexi workshop overview"
date : 2026-04-21 
weight : 1 
chapter : false
pre : " <b> 4.1. </b> "
---

#### Lexi workshop goals
- Record how the backend, frontend, authentication, profile, and report pieces connect in one project.
- Clarify what each workshop step produced for Lexi.
- Show the path from environment setup, backend deployment, and frontend integration to end-to-end browser verification.

#### Workshop overview
This workshop is not a detached AWS lab. It describes how Lexi was assembled into a full-stack application with authentication, profile data, and a synchronized user interface.
- **`lexi-be`** represents the backend layer deployed with AWS SAM.
- **`lexi-fe`** represents the frontend layer built with Next.js and React.
- The integration flow starts from the UI, passes through API Gateway, and reaches Lambda and DynamoDB through authenticated access.

This workshop explains how the project was stitched together during the internship, why the chosen AWS services fit a small but real product, and what each step contributed to the final report.

The overall architecture is covered elsewhere; this section focuses on the delivery, verification, and handover path.

The chapter is intentionally practical: each later section is meant to show what was prepared, what was deployed, and what was verified before moving to the next step.