# OctoAcme RACI & Ownership Matrix

## Purpose
This template helps project teams quickly map roles to responsibilities across the project lifecycle. Use it at kickoff to establish clear ownership and revisit it when the team composition changes.

## How to use
1. Copy this template into your project folder or project management tool.
2. Replace `R` (Responsible), `A` (Accountable), `C` (Consulted), and `I` (Informed) with the actual role or person for your project.
3. Confirm the matrix with the team during the kickoff meeting and update it as needed.

### Key
| Symbol | Meaning |
|--------|---------|
| **R** | **Responsible** – does the work |
| **A** | **Accountable** – owns the outcome and signs off |
| **C** | **Consulted** – provides input before/during |
| **I** | **Informed** – kept up to date on progress/decisions |

---

## Lifecycle Phases × Roles Matrix

> **Roles column headers**: PM = Project Manager · PdM = Product Manager · Dev = Developer · QA = QA/Testing · UX = UX/UI Designer · TW = Technical Writer · DevOps = DevOps Engineer · CSS = Customer Support Specialist

| Activity / Artifact | PM | PdM | Dev | QA | UX | TW | DevOps | CSS |
|---|---|---|---|---|---|---|---|---|
| **Initiation** | | | | | | | | |
| Problem statement & project charter | A | R | C | I | C | I | I | C |
| Stakeholder identification | A | R | I | I | I | I | I | C |
| High-level timeline / kick-off | R/A | C | C | I | I | I | C | I |
| **Planning** | | | | | | | | |
| Roadmap & release plan | C | A/R | C | C | C | I | C | I |
| Sprint/iteration backlog grooming | R | A | R | C | C | I | C | I |
| Risk register | A/R | C | C | C | I | I | C | I |
| Environment & infrastructure plan | C | I | C | C | I | I | A/R | I |
| Design specifications & prototypes | I | C | C | I | A/R | I | I | I |
| Documentation plan | C | C | I | C | I | A/R | I | I |
| **Execution** | | | | | | | | |
| Feature development | I | A | R | C | C | I | C | I |
| UI / UX implementation review | I | C | R | C | A | I | I | I |
| Test case authoring & execution | C | I | C | A/R | C | I | C | I |
| CI/CD pipeline maintenance | C | I | C | C | I | I | A/R | I |
| Draft user-facing documentation | I | C | C | C | C | A/R | I | I |
| **Release** | | | | | | | | |
| Release readiness sign-off | A | C | C | R | C | C | C | I |
| Deployment execution | C | I | C | I | I | I | A/R | I |
| Release notes publication | C | C | C | C | I | A/R | I | C |
| User communications (announcements) | C | C | I | I | I | C | I | A/R |
| **Retrospective & Continuous Improvement** | | | | | | | | |
| Retrospective facilitation | A/R | C | C | C | C | C | C | C |
| Action item tracking | A/R | C | C | C | C | C | C | C |
| Process doc updates | C | C | C | C | C | A/R | C | I |
| Customer feedback synthesis | C | A | I | I | I | I | I | R |

---

## Common Artifact Ownership

| Artifact | Accountable Owner | Primary Contributors |
|---|---|---|
| Project Charter / One-pager | Project Manager | Product Manager, key stakeholders |
| Roadmap | Product Manager | Project Manager, Developers, UX |
| Sprint Backlog | Project Manager | Product Manager, Developers, QA |
| Risk Register | Project Manager | All roles as risks are identified |
| Design Files / Prototypes | UX/UI Designer | Product Manager, Developers |
| Test Plan & Test Cases | QA | Developers, UX/UI Designer |
| CI/CD & Infrastructure Docs | DevOps Engineer | Developers, Project Manager |
| User Guides & Help Content | Technical Writer | Developers, QA, Product Manager |
| Release Notes | Technical Writer | Developers, QA, Customer Support |
| Retrospective Notes & Actions | Project Manager | All roles |
| Incident Post-mortem | DevOps Engineer | Project Manager, Developers, QA |
| Customer Feedback Report | Customer Support Specialist | Product Manager |

---

## Notes
- This matrix is a **template**. Adjust roles, symbols, and rows to fit your project's actual team structure.
- When a role is vacant, assign ownership to the nearest equivalent or escalate to the Project Manager.
- Review and update this matrix at each major phase transition.
- For full role descriptions, see [OctoAcme Roles & Personas](./octoacme-roles-and-personas.md).
