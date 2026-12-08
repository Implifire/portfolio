# Client package page with an AI help chat

**Type:** Per-client web hub | **Role:** Design, full-stack build | **Status:** Live for one client, behind a login

## Problem
Sending a client a long PDF proposal means they read page one and nothing else. I wanted the proposal to be a living page: the plan, the creative, the calendar, and a place to ask questions, all in one link.

## What I built
A login-gated hub for a commercial ice equipment company.
- **Sign-in** with personal accounts, invite links and password reset, plus an access code option
- **Permissions** so each person only opens what they are allowed to see
- **Admin user management**
- **Help chat** that answers questions about the plan and the page and hands requests to a human-supervised agent, with photo attach
- **Content gallery** and short-video reel player
- **Calendar** view of planned content
- **Installable PWA with web push** for the client's phone

## Stack
Static pages with Vercel Edge middleware that enforces the session, serverless functions for auth, chat, gallery and push, signed cookies, private Blob storage, web-push, transactional email, rate limiting.

## Engineering notes
- Middleware allow-lists only the public routes (sign-in, invite, reset and PWA assets); everything else needs a valid signed session and the right permission
- Push uses VAPID keys held as secrets, a protected send endpoint with a dry-run default, and one subscription per browser
- The chat agent is scoped: it may answer questions and edit the page the client is on, and it does not build new work from chat requests

## Outcome
A proposal that works as a conversation. The page is private to the client, so there is no public link.
