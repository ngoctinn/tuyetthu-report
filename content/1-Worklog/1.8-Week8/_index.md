### Week 8 Objectives

* Build Lexi's core learning screens.
* Integrate the speaking session over WebSocket.
* Improve the dashboard and the remaining UI states.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | - Build the Dashboard / Learn screens <br>&emsp; + Create the content shell for the main learning flows <br>&emsp; + Group shared components for the internal pages | 19/03/2026 | 19/03/2026 | - |
| 2 | - Create the Vocabulary / Flashcards state <br>&emsp; + Scaffold sample data and interaction state for vocabulary <br>&emsp; + Keep the UI stable while the backend still lacks full live data | 20/03/2026 | 20/03/2026 | - |
| 3 | - Integrate the speaking session <br>&emsp; + Wire the WebSocket hook into the realtime speaking flow <br>&emsp; + Check the mock fallback when WebSocket is not ready | 21/03/2026 | 21/03/2026 | [WebSocket API](https://docs.aws.amazon.com/apigateway/latest/developerguide/websocket-api.html) |
| 4 | - Connect profile and onboarding <br>&emsp; + Make sure user data renders correctly in the app shell <br>&emsp; + Review the places that still need backend fetches | 23/03/2026 | 23/03/2026 | - |
| 5 | - Improve UI/UX <br>&emsp; + Refine empty, loading, and error states <br>&emsp; + Align language, spacing, and hierarchy across the screens | 24/03/2026 | 24/03/2026 | - |
| 6 | - End-of-week integration check <br>&emsp; + Run the full dashboard, learn, and speaking flows <br>&emsp; + Record the remaining items before QA | 25/03/2026 | 25/03/2026 | - |

### Week 8 Achievements

* **Core Learning Flow:**
  * Dashboard, vocabulary, flashcards, and speaking session now have a clear working structure ready for expansion.

* **Realtime Path:**
  * The WebSocket speaking flow is wired into the frontend and has a fallback when the environment is incomplete.

* **Stable UI Experience:**
  * Loading, error, and empty states were standardized so the learning flow does not feel broken.

### Challenges & Lessons

* **Challenges:**
  * The realtime path and the mock fallback both need to stay available so local development does not stall.
* **Lessons Learned:**
  * For Lexi, a good learning screen needs both correct data and smooth, consistent UI states.

### Next Week Plan

* Test the learn, profile, and speaking flows end-to-end.
* Review the UX of internal screens.
* Check the security of the auth and WebSocket endpoints.
