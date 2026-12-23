# Bawwab — Sanitized Architecture Deep Dive

This document describes Bawwab's architecture at a design level. It deliberately
omits proprietary compliance rules, customer data, credentials, and production
configuration.

## Problem framing

Saudi SMEs track obligations across Labor Law, PDPL, and ZATCA e-invoicing in
spreadsheets and memory. Bawwab turns those obligations into structured,
trackable state: a compliance health score, active violations, quantified
financial exposure, and deadline alerts — with an Arabic LLM advisor grounded
in the company's own compliance state.

## System overview

```mermaid
flowchart LR
    subgraph Client["Arabic RTL web client"]
        UI["Next.js + TypeScript<br/>Tailwind / shadcn/ui"]
    end
    subgraph App["Application layer"]
        API["API routes / server actions"]
        Rules["Compliance rules engine"]
        Advisor["LLM advisor service"]
        Sim["Scenario simulator"]
    end
    subgraph Data["Data layer"]
        DB[("PostgreSQL via Prisma")]
    end
    subgraph External["External services"]
        Claude["Claude API"]
        Eval["Python evaluation harness"]
    end
    UI --> API
    API --> Rules
    API --> Advisor
    API --> Sim
    Rules --> DB
    Advisor --> Claude
    Advisor --> DB
    Eval -. "regression suites" .-> Advisor
```

## Design decisions

### Deterministic rules first, LLM second

Scores, violations, exposure estimates, and deadlines are computed by a
deterministic rules engine over structured company state — never by the LLM.
The advisor explains and recommends; it does not decide compliance outcomes.
This keeps every number on the dashboard reproducible and auditable.

### Grounded advisor

The Claude-powered advisor receives the company's computed compliance state
(violations, exposure, upcoming deadlines) as context, so answers reference
the user's actual situation instead of generic regulatory text. Advisor
quality is regression-tested by the companion
[Bawwab Eval](https://github.com/9sultan9/bawwab-eval) harness: deterministic
checks, LLM-as-judge scoring, and hallucination detection over synthetic
Arabic cases.

### RTL-first product surface

The interface is Arabic-first and right-to-left end to end — layout, numbers,
dates, and alerts — because the operators are Saudi business owners and HR
staff, not engineers. Product discovery and UX research preceded the build.

### Scenario simulator

Owners can model changes (headcount, contract types, registrations) and see
projected score and exposure movement before committing, reusing the same
rules engine so simulations cannot drift from production logic.

## Data model sketch

Core entities: company profile, employees/contracts, obligations, violations,
deadlines, and advisor conversations. PostgreSQL with Prisma migrations;
tenant data isolated by company scope on every query.

## What is intentionally not public

- The compliance rules corpus and its thresholds
- Customer/company data of any kind
- Production prompts, keys, and deployment configuration
