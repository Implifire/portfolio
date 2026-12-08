# Business Score (preview): free website and Google profile check

**Type:** Lead-magnet tool | **Role:** Spec, build, QA | **Status:** Public preview, not linked from anywhere yet

## Problem
Cold outreach to local owners works better when the first thing they get is useful. A free check that shows where their online presence leaks customers gives a reason to talk.

## What I built
- A short guided check with questions tailored to nine industries
- A scored report with action items, why each matters, DIY steps and cited sources
- **A gate:** a teaser first, the full report after contact details and consent
- Extra care for regulated industries (medical, legal, real estate) with the right disclaimers and "facts only" language
- Privacy page, consent text, rate limits per visitor and noindex controls on the preview

## Stack
Static front end in vanilla JavaScript, Vercel serverless functions for scoring and lead capture, private Blob storage for leads and full reports, an end-to-end test script that runs against any base URL.

## Engineering notes
- Reports are stored server-side and only released after the gate
- Per-visitor daily caps hash the IP rather than storing it
- Copy went through a compliance review pass before launch
- Scores are labeled "self-reported" where we did not measure anything

## Live
[implifire-score-preview.vercel.app](https://implifire-score-preview.vercel.app)

## Screenshot
![Business Score preview](../screenshots/business-score-desktop.png)
