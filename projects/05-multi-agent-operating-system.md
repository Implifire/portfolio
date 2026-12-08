# Multi-agent operating system

**Type:** AI agent architecture and operations | **Role:** Designed the org, wrote the guardrails, operate it daily | **Status:** In daily use

## Problem
A one-person business cannot staff sales, marketing, engineering, compliance and client success. The alternative is a team of AI agents, but a pile of chatbots creates chaos: duplicate work, off-brand messages, and nobody accountable for what goes out the door.

## What I built
An org chart of AI agents with clear roles, each with its own instructions, memory and tools, coordinated by a chief-of-staff agent.

```mermaid
flowchart LR
  Owner --> CoS[Chief of staff]
  CoS --> COO
  COO --> Sales[Sales manager]
  COO --> Mkt[Marketing director]
  COO --> CTO
  COO --> Fin[Finance and admin]
  COO --> CS[Client success]
  COO --> Comp[Compliance reviewer]
  Sales --> Pros[Prospecting]
  Sales --> Writer[Sales writer]
  Mkt --> Social[Social publisher]
  Mkt --> Brand[Brand designer]
  CTO --> Web[Web developer]
  CTO --> Scout[Tool scout]
  CS --> ClientAgents[Per-client agents]
```

## Guardrails that make it usable
- **Human approval gates:** nothing publishes, spends money or contacts a person without explicit sign-off
- **A compliance reviewer agent** that must clear outbound copy before it sends
- **Send caps and suppression lists** checked before every email
- **Live fact checks** on any claim about a prospect before it appears in a message
- **Written standing rules** (locks) that every agent reads, such as never touching production DNS, never deleting data, and which accounts are off limits
- **Shared memory** so a decision made once is respected by every agent
- **Scheduled routines** for recurring work, each with exact timing and a one-line completion report
- **Single point of escalation:** conflicts between agents go to me, not resolved silently

## Lessons
Agents are good at volume and bad at judgment, so the design puts judgment gates where mistakes are expensive. Most of the work is writing rules down clearly.

## Outcome
This system built or operates most of the projects in this portfolio. It is an internal tool, so there is no public link.
