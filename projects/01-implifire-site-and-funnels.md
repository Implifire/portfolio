# Implifire: marketing site, funnels and offer pages

**Type:** Web, conversion funnels | **Role:** Designed, built, deployed and maintain | **Status:** Live

## Problem
Implifire sells custom business software and a few productized services to local business owners. It needed a credible home base, a low-friction first step (a free strategy session), and separate landing pages for each offer, all fast, static and cheap to run.

## What I built
- **implifire.com:** the main site. Positioning, Implifire Agents overview, industries, demos, work, offers and pricing, with a "free systems audit" entry point.
- **strategy.implifire.com:** the free Business Systems Strategy Session page. Inquiry form with a honeypot field, UTM capture, hand-off to a booking calendar, privacy and terms pages. I rebuilt it as lightweight static files from an archived Next.js build.
- **grow.implifire.com:** the offer funnel for home-service owners, plus the Implifire Agents pages.
- **start.implifire.com:** social media management offer page.
- **leads.implifire.com:** LeadWatch offer page (local buying-intent alerts).
- **A partner job listing** for commission-only sales partners, with a short apply form.

## Stack
Static HTML, CSS and vanilla JavaScript, Vercel hosting with serverless form handling, custom domains with DNS managed at the registrar, Calendly for booking, Stripe payment links for offers.

## Features worth a look
- No framework where none is needed: pages load fast and deploy in seconds
- Honeypot spam protection and UTM-to-booking attribution on the strategy form
- Separate, indexable legal pages (privacy, terms) per funnel
- Each offer has its own page so copy and pricing can change without touching the rest

## Outcome
A working front door and a set of funnels I can iterate on weekly. No traction numbers are published here.

## Live
- [implifire.com](https://implifire.com)
- [strategy.implifire.com](https://strategy.implifire.com)
- [grow.implifire.com](https://grow.implifire.com)
- [start.implifire.com](https://start.implifire.com)
- [leads.implifire.com](https://leads.implifire.com)

## Screenshots
![Implifire home](../screenshots/implifire-home-desktop.png)
![Implifire home on mobile](../screenshots/implifire-home-mobile.png)
![Strategy session page](../screenshots/strategy-session-desktop.png)
![Grow funnel](../screenshots/grow-funnel-desktop.png)
![Social media offer page](../screenshots/social-pro-offer-desktop.png)
![LeadWatch offer page](../screenshots/leadwatch-desktop.png)
