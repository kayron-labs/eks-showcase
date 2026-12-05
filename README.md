<p align="center"><img src="assets/banner.svg" alt="EKS — Eğitim Koordinasyon Sistemi" width="100%"></p>

# EKS — Eğitim Koordinasyon Sistemi

**A school management SaaS for the Turkish K-12 market.**
Built by [Kayron Labs](https://github.com/kayron-labs). Source code is private; this repository
describes the product, its architecture and how it is built.

> **Status:** in active development. The mobile app runs on our own devices as a development
> build; it is not yet in production or on the app stores.

## The product

One platform for everyone around a school, with the same roles and flows on mobile and web:

| Role | What they do |
| --- | --- |
| Owner / admin | Manage the school, classes and terms; invite staff, parents and students |
| Teacher | Attendance, grades, homework, announcements, messaging with parents and students |
| Parent | Follow each child's attendance, grades, homework and calendar; message teachers |
| Student | Own schedule, status and today's view; message their own teachers |

Feature areas: attendance, grades, homework, tasks, forms and surveys, calendar and events,
class feed, cafeteria menu, messaging, notifications and AI-assisted content
(e.g. topic summaries) with mandatory teacher review before anything reaches a parent.

There is no public sign-up: accounts are opened by invitation from the school.

## Architecture

```mermaid
flowchart TB
    subgraph Clients["Clients — one API, no separate mobile API"]
        APP["Mobile app<br/>React Native + Expo"]
        WEB["School web panel<br/>React + Vite"]
        ADM["Internal admin console<br/>React + Vite"]
    end

    API["Go backend<br/>clean architecture · REST · JWT + RBAC"]
    CP[("Control plane DB<br/>schools · provisioning")]
    SDB[("PostgreSQL<br/>one database per school")]
    R[("Redis<br/>cache · rate limit · jobs")]
    S3[("Object storage<br/>signed URLs")]
    AI["AI service layer<br/>provider-agnostic"]

    APP --> API
    WEB --> API
    ADM --> API
    API --> CP
    API --> SDB
    API --> R
    API --> S3
    API --> AI
```

Key decisions (each one is a written ADR in our docs repo):

- **One PostgreSQL database per school + a central control plane.** Tenant isolation comes from
  separate databases; row-level security is kept inside each school's database for role-based
  access (a parent sees only their own children, a teacher only their own sections).
- **One contract for every client.** The backend's OpenAPI spec is the single source of truth;
  TypeScript types for the app and web panels are generated from it, never written by hand.
- **The web panel is in MVP scope** with the same roles and flows as the mobile app.
- **Security reviewed features.** For example, student–teacher messaging only opens with a
  teacher of the student's current-term section, and this is enforced on the server, not only
  in the client.
- **AI with a human in the loop.** AI-generated content goes through a state machine
  (draft → teacher review → approved → delivered) stored in the database.

## Tech stack

| Area | Stack |
| --- | --- |
| Mobile | React Native 0.86, Expo SDK 57, expo-router, TypeScript (strict), secure token storage |
| Web | React, Vite, TypeScript |
| Backend | Go, PostgreSQL, Redis, S3-compatible storage |
| Contract | OpenAPI → generated TypeScript types |
| Quality | Jest + Testing Library, ESLint, Prettier, `make check` (typecheck + test + lint) |

## How it is built with Claude Code

EKS is developed by two people with Claude Code as part of the team:

- **Repository map:** six repositories (backend, app, web, admin, infra and a docs repo with the
  binding ADRs). A workspace-level `CLAUDE.md` holds the repo map and shared rules; each repo
  has its own `CLAUDE.md` with its stack, directory map, commands and definition of done.
- **Subagents and memory:** role-specific agents (for example an app developer and a scribe that
  keeps the documentation in step) with their own agent memory.
- **Hooks:** formatting and verification run automatically after edits.
- **Read before you write:** every repo's `CLAUDE.md` lists the ADRs to read before touching
  code, so decisions are applied consistently across sessions.
- **Standards enforced by tooling:** English identifiers and comments, Turkish only in UI
  strings — checked by a `make lang-check` target.

## Team

Kayron Labs is a two-person team; we work on every part of the product together.

- Alper Kırkuş — [GitHub](https://github.com/alperkirkus) · [LinkedIn](https://www.linkedin.com/in/alperkirkus)
