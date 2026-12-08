# Pad Scout: site selection for ice vending operators

**Type:** Productized service plus demo tool | **Role:** Research, product design, build | **Status:** Demo mode with sample data

## Problem
Owners and buyers of ice vending machines lose money on bad locations. "Where do I put this machine?" is the highest-leverage decision and usually gets made on gut feel.

## What I built
- A scoring model across five pillars: traffic, ingress and egress, complementary demand, competition and density, and feasibility
- A go, hold or kill recommendation with confidence levels for remote versus in-person review
- Landlord outreach and lease negotiation playbooks so a scored site can become a signed pad
- A demo web app: score an address, generate a report, and view sample markets
- Brand-agnostic by design: it sells site outcomes, not equipment

## Honest status
Default weights and thresholds are labeled as assumptions in the app and docs and need field calibration. The demo uses fictional sample markets only.

## Stack
Single-page web app on Vercel, structured scoring rubric, report generator, markdown playbooks and offer docs.

## Live
[pad-scout.vercel.app](https://pad-scout.vercel.app) (demo mode)

## Screenshot
![Pad Scout demo](../screenshots/pad-scout-desktop.png)
