# Ignite OS: "build around your business" system

**Type:** Product concept, sales pages, working prototype | **Role:** Product, copy, prototype build | **Status:** Sales pages live, interview prototype is a private local build

## Problem
Most small businesses do not need another tool. They need their existing tools and habits wired into one system that fits how they actually work, and a way to get started without a long discovery process.

## What I built
- **Public sales pages** for Ignite OS, its function-specific agents and industry versions
- **A local prototype** of the onboarding experience: an adaptive, conversational interview (what you do, who your customers are, what you run on, where leads slip, where you want to be), a live "your hub" panel that builds beside the chat, a connect-versus-rebuild sort for the owner's existing tools, and a first helper that drafts lead follow-ups
- **Safety by default:** outbound messaging is hard-disabled in the prototype and anything it would send is written to a local not-sent log
- **A rollout plan** with phases, cost flags and approval gates, and a system prompt ready for when a model is wired in

## Stack
Plain Node server with no dependencies, a scripted interview engine in vanilla JavaScript with a model adapter slot, JSON session storage, static sales pages on Vercel.

## Honest status
The prototype's conversation is scripted rules, not a live model, and connectors are labels only. It exists to prove the flow and the human approval pattern before spending on model usage.

## Live
[grow.implifire.com/ignite](https://grow.implifire.com/ignite) (sales pages). The prototype is not public.

## Screenshots
![Ignite OS page](../screenshots/ignite-os-page-desktop.png)
![Prototype, desktop](../screenshots/ignite-prototype-desktop.png)
![Prototype, mobile](../screenshots/ignite-prototype-mobile.png)

The prototype screenshots use made-up sample data.
