---
title : "Prepare the Lexi frontend environment"
date : 2026-04-21 
weight : 1 
chapter : false
pre : " <b> 4.4.1 </b> "
---

This step brings `lexi-fe` into a state where it can talk to the deployed backend. These values come directly from the backend deployment outputs, so they must be configured correctly before the auth and profile flows can work.

1. Configure the environment variables for the API URL, Cognito User Pool ID, and Cognito App Client ID.
2. Install the frontend dependencies.
3. Start the development server and confirm that the application loads correctly.

```
pnpm install
pnpm dev
```

#### Suggested environment variables
```
NEXT_PUBLIC_API_URL=https://<api-url>
NEXT_PUBLIC_USER_POOL_ID=<user-pool-id>
NEXT_PUBLIC_USER_POOL_CLIENT_ID=<client-id>
```

#### Section summary
This step prepares `lexi-fe` so it can talk to the deployed backend and display the real application data.