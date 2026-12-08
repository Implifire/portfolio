# SocialPro: multi-tenant social content app

**Type:** SaaS web app | **Role:** Product, design and full-stack build | **Status:** Live (early stage)

## Problem
Small local businesses know they should post consistently and never do. Agencies are expensive and generic tools still make the owner do the work. The goal was a workspace where a week of posts is drafted from the business's own photos and brand rules, and the owner just approves.

## What I built
A multi-tenant app where each business gets its own workspace.
- **Dashboard, Reviews, Generate, Schedule, Gallery, Reporting, Settings** sections
- **Approval queue** with an auto-approve option, so humans stay in the loop by default
- **Generate** runs that draft a week of posts from uploaded photos and a brand kit
- **Schedule** with calendar and list views and drag-to-reschedule
- **Gallery** with tags, folders, usage tracking and server-side image edits (crop to each platform size, text overlay, brand frame, logo)
- **Team seats** with single-use, expiring invite links and owner, admin, editor and viewer roles
- **Billing** with Stripe subscriptions and a one-time connect fee
- **Connection states** for 15 networks, shown honestly (connected, needs setup, not available)

## Stack
Next.js 15 (App Router) and React 19, bcrypt passwords with HMAC-signed httpOnly session cookies, per-request workspace membership checks, Vercel Blob as the pilot data store behind a small storage adapter that can switch to Postgres, sharp and opentype.js for image rendering, Stripe, AI image generation behind a feature flag.

## Engineering notes
- The workspace is derived only from the signed session cookie, never from a client-supplied ID
- Storage writes use ETag If-Match to avoid lost updates
- Rate limiting on generation and on sensitive routes
- AI features are switched off by default and gated by environment config

## Outcome
A working product I can demo end to end. I am not claiming customer numbers here.

## Live
[implifire-socialpro.vercel.app](https://implifire-socialpro.vercel.app) (landing page and sign-in)

## Screenshots
![SocialPro landing](../screenshots/socialpro-app-landing-desktop.png)
![SocialPro on mobile](../screenshots/socialpro-app-landing-mobile.png)
