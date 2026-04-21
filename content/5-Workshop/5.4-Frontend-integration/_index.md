---
title : "Lexi frontend integration"
date : 2026-04-21 
weight : 4 
chapter : false
pre : " <b> 4.4. </b> "
---

#### Lexi frontend overview
The frontend part of Lexi is built with Next.js and React. It consumes backend outputs, handles authentication, and presents the main screens inside a protected application shell.

The frontend is responsible for:
- Loading the backend outputs from environment variables.
- Handling user authentication.
- Displaying the learner dashboard and profile information.
- Sending updates back to the backend.

#### Content

- [Prepare the Lexi frontend environment](5.4.1-prepare/)
- [Connect authentication and app layout](5.4.2-connect-authentication-and-app-layout/)
- [Verify the Lexi frontend to API flow](5.4.3-verify-frontend-api-flow/)
- [End-to-end browser check](5.4.4-end-to-end-browser-check/)

This step turns the frontend into the main application area for Lexi instead of a standalone interface.