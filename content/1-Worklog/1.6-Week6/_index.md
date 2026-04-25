### Week 6 Objectives

* Initialize the Lexi frontend with Next.js App Router, React 19, Tailwind CSS v4, and React Query.
* Separate the public, auth, app, and admin routes clearly.
* Connect the frontend to backend outputs and verify the first access flow.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | - Initialize the `lexi-fe` project <br>&emsp; + Install dependencies and confirm the Next.js App Router structure <br>&emsp; + Normalize dev/build scripts so local development runs reliably | 05/03/2026 | 05/03/2026 | [Next.js](https://nextjs.org/) |
| 2 | - Set up route groups <br>&emsp; + Create public pages, auth pages, and the protected app shell <br>&emsp; + Configure separate layouts so the app can scale later | 06/03/2026 | 06/03/2026 | - |
| 3 | - Sync environment variables <br>&emsp; + Wire `NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_WS_URL`, and the Cognito variables <br>&emsp; + Verify the frontend reads the sandbox backend outputs correctly | 07/03/2026 | 07/03/2026 | - |
| 4 | - Build the dashboard shell <br>&emsp; + Create the dashboard frame, sidebar/nav, and shared components <br>&emsp; + Prepare slots for learn, flashcards, profile, and speaking session | 09/03/2026 | 09/03/2026 | - |
| 5 | - Check the main access flows <br>&emsp; + Confirm public pages stay open while the app shell requires sign-in <br>&emsp; + Test post-login redirects and fallback behavior when env values are missing | 10/03/2026 | 10/03/2026 | - |
| 6 | - Local smoke test <br>&emsp; + Run the frontend together with the backend sandbox to validate the real connection <br>&emsp; + Record any route or env mismatch issues | 11/03/2026 | 11/03/2026 | - |

### Week 6 Achievements

* **Frontend Foundation:**
  * `lexi-fe` was initialized with the App Router structure, with clear route groups for public, auth, and protected app flows.

* **Backend Connectivity:**
  * The frontend can read backend outputs through environment variables and is ready to call the real API / WebSocket endpoints.

* **UI Shell:**
  * The dashboard shell and shared components were enough to continue building Lexi's core learning flows.

### Challenges & Lessons

* **Challenges:**
  * Mismatches between local environment variables and backend outputs can break the auth flow from the start.
* **Solution:**
  * Check each `NEXT_PUBLIC_*` variable and test each route separately before wiring the whole flow together.
* **Lessons Learned:**
  * For a web app like Lexi, route structure and env contract must be clear before diving into detailed UI work.

### Next Week Plan

* Finish login and logout flows with Cognito.
* Stabilize token handling and route guards.
* Start security testing for the auth flow.
