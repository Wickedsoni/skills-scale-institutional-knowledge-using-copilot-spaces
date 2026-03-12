# OctoAcme Project Management Docs

This directory contains the process documentation for OctoAcme's project management practices. Use this README as your starting point to understand the overall approach and to find the right guide for each phase of delivery.

---

## Overview

OctoAcme runs projects through a lightweight, repeatable lifecycle that emphasizes clear outcomes, incremental delivery, and strong ownership. Each phase is documented in a dedicated guide (linked below), and this README provides a concise summary to get new and current team members oriented quickly.

---

## Key Workflows

Projects move through five main phases:

1. **Initiation** — Validate the business need, define a measurable objective via a Project One-pager (problem, SMART goals, success metrics), identify stakeholders, outline a high-level timeline, and capture initial risks.
2. **Planning** — Break scope into shippable increments, build a prioritized backlog with acceptance criteria and estimates, define the Definition of Done, and document an initial QA/test approach.
3. **Execution & Tracking** — Manage day-to-day delivery using a project board (Backlog → Ready → In Progress → In Review → QA → Done), short regular ceremonies (daily standups, weekly delivery syncs, sprint/milestone demos), and a PR process that requires CI checks and at least one approval before merge.
4. **Release** — Follow a standardized release checklist (acceptance criteria met, CI/security checks passing, release notes drafted, rollback plan documented, smoke tests prepared), deploy through staging to production, verify post-deploy, and announce to stakeholders.
5. **Retrospective** — After sprints, releases, milestones, or incidents, capture what went well, what to improve, and a small set of owned action items tracked in the backlog.

---

## Personas & Roles

| Role | Responsibilities |
|---|---|
| **Project Manager (PM)** | Coordinates schedules, delivery plans, risks, and stakeholder communications |
| **Product Manager (PdM)** | Defines outcomes, prioritizes the backlog, and measures impact |
| **Developers** | Implement and test work, surface technical risks |
| **QA / Testing** | Validates acceptance criteria and overall quality |
| **Stakeholders** | Provide input, review progress, and give approvals |

---

## Communication Strategies

- **Cadences:** Weekly PM + PdM alignment syncs, daily standups, regular sprint/milestone demos, and monthly stakeholder updates.
- **Templates:** Standardized formats for weekly status reports and incident communications keep messaging consistent.
- **Single Source of Truth:** All project state, decisions, and risk tracking live in a shared project board and risk register so every team member works from the same information.
- **Escalation Path:** Team triage → PM/product leadership → sponsor-level escalation. Security incidents follow a dedicated on-call notification path.

---

## Quality Assurance Practices

- Unit tests are expected for all new logic.
- Integration and end-to-end smoke tests are added where appropriate.
- CI pipelines run automated tests, linting, and security scans on every PR.
- Manual QA is performed when needed to confirm feature acceptance criteria.
- Pull requests require passing CI checks and at least one peer approval before merge.
- Releases include a pre-deploy smoke-test suite and a documented rollback/mitigation plan.

---

## Process Documents

| Document | Description |
|---|---|
| [Project Management Overview](octoacme-project-management-overview.md) | High-level overview of OctoAcme's end-to-end process |
| [Project Initiation Guide](octoacme-project-initiation.md) | How to kick off a project: one-pager, stakeholders, risk baseline |
| [Project Planning](octoacme-project-planning.md) | Backlog creation, acceptance criteria, Definition of Done |
| [Execution & Tracking](octoacme-execution-and-tracking.md) | Board setup, ceremonies, PR workflow, and progress tracking |
| [Risk Management & Communication](octoacme-risks-and-communication.md) | Risk register, escalation paths, and communication templates |
| [Release & Deployment Guide](octoacme-release-and-deployment.md) | Release checklist, staging, production deploy, and announcements |
| [Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md) | Retro formats, action item tracking, and improvement loops |
| [Roles and Personas](octoacme-roles-and-personas.md) | Detailed responsibilities for each role on a delivery team |
