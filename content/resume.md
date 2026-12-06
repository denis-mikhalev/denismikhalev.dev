---
title: "Resume — Denis Mikhalev"
date: 2025-01-01
draft: false
layout: "resume"
description: "AI Engineer (LLM agents, evals, model gateways) — Resume"
# The Workforix figures below (providers, models, eval scenarios, attack cases) were counted in
# the product repository on 2026-12-06 and are repeated in hugo.yaml: recount before changing
# them, and change both files.
---

# Denis Mikhalev

**AI Engineer**
LLM Agents · Evals · Model Routing · Guardrails · 7+ Years of Backend Engineering

Tbilisi, Georgia / Alanya, Turkey &nbsp;|&nbsp; [hello@denismikhalev.dev](mailto:hello@denismikhalev.dev) &nbsp;|&nbsp; [denismikhalev.dev](https://denismikhalev.dev) &nbsp;|&nbsp; [LinkedIn](https://www.linkedin.com/in/denis-mikhalev-software-engineer/) &nbsp;|&nbsp; [GitHub](https://github.com/denis-mikhalev) &nbsp;|&nbsp; [Telegram](https://t.me/denis_mikhalev) &nbsp;|&nbsp; [WhatsApp](https://wa.me/79183646155)

---

## Summary

AI engineer with a backend core. I build LLM systems end to end: agent runtimes, tool contracts, model gateways, evals and guardrails. Technical owner of two AI products: **Workforix**, a platform of AI agent teams, and **Voicetrics**, AI call analytics. Behind them are 7+ years of backend engineering at **Litmos**, **Bosch (ETAS)**, and **Citibank**. Open to relocation & remote work.

---

## AI Engineering Experience

### AI Engineer & Technical Owner — Workforix
**Oct 2026 — Present** &nbsp;|&nbsp; [workforix.ru](https://workforix.ru) &nbsp;|&nbsp; AI agent teams for marketplace sellers · own product, pre-launch

- Built the agent runtime: an LLM tool-calling loop inside **Temporal** workflows (task = workflow, model or tool call = activity, approval = signal), so a run resumes from the same step after a worker crash.
- Built a **model gateway** over 6 providers and 19 models: an agent asks for a tier, not a model; the gateway picks a fallback chain allowed for the data class, enforces budgets and records the token cost of every call.
- Built the **eval harness**: 52 reference scenarios and 23 attack cases (prompt extraction, injection through memory, reviews and product names), checked by tool-step assertions and an LLM judge, run in CI and weekly on live models. Used it to move the manager agent to a small model at the same pass rate and a **15 to 20 times lower cost** per run.
- Kept figures out of the model's hands: agents pick metrics and dimensions from a catalog and a compiler builds the SQL — the model never writes SQL.
- Put a human in control: 4 autonomy levels, approvals bound to a hash of the exact action, a per-customer kill switch and a journal of every agent step.
- Agent memory on **pgvector** embeddings, multi-tenancy on Postgres row-level security, **OpenTelemetry**, Grafana and **Langfuse** for traces, cost and alerts.
- Stack: **TypeScript**, Temporal, PostgreSQL, ClickHouse, Vercel AI SDK, Langfuse, OpenTelemetry, React.

### AI Engineer & Technical Owner — Voicetrics
**May 2026 — Present** &nbsp;|&nbsp; [voicetrics.com](https://voicetrics.com) &nbsp;|&nbsp; AI call analytics for businesses · own product · **Go**, **Python**

- Built the pipeline from a call recording to a manager's report: speech recognition, LLM classification of the call type, scoring against the matching sales checklist, loss-reason attribution and per-employee analytics.
- Benchmarked 11 LLMs on the hardest case, a hostile caller where the model must not blame the employee: chose the one that applied the rule and kept a deterministic guard in code where even it fell short.
- Measured the unit cost of a scored call: the fixed prompt is about 84% of it, so cost barely depends on call length and pricing is per call, not per minute.
- Built a pluggable speech-to-text layer with four interchangeable engines, lazily loaded so unused heavy dependencies never enter memory.
- Ships two ways from one codebase: an on-prem Windows install and a multi-tenant cloud version. The scoring engine stays server-side behind an HTTP contract, so only the transcript — never the audio — leaves an on-prem install.

---

## Software Engineering Experience

### Full-stack Software Engineer — Litmos
**May 2023 — Present** &nbsp;|&nbsp; US-based SaaS LMS platform

- Migrated the legacy bulk course completion service (previously based on SQL stored procedures) to a modern .NET 7.0 Windows service using **Azure Service Bus**, resulting in a **74% reduction** in data processing time, elimination of recurring errors, and significantly reduced database load.
- Optimized the report generation engine, reducing report processing time from **35 minutes to 1 min 15 sec** (96% improvement).
- Eliminated a long-standing data duplication bug (present since the product's inception) that generated tens of thousands of duplicate records monthly under high load — fixed with SQL Server locking hints and de-duplication guards in stored procedures, reducing duplicates to zero and support workload by 17%.
- Implemented randomized task prioritization in queue processing by assigning random weights to new records, replacing a FIFO strategy — ensuring fairer task distribution and reduced delays for low-frequency requestors.
- Built a **Salesforce** integration: the Litmos app opens inside a Salesforce canvas (iframe) with authentication and automatic user provisioning, plus the data-sync backend between the two systems.
- Eliminated memory leaks in a key Windows service that previously caused system degradation and outages, restoring system stability.

### Software Engineer — ETAS / Bosch
**Jun 2022 — May 2023** &nbsp;|&nbsp; ETAS MDA V8, a WPF signal-analysis tool for automotive engineers, Germany

- Implemented signal replacement on diagrams, configuration saving, and individual time shifts — reducing manual work by **~34%**.
- Stabilized the video instrument, resolving desync and freezing issues affecting **17–20%** of use cases.
- Added automated UI test suite, increasing crash-free user rate by **~27%**.
- Refactored legacy code to SonarQube standards, reducing technical debt by **62%**.

### Software Engineer — Citibank
**Jul 2021 — Jun 2022**

- Developed and integrated 10+ automated reports into a WinForms back-office application for Visa/MasterCard operations — reducing manual Excel work by up to **81%**.
- Implemented quarterly regulatory and fraud-detection reporting modules for Central Bank compliance.
- Refactored legacy SQL stored procedures for faster reports and designed PII-free database views.

### Software Engineer — Frontdesk24
**Aug 2019 — Jul 2021**

- Independently designed and implemented API integrations between the SaaS hotel management platform and major OTAs: **Booking.com**, **Expedia**, Channex.io, Bronevik.com, OneTwoTrip, NashTravel.
- Reduced booking processing time from **2+ minutes to 1–2 seconds**.
- Fixed memory leaks and critical backend issues, removing the need for weekly service restarts.

*Litmos, ETAS/Bosch, and Citibank positions through [EPAM Systems](https://www.epam.com) (Jul 2021 — Present).*

---

## Education

**Master of Science — Software Engineering**
Southern Federal University &nbsp;|&nbsp; 2015 — 2017

**Bachelor of Science — Computer Science**
Southern Federal University &nbsp;|&nbsp; 2012 — 2015

---

## Certifications

Building in Azure AI Foundry · Build AI Assistants with Azure AI Foundry · Microsoft Certified: Azure Fundamentals (AZ-900) · Asynchronous Programming in C#

---

## Technical Skills

**AI Engineering:** LLM agents and tool calling, evals (scenario suites, attack cases, LLM-as-judge), model routing and fallback chains, guardrails and human-in-the-loop approvals, agent memory and embeddings (pgvector), prompt caching and cost accounting, speech-to-text pipelines, Vercel AI SDK, Langfuse; Anthropic, OpenAI, DeepSeek, Qwen, Yandex and GigaChat APIs

**Languages & Frameworks:** TypeScript, Node.js, React, Python, FastAPI, C#, .NET Core / .NET 7, .NET Framework, ASP.NET Core, Entity Framework Core, WPF, WinForms, Go

**Data & Workflow:** PostgreSQL, ClickHouse, MS SQL Server, T-SQL, Cosmos DB, Redis, Temporal, Azure Service Bus, Query Optimization

**Cloud & Infrastructure:** Microsoft Azure, Azure Functions, Azure AI, Azure DevOps, Docker, Terraform, OpenTelemetry, Grafana, Prometheus

**Architecture & Integrations:** Distributed Systems, Event-Driven Architecture, Microservices, Multi-Tenant SaaS, CQRS, REST, SOAP, GraphQL, Salesforce

**Testing & Practices:** xUnit, NUnit, Moq, Selenium, Playwright, SonarQube, CI/CD (GitHub Actions, Azure DevOps, Jenkins), Performance Optimization, Git
