# Cristian Maldonado Román

**Civil Engineer · AEC Software Engineer · Digital Platforms Administrator**  
Founder & Lead, Innovation @ IDOM Chile

`Revit API` `C# / .NET` `Next.js` `Python` · `Azure` `GitHub Enterprise` `Workato` `Power Apps`

Civil engineer (Universidad Diego Portales, Chile) who builds software for the built environment and administers the platforms it runs on. I founded and run IDOM Chile's Innovation function (Apr 2025) as a solo initiative: 20+ internal tools and 1,200+ commits across 28 repositories so far. I am also part of IDOM's international **iHub for BIM & Digital Twins**. Six years of AEC experience on hospital, residential and education projects from 6,000 m² to 210,000 m² inform what I build and why.

📍 Santiago, Chile · ✉️ maldonado.c24@icloud.com · 🔗 linkedin.com/in/cristian-maldonado

---

## What I do

| | |
|---|---|
| **Build** | Revit, Navisworks and AutoCAD automation, web platforms and AI-assisted tools for engineering teams |
| **Administer** | Azure, GitHub Enterprise, and a Workato + Power Apps automation connected to Autodesk Forma |
| **Standardize** | Template repositories, technical standards and working rules for AI assistants |

---

## Platform Administration

**Microsoft Azure** · *administrator of a corporate subscription*  
A 12-step read-only diagnostic (RBAC, Defender, network, Key Vault, backup, governance, costs) with executive reports. Hardening and cleanup applied in 10 individually approved, documented change batches: alerts, budget, data protection, encryption in transit, network lockdown, storage migration and retirement of unused resources. Bicep infrastructure as code, validated and not yet deployed.  
`Azure CLI` `PowerShell` `Bicep` `Defender for Cloud` `Cost Management` `Azure MCP`

**GitHub Enterprise** · *organization administrator of two IDOM organizations*  
Official template repositories for two business units (Next.js, FastAPI, WPF, Revit and Python starters), contribution rules, issue/PR templates and AI-assistant rules. CI/CD, scheduled jobs, health monitors and backups on my own products.  
`GitHub Actions` `gh CLI` `AGENTS.md`

**Workato + Power Apps + Autodesk Forma / ACC** · *Workato workspace administrator; automation handover from Autodesk in progress*  
Taking over from Autodesk the administration and support of an automation that generates a project's Master Document Register. Autodesk built the recipes. I versioned them and wrote the architecture, operations and support documentation and the acceptance-test plan.  
`Workato` `Power Apps` `Autodesk Platform Services` `Webhooks`

**Application platforms** · Supabase (PostgreSQL, migrations, scheduled jobs, tested restores) and Vercel for my web applications.

---

## Stack

**Languages** — C# (.NET 8 + .NET Framework 4.8) · TypeScript · Python 3.12 · SQL · PowerShell  
**AEC / BIM** — Revit API (2023–2026) · Navisworks API · AutoCAD COM Automation · Dynamo · IFC2x3/IFC4 export · BIM Execution Plans · multi-discipline coordination · PlanBIM · ISO 19650  
**Web / Backend** — Next.js 15 (App Router) · React 19 · FastAPI · Prisma · SQLAlchemy 2.0 · PostgreSQL / Supabase · PWA (offline-first) · NextAuth v5 + Microsoft Entra ID  
**Desktop** — WPF + MVVM · ClosedXML · iText7 · DocumentFormat.OpenXml · Inno Setup (no-admin installers) · PyInstaller  
**Integration / Low-code** — Workato · Power Apps · Autodesk Platform Services · webhooks  
**Quality** — xUnit · MSTest · Vitest · Playwright · GitHub Actions CI/CD · health monitors and tested backups  
**Cloud / DevOps** — Azure (CLI, Bicep, Defender, Cost Management, MCP) · GitHub Enterprise · GitHub Actions · Vercel · Docker · Coolify  
**AI / LLM** — Gemini 2.5 Flash (batch prompting, few-shot, rate-limit handling) · Azure AI Foundry GPT-4.1 · repository-level agent rules (`AGENTS.md` / `CLAUDE.md`) in 10+ repos

---

## Production Portfolio

The repositories are private (IDOM IP), so each entry says what I built and how much of it is mine. Commit counts come from git history, not from the platform's contributor statistics.

---

### IDOM Tools — Revit Add-in *(flagship, sole developer)*
> **Multi-module Revit ribbon add-in**, in continuous development since April 2025. 247 commits, v2.14.1, installers in Spanish and English.

**Stack**: C# · .NET Framework 4.8 + .NET 8 · Revit API (2024, 2025 and 2026) · WPF / Windows Forms · xUnit · Supabase  
**Highlights**: modeling, coordination, review, management and export tools. **Clash Monitor** detects clashes live as the model changes, linked models included, without modifying it. **Multi-format export** (PDF/DWG/DWF/IFC/NWC) with token-based naming and pre-flight checks. **QA/QC exporter** with 24 selectable modules to CSV/JSON. **196 xUnit test methods**.

---

### IDOM BIM Orchestrator — Revit ⇄ Navisworks Automation *(sole developer)*
> Built to replace a **closed, vendor-supplied BIM coordination installer** with a tool IDOM controls. v1.3.2, 115 commits.

**Stack**: .NET 8 + .NET Framework 4.8 · Revit API · Navisworks Manage API · WPF · Inno Setup · Windows Task Scheduler API  
**Highlights**: exports configured 3D views to `.nwc`, `.ifc` and `.pdf`, updates Navisworks Clash Detective tests, and runs interactively or unattended. Supports Revit and Navisworks 2023–2026 from one solution. Scheduled tasks run under the user's own account and install **without admin rights**. **37 of 37 real-environment test cases passed**, plus 200 automated tests, as recorded in the repo's test log. The documentation separates "verified" from "compiles but unverified".

---

### Public Procurement Monitor — web platform *(sole developer)*
> **Corporate web platform** that monitors Chile's Mercado Público tenders and filters those relevant to the bidding team. v2.0.2, 116 commits. Rewritten from a WPF desktop app to the cloud.

**Stack**: Next.js 15 · React 19 · TypeScript · Prisma · PostgreSQL (Supabase) · `pg_cron` ingestion · Vitest · Playwright · GitHub Actions → Vercel  
**Highlights**: ingestion every 5 minutes with a persistent queue and retries; shared and personal search profiles; Excel/CSV export. **283 unit + 14 integration + 15 E2E tests** in CI. Health check every 30 minutes that opens and closes an issue automatically, plus a weekly backup workflow with a tested restore. 28 authorized users.

---

### Field Records — offline-first PWA *(sole developer, in development)*
> **Installable PWA for construction-site data capture and supervision**, usable with and without connection. First project: project management of a land-remediation project.

**Stack**: Next.js 15 · TypeScript · service worker · Prisma · PostgreSQL (Supabase) · Vitest with embedded PGlite  
**Highlights**: a record form common to all disciplines and configurable per project; server/client sync; dashboard, CSV export and printable daily report; 860 automated tests + 5 E2E, CI green. Not yet tested on real field devices; pilot pending.

---

### Internal R&D Portal *(sole developer)*
> **Tool-catalogue and request-management portal** that replaced an email-driven flow with a tracked, role-based workflow. v1.0.0, 111 commits.

**Stack**: Next.js 15 · TypeScript · Prisma + PostgreSQL/Supabase · NextAuth v5 + Microsoft Entra ID · Vitest · Vercel  
**Highlights**: request lifecycle with email notifications, admin console with KPIs and audit; Microsoft Entra ID SSO implemented and awaiting activation; 2FA with session revocation, CSP/HSTS and rate limiting; PostgreSQL full-text search (`tsvector` + GIN); a `test:critical` suite for auth, permissions and rate limiting.

---

### Decision Engine for infrastructure alternatives *(sole developer)*
> **Web tool to compare infrastructure alternatives** with data that shows its source and confidence level: prioritize, size, and estimate cost and transaction scheme.

**Stack**: Next.js 15 · React 19 · TypeScript · Vitest (187 unit tests) + Playwright · Vercel · GitHub Actions  
**Highlights**: versioned JSON datasets; first horizon delivered in 10 days for an internal presentation.

---

### Office Booking App *(sole developer)*
> **Booking web app** for office parking and corporate vehicles. v1.7.0, 213 unit tests. Became the **reference architecture** that I reused for the Procurement Monitor and the Field Records PWA.

**Highlights**: double booking prevented by a **PostgreSQL constraint, verified with 8 simultaneous requests**; weekly and monthly calendar; admin panel with audit trail.

---

### BIM Document Generator *(co-developer · Spain–Chile collaboration, iHub BIM & Digital Twins)*
> **AI-assisted BIM Execution Plan (BEP) generator** with project management, document storage and embedded AI assistants. Co-developed with an IDOM Spain colleague (I authored 49 of 99 commits).

**My scope**: backend, BEP form resources, and the 2026 delivery of the editor and dashboard, multi-document generation, project/draft persistence, upload and extraction, the AI chat assistant and the template system.  
**Stack**: Python 3.12 · FastAPI · SQLAlchemy 2.0 · Lit 3 + Vite · PostgreSQL/Supabase · Azure AI Foundry (GPT-4.1) · Docker

---

### DWG Manager — Export Layouts *(sole developer, v4.5.2)*
> **WPF tool for the Structures team**: manages AutoCAD `.dwg` files and exports layouts to individual DWGs via AutoCAD COM Automation.

**Stack**: .NET 8 · WPF + MVVM · AutoCAD COM · P/Invoke · Supabase telemetry  
**Highlights**: bulk layout export with a **P/Invoke dialog dismisser** for unattended runs; preserves Revit dimension graphics, plot styles and fills, and audits each output before publishing it. Migrated from a legacy Python implementation.

---

### ExcelCompleteAI *(sole developer, v2.1.0)*
> **WPF app** that fills incomplete Excel review files using Gemini 2.5 Flash, built for AEC engineers answering repetitive review observations.

**Highlights**: **2-pass pipeline** (local keyword index first, AI only for unknowns); **batch prompting** (5× fewer API calls); **neighbor-context few-shot**; exponential backoff that tells rate limits from exhausted quota.

---

### BIM QA/QC Validator *(team project, contributor)*
> I contributed 38 of 188 commits: the scheduled email KPI report (GitHub Actions), secrets handling and deployment. The validation engine is mainly a colleague's work.

---

### Smaller tools
Word Document Manager (WPF + OpenXml, [public mirror](https://github.com/CristianMaldonado24/IDO_GEN_WordManager)) · Document Management Suite (5 Python tools consolidated into one WPF app) · Excel/Power BI prep tool · Man-hours consolidation (migrated from VBA, source kept for traceability) · Navisworks add-in · installer generator for no-admin deployment · Site-activity analytics for a remediation project · DWG bulk text editor.

---

## AEC Background

- Hospital-sector BIM projects for Chile's public health network (IDOM, 2022–present) — structural + MEP modeling and Dynamo automation tooling
- +210,000 m² hospital project (René Lagos Engineers, 2020–2022) — structural modeling and rebar detailing at Design and Detail Design stages
- +70,000 m² mixed-use project (Freelance) — BIM coordination and full MEP modeling across 11 disciplines
- Education (+30,000 m²) and police facilities (+6,000 m²) (Freelance) — structural BIM

---

## Education & Certifications

- **Civil Engineering** — Universidad Diego Portales (2014–2019)
- **Parametric Design with Visual Programming in BIM** — Diploma, Zigurat Global Institute of Technology (Barcelona), 2021
- **Leading Digital Transformation** — MIT Professional Education (40 hrs), via Becas Santander, 2020
- **Dynamo and Revit API with C#** — BMLearning specialization
- **Introduction to BIM Methodology** — PlanBIM (score 90/100), 2020
- **WallStreet English** — Level 16, B2/C1 CEFR (in active progression)

---

*All production repos are private (IDOM IP). Available to discuss architecture, design decisions and outcomes directly.*
