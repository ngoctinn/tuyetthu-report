# Lexi Platform

## MVP web app for English speaking practice with AI, flashcards and progress tracking

### 1. Project Summary

Lexi is an MVP web app for English learning that is split into three clear parts: `lexi-be` is the backend built with AWS SAM and Python 3.12, `lexi-fe` is the frontend built with Next.js App Router, React 19 and Tailwind CSS v4, and `lexi-report` is the Hugo-based report site.

The current user journey follows public marketing -> auth -> protected app shell -> onboarding guard -> dashboard. At this stage, auth and profile are connected to the real backend, speaking uses a dedicated WebSocket path, and some internal screens still remain mock-first so local development stays stable while the product is being completed.
title: "Lexi Proposal"
date: 2026-04-21
weight: 1
chapter: false
---

# Lexi Proposal

## Internship period: 09/03/2026 to 02/05/2026

### 1. Project Proposal

Lexi is proposed as an MVP web app for English speaking practice with AI, flashcards and progress tracking. The project is designed to connect learning content, user progress and realtime speaking into one consistent experience.

### 2. Problem Statement

English learners often need a system that remembers learning state, supports live speaking practice, and keeps the experience consistent across login, profile and dashboard screens. When the frontend, backend and learning data are disconnected, the product becomes hard to use and hard to extend.

### 3. Proposed Solution

Lexi addresses the problem with three coordinated parts:

- `lexi-be`: AWS SAM, Python 3.12, Cognito, API Gateway, WebSocket API, DynamoDB and S3.
- `lexi-fe`: Next.js App Router, React 19, Tailwind CSS v4 and React Query.
- `lexi-report`: Hugo-based bilingual documentation that records the project clearly.

### 4. Scope

The proposal covers these areas:

- Sign-in and authentication
- Profile and onboarding
- Dashboard and progress tracking
- Vocabulary and flashcards
- Speaking session over WebSocket
- Admin or seed data used for internal testing
- Report documentation for the internship

### 5. Success Criteria

The proposal is successful when:

- backend outputs are available for the frontend to consume
- protected routes stay behind authentication
- speaking has a real realtime path or a clearly marked fallback
- the report shows the project in a clear bilingual structure

### 6. Development Direction

The work will move from access foundation to user data, then learning and speaking, and finally stabilization and handover. This keeps the MVP focused while leaving room for future expansion.

### 7. Expected Deliverables

- Verified backend outputs for `lexi-fe`
- Frontend env vars for API, auth and WebSocket access
- Bilingual report pages that document the project clearly
**Realtime speaking** — Speaking uses a separate WebSocket path instead of forcing everything through REST, which makes the conversation flow and streaming feedback more natural in the UX.
