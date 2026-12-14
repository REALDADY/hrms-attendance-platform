# HRMS & Attendance Platform

> **Case study.** This is an internal system for a UAE manufacturing company, and its source code is private. This repo documents scope, architecture and engineering decisions.

A full HR management system covering employees, biometric attendance, shifts, leave, payroll (including UAE WPS files), recruitment, onboarding/offboarding and fleet. It replaced spreadsheets and the attendance devices' own software, and HR, managers and employees use it every day.

**My role:** sole developer covering data model, API, UI, device integrations, auth/permissions, migration from Vercel to self-managed hosting, and operations.

## At a glance

| | |
|---|---|
| Framework | Next.js (App Router) + TypeScript, server-side route handlers |
| API surface | **109 REST route handlers** across 30+ modules |
| UI | **36 screens**: admin, manager, and an employee self-service portal |
| Database | PostgreSQL (`pg`, hand-written SQL), with importers from SQL Server / MySQL sources |
| Integrations | ZKTeco BioTime (attendance), Hikvision access terminals (webhook events), SMTP email |
| Testing | Playwright end-to-end tests (auth flow), zod validation on every input |

## Modules

Employees & documents (with e-signature) · Organization (units, grades, cost centers) · Attendance & reports · Shifts & assignments · Overtime · Leave with approvals · **Payroll runs, locking, payslips and WPS export** · Compensation bands, cycles and merit · Benefits · Performance · Skills & training · Recruitment & candidates · Onboarding / offboarding task flows · Disciplinary · Engagement (surveys, kudos) · Emiratization tracking · Fleet (vehicles, trips, fines, maintenance, incidents) · Notifications · Audit log · Global search

## Architecture

```mermaid
flowchart LR
  subgraph Office network
    BT[ZKTeco BioTime server]
    HK[Hikvision terminals]
    AG[Sync agent<br/>Node, watchdog-supervised]
  end
  BT --> AG
  AG -->|push, authenticated| APP
  HK -->|event webhooks| APP
  APP[Next.js app<br/>route handlers + RSC] --> DB[(PostgreSQL)]
  CRON[Scheduled jobs<br/>bearer-token secured] --> APP
  APP --> MAIL[SMTP<br/>visa-expiry & approval emails]
  U[HR / managers / employees] --> APP
```

**Getting device data out of a private network.** The attendance server sits on the office LAN, and the app is hosted on the internet. Instead of opening inbound ports, a small **agent runs inside the office**. It reads new punches from BioTime and pushes them to the app over HTTPS with a shared secret. A scheduled-task watchdog restarts it if it dies. The app can also queue commands for the agent to pick up, such as a re-sync or a photo fetch.

## Engineering highlights

- **Row-level access by role.** Permissions are defined per module and per role, and managers see only the employees who report to them. This is enforced in one access module on the server, not in the UI.
- **Payroll correctness.** Runs are generated from attendance, overtime and leave, then *locked* before payment so the numbers can't change afterwards. WPS (UAE Wage Protection System) files are produced from the locked run.
- **Audit trail** on sensitive changes, and visa/document-expiry reminders sent by scheduled jobs.
- **Emergency hosting migration.** When the previous host suddenly stopped serving, I moved the app to a Node host and the database to a self-managed PostgreSQL server. I repointed the office agent and the cron jobs, then backfilled the attendance that was missed while the old host was down.

## Stack

TypeScript · Next.js · React · PostgreSQL (`pg`) · zod · jose (JWT) · bcrypt · Zustand · Tailwind CSS · Playwright · Node.js agent · ZKTeco BioTime · Hikvision ISAPI

---

Built by **Mohamed Amin (real3adi)**. More work at [real3adi.space](https://real3adi.space/work).
