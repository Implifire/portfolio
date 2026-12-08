# Manufacturing ERP for a metal fabrication shop

**Type:** Full-stack business app | **Role:** Product design, full-stack build, tests | **Status:** Live for the client, behind a login

## Problem
A small metal fabrication shop ran quoting, jobs, purchasing and invoicing across email, spreadsheets and paper travelers. Margins were invisible until a job was already over.

## What I built
One connected workflow from first inquiry to finished job:
- **Public RFQ intake** from the shop's website, with a clarification status when details are missing
- **Quotes** with costing, versions and revisions, margin visibility and release controls
- **Convert to job** with production stages, component and material requirements, and a printable traveler for actual hours
- **Purchasing:** vendors, purchase orders, material shortages and outside-process tracking
- **Parts and materials libraries** with sheet-metal calculations
- **Invoicing and customer portal views**
- **Estimate versus actual** reporting so low-margin jobs teach the next quote
- **CSV import and export, backup and restore, team management**
- **Web push notifications** and an in-app help button that routes questions to an agent
- **A light and dark theme** and print views

## Stack
TypeScript and React 19 on vinext (Next.js-style app on Vite), Drizzle ORM with Cloudflare D1, deployed to Cloudflare Pages, transactional email for quotes and purchase orders, web push, automated tests (API smoke tests, rendered-HTML tests, quote-release and CSV unit tests).

## Engineering notes
- Demo data is entirely fictional so the app can be shown safely
- Backup and restore scripts exist for both the local and D1 stores

## Outcome
The shop has its workflow in one place. I am not publishing client numbers. The live app is private to the client, so there is no public link or screenshots in this repo.
