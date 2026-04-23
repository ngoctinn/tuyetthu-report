---
title : "Connect authentication and app layout"
date : 2026-04-21 
weight : 2 
chapter : false
pre : " <b> 4.4.2 </b> "
---

In this step, the frontend layout and authentication flow are connected to the backend so the interface becomes Lexi's protected application shell.

This is where the public pages start transitioning into Lexi's protected area. Once the auth flow is wired correctly, the frontend can guide the user into the dashboard, profile, and learning screens instead of staying as a static interface.

1. Add the login and logout flow for Cognito.
2. Protect the pages that require a signed-in user.
3. Build the dashboard shell, navigation, and profile screen.
4. Use the shared API client to call the backend from the frontend.

The goal is to keep the UI simple and focused on English practice, while still reflecting a real product structure.

#### Section summary
This step turns the frontend into a usable application that can authenticate users and show the main Lexi interface, including the dashboard, navigation, and profile areas.