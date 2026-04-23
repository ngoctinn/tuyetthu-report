---
title : "Verify the Lexi backend APIs"
date : 2026-04-21 
weight : 2 
chapter : false
pre : " <b> 4.3.2 </b> "
---

#### Test the profile API
After the backend is deployed, verify that the profile endpoints work correctly in the Lexi flow.

This test confirms that the API does more than respond: it also follows the intended data path in the system, where the authenticated user request passes through API Gateway and Lambda and persists into DynamoDB.

1. Send an authenticated request to `GET /profile` and confirm that the API returns the current user profile.
2. Send an authenticated request to `PATCH /profile` to update a profile field such as display name or learning preference.
3. Check the backend logs and DynamoDB table to confirm that the change is persisted.
4. Try the same request without a valid token and confirm that the request is rejected.

```
curl -H "Authorization: Bearer <token>" https://<api-url>/profile
curl -X PATCH -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{"displayName":"Nguyen Van A"}' https://<api-url>/profile
```

#### Section summary
These checks confirm that Lexi backend endpoints are secure and that profile data flows correctly through API Gateway, Lambda, and DynamoDB as expected.