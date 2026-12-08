# Retail services app with an agent-answered job queue

**Type:** Multi-tenant web app | **Role:** Architecture and build | **Status:** Private beta

## Problem
A start-up selling local-presence services to retail stores needed one place for owners and sales reps to sign in, onboard and ask questions, with AI help that is accurate, reviewable and cheap to run.

## What I built
- Owner and rep accounts with invites, password reset and role permissions
- Guided onboarding that collects store details and produces a tailored recommendation
- An **AI job queue**: each AI step is saved as a pending job, answered by a back-end agent, and shown back to the user. The app never needs an AI provider key of its own
- Usage metering and a pricing module so costs can be tracked per account
- An activity digest for the owner, web push and installable PWA support
- Jobs are claimed with create-if-absent markers and updated with compare-and-swap, so concurrent requests cannot lose a job

## Stack
Vercel serverless functions, Vercel Blob as the data store, signed session cookies, transactional email, web push, a local logic-test harness and scripted end-to-end tests with a safe cleanup script.

## Outcome
A working private beta. It is a start-up's internal product, so there is no public link, screenshots or business data here.
