# Mayur Sathe — Business Applications & Automation

My project portfolio covers recruitment, HR operations, procurement, manufacturing visibility, laboratory workflows, and internal IT support. The common focus is turning manual operational processes into structured software workflows with clearer records, validation, and visibility.

This catalogue brings together projects tracked in my FlowForge work portfolio. Public repositories are linked where available. Some projects are internal applications, so their entries describe the workflow without publishing company data or internal access details.

## Featured projects

### AI Bin

**AI Bin (AI Dustbin Tracker)** is a kitchen food waste tracking project that brings camera images and scale readings into one review workflow. The dashboard shows a suggested food category, measured weight, and classification confidence. Staff can confirm or correct the result, and the dashboard summarizes daily waste and flags unusual drops for review.

**Engineering focus:** camera and scale integration, AI-assisted classification, and human review of uncertain results. The project is listed as in progress in FlowForge.

### Recut Automation

A PowerShell prototype for the diamond recut workflow. It connects a browser-based work assignment step with the Advisor 5.3 Windows application. The prototype includes barcode field handling, file transfer into Advisor, and checks that fields were set correctly and the laser marking view has loaded.

**Engineering focus:** Windows UI automation, verification at application boundaries, and operator interruption. FlowForge lists the project as in progress.

## Explore the public code

| Project | Focus | Repository |
| --- | --- | --- |
| Kairos | Recruitment workflows, candidate records, outreach, interview coordination | [Kairos 1.1](https://github.com/SatheMayur/Kairos.1.1) |
| KG Inventra / KG Saamagri | Inventory and procurement workflows | [KG Inventra ERP](https://github.com/SatheMayur/kg-inventra-erp) |
| IT Helpdesk | Support-ticket web client | [IT Helpdesk](https://github.com/SatheMayur/it-helpdesk-app) |

## Recruitment and HR

### Kairos — AI Recruitment Operating System

A recruiter dashboard connecting job requirements, candidate records, resumes, shortlisting, WhatsApp/email outreach, and interview scheduling. The implementation includes sourcing adapters, messaging queues, status history, and controls for paused or closed vacancies.

**Engineering focus:** Python, FastAPI, async SQLAlchemy, scheduled jobs, integration adapters, and optional LLM assistance with fallback behavior. Recruiters retain responsibility for hiring decisions.

### Kairos HR — HR Management Platform

A separate HR application covering employee records, digital joining, attendance, leave, payroll workflows, statutory-document tracking, and offboarding. Its purpose is to give HR teams a shared employee record across the employment lifecycle.

**Portfolio focus:** employee lifecycle workflows and connected HR operations. Kairos HR is distinct from the Kairos recruitment repository linked above.

### FitWork — Gym Access System

A phone-based gym pass and attendance workflow with employee registration, administrator approval, QR verification, and role-specific views for employees, administrators, and security. Project documentation describes Android/web access and a SQLite data store.

**Portfolio focus:** replacing paper access passes with a digital approval and attendance process.

## Inventory, procurement, and finance

### KG Saamagri — Store & Purchase System

Store and purchasing workflows covering material requests, approvals, suppliers, purchase orders, stock movements, and invoice intake. The related KG Inventra codebase includes shared inventory logic, an item identity resolver, OCR reliability checks, and WhatsApp integration modules.

**Engineering focus:** TypeScript, Next.js, React, PostgreSQL, Prisma, validation, and domain regression tests.

### Zoho Auto-Entry — Vendor Bill Workflow

Implementation of a vendor-bill process using Zoho Books and its existing Auto-Entry OCR capabilities: capture documents, extract fields, apply accounting rules, route for finance review, and post approved bills.

**Portfolio focus:** business-process implementation and platform configuration. This project uses Zoho's OCR capability; it is not presented as a custom-built OCR engine.

### Asset Register — Machines & Equipment

A machine and equipment register project listed in the work portfolio. A detailed technical case study is pending verification of its implementation and relationship to the wider store system.

## Manufacturing and operational visibility

### Gantt Live Tracker — Production Pipeline Dashboard

A production timeline dashboard connected to Zoho CRM. Project documentation describes scheduled synchronization, stage-level start/end dates, completion flags, filtering, and overdue-stage indicators for production, sales, and management users.

**Documented stack:** Next.js, PostgreSQL, Vercel, and the Zoho CRM API.

**Portfolio focus:** converting CRM deal and stage data into a shared production timeline.

### Compass Monitor — Machine Usage Monitoring

A monitoring workflow with Windows agents, a central API, and a live fleet dashboard. Project reports describe machine movement signals, screen reading, and filtering of overnight powered-on time from worked-hour reporting.

**Engineering focus:** Python agents, FastAPI, Windows data capture, and operational dashboards. Rollout counts changed between project reports, so no single fleet-size claim is used here.

### LaserSaw Control — Jobwork Register

A laser jobwork application covering register and statement workflows. The local implementation uses React, Vite, Express, SQLite, and Socket.IO, with tests for pass breakdowns, party summaries, and statement pricing.

**Portfolio focus:** translating approved operational rules into calculations and regression tests. Business-rule decisions and production acceptance are separate from the presence of application code.

## Laboratory automation and internal support

### HRD Return — Laboratory Return Workflow

A checkpointed Python workflow connecting stone-list intake, return-data reconciliation, spreadsheet preparation, desktop-system postings, comparison output, and distribution. Project documentation describes duplicate-posting guards, explicit handling of unmatched records, and an evidence pack for each run.

**Documented tools:** Python, Excel, desktop application integration, Teams/Outlook, Bitrix, and PM2.

**Portfolio focus:** reconciling records across systems and making failures reviewable instead of silently losing data.

### IGI ePortal & KGDiaSoft Automation

A laboratory workflow project covering fresh/recheck data, desktop-system import preparation, grading comparisons, and reporting. The available design material describes the intended pipeline; the final implementation and measured impact still need a separate technical case study.

### IT Support Helpdesk

A structured support workflow for request submission, assignment, status updates, resolution, and feedback. The linked public repository contains the responsive web client and static host; its ticket API and WebSocket backend are separate components.

**Engineering focus:** HTML, CSS, JavaScript, Express static hosting, REST/WebSocket integration, notification preferences, and feedback retry handling.

## Reading this portfolio

The entries describe project scope and documented implementation. They do not imply sole authorship, full production deployment, or independently measured ROI for every project. Quantified outcomes will be added when the measurement period, baseline, and contribution are confirmed.

The HTML pages in this repository remain earlier web-development exercises. This README is the current professional project catalogue.
