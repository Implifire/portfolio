# Build-your-own smoker store

**Type:** E-commerce configurator | **Role:** Design and full-stack build | **Status:** Built and in client review, not yet live

## Problem
A manufacturer of insulated smokers, grills and trailers sells custom builds by phone. Buyers had no way to see options, prices or a shipping estimate until a long call.

## What I built
- A **build-your-own configurator** with options, pricing logic and accessories
- **Shipping estimate** (live carrier rates when keys exist, ranges otherwise) with the final balance confirmed before the last payment
- **Checkout modes:** save the build as a lead with a build code and a "call to confirm" step, or take a deposit online with a signed final-payment authorization, switchable by one config value with no code change
- **Admin view** for builds and leads, a drawing-rules page, a signing page, promo and holiday calendars and blog pages
- A **single go-live script** that turns on indexing, canonical tags, sitemap, redirects and domain attachment
- A written go-live and DNS checklist that protects the existing email records

## Stack
Static site with vanilla JavaScript and Vercel serverless functions, a JSON store config, payment gateway and financing integrations behind environment flags.

## Outcome
Ready for the client's sign-off. The build is private until then, so there is no public link.
