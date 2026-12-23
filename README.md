# Bawwab — Saudi Regulatory Intelligence & Compliance Platform

**Live product:** https://bawwab.netlify.app

Bawwab is an Arabic-first, RTL SaaS platform that helps Saudi entrepreneurs and small businesses understand and manage regulatory compliance. It tracks compliance posture across Saudi Labor Law, the Personal Data Protection Law (PDPL), and ZATCA e-invoicing, then turns complex requirements into clear scores, risks, deadlines, and next actions.

## What it does

- Computes a compliance health score for the business.
- Surfaces active violations, financial exposure, and upcoming deadline alerts.
- Provides a Claude-powered smart regulatory advisor for Arabic compliance questions.
- Includes a scenario simulator for exploring the impact of business decisions before taking them.
- Uses a Python evaluation harness to regression-test compliance logic and LLM outputs against structured rules.

## Screenshots

**Landing page**

<img src="docs/screenshots/landing.png" alt="Landing page" width="320">

**Compliance dashboard**

<img src="docs/screenshots/dashboard.png" alt="Compliance dashboard" width="320">

**Scenario simulator**

<img src="docs/screenshots/simulator.png" alt="Scenario simulator" width="320">

**Compliance calendar**

<img src="docs/screenshots/calendar.png" alt="Compliance calendar" width="320">

## My role

Founder and sole engineer. I researched the problem, designed the interface and design system in Figma, built the frontend, backend, database, and AI integrations, and led the responsive overhaul for phone and tablet.

## Architecture

```mermaid
flowchart LR
    U[Saudi business user] --> UI[Next.js RTL Arabic interface]
    UI --> API[Application services]
    API --> DB[(PostgreSQL via Prisma)]
    API --> RULES[Structured compliance rules]
    API --> AI[Claude compliance advisor]
    RULES --> SCORE[Health score, violations, exposure, deadlines]
    AI --> SIM[Scenario simulator]
    EVAL[Python evaluation harness] --> RULES
    EVAL --> AI
```

## Stack

Next.js · TypeScript · Tailwind CSS · shadcn/ui · Prisma · PostgreSQL · Anthropic Claude API · Python

## Engineering focus

- Arabic RTL product design for non-technical business users.
- Deterministic compliance logic separated from probabilistic LLM advice.
- LLM reliability treated as a measurable engineering discipline through automated evaluation.
- Clear risk communication: score, violation, exposure, deadline, and recommended action.

## Related repository

- [bawwab-eval](https://github.com/9sultan9/bawwab-eval) — evaluation harness for the Arabic regulatory-compliance advisor.

---

Built by [Sultan Al-Dawsari](https://github.com/9sultan9), AI Forward Deployed Engineer.

## Architecture

See the [sanitized architecture deep dive](docs/architecture.md) for system design, the deterministic-rules-first approach, and how the LLM advisor is grounded and evaluated.
