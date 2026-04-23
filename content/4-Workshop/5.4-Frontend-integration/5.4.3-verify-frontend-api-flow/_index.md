---
title : "Verify the Lexi frontend to API flow"
date : 2026-04-21 
weight : 3 
chapter : false
pre : " <b> 4.4.3 </b> "
---

#### Verify the integration
Once the frontend is connected, verify that it can read and update data through the backend.

1. Sign in using the Cognito flow.
2. Open the profile page and request the current profile data.
3. Update a profile field and submit the change.
4. Confirm that the updated value is shown in the UI after the request succeeds.
5. Check that failed requests show a clear error message.

#### Example flow
```
GET /profile
PATCH /profile
```

#### Section summary
This step confirms that the frontend and backend communicate correctly and that Lexi behaves like one complete application.