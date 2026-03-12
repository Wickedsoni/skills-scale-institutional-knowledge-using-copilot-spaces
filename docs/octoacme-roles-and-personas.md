# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## UX/UI Designer

### Role Summary
UX/UI Designers craft user flows, wireframes, and prototypes that ensure the product is intuitive, accessible, and visually consistent. They act as advocates for the end user throughout the project lifecycle.

### Responsibilities
- Create user journey maps, wireframes, prototypes, and high-fidelity mockups
- Conduct and synthesize user research and usability testing
- Define and maintain design standards and component libraries
- Review implemented UIs for accuracy and consistency
- Collaborate on acceptance criteria to include usability and accessibility requirements

### Goals
- Deliver a consistent, accessible, and delightful user experience
- Reduce usability issues before they reach production
- Establish shared design language across teams

### Typical Communication
- Design reviews and critique sessions with Developers and Product Managers
- Shared design files (e.g., Figma) linked from the project backlog
- Participation in sprint planning to estimate design tasks

### Interactions / Collaboration
- **Product Managers**: receive feature requirements and user research priorities; provide design proposals and usability findings.
- **Developers**: handoff detailed specs and assets; review implementations and provide feedback on deviations from design.
- **Project Managers**: raise design dependencies or timeline risks; align on milestones for design deliverables.

---

## Technical Writer

### Role Summary
Technical Writers produce and maintain user-facing and internal documentation, including user guides, API references, release notes, and onboarding materials. They ensure documentation stays accurate, discoverable, and aligned with project milestones.

### Responsibilities
- Author, review, and publish user guides, help articles, and API documentation
- Draft and finalize release notes in coordination with Developers and QA
- Maintain documentation style guides and templates
- Work with engineering to document new APIs, CLIs, and configuration options
- Flag documentation gaps and deprecations as part of the release process

### Goals
- Reduce user confusion and support load through high-quality documentation
- Keep documentation in sync with product releases
- Establish a consistent voice and structure across all content

### Typical Communication
- Documentation reviews shared via pull requests or docs-as-code workflows
- Attendance at sprint reviews to capture what shipped
- Async collaboration via comments on tickets and design docs

### Interactions / Collaboration
- **Developers**: gather technical details, review code examples, and validate accuracy of API/CLI documentation.
- **Product Managers**: align documentation scope with release goals and customer priorities.
- **Project Managers**: coordinate documentation milestones and inclusion in the Definition of Done.
- **QA**: validate that documented steps match actual product behaviour before release.

---

## DevOps Engineer

### Role Summary
DevOps Engineers build and operate the continuous integration, delivery, and deployment infrastructure that enables the team to ship reliably and frequently. They bridge development and operations to improve delivery speed and system reliability.

### Responsibilities
- Design, implement, and maintain CI/CD pipelines and build automation
- Manage cloud infrastructure, environments, and configuration as code
- Monitor system health, set up alerting, and lead incident response for infrastructure issues
- Automate deployment, rollback, and scaling processes
- Identify and remediate security and compliance issues in the delivery pipeline

### Goals
- Enable fast, safe, and repeatable deployments
- Minimize mean time to recovery (MTTR) from incidents
- Improve developer productivity through reliable tooling and environments

### Typical Communication
- Infrastructure change reviews (PRs to IaC repositories)
- On-call rotation schedules and incident post-mortems
- Capacity and reliability updates during project planning

### Interactions / Collaboration
- **Developers**: provide build and deployment tooling; collaborate on environment requirements and debugging pipeline failures.
- **Project Managers**: communicate release readiness, infrastructure risks, and deployment windows.
- **QA**: coordinate environment provisioning for testing and staging; support automated test pipeline integration.

---

## Customer Support Specialist

### Role Summary
Customer Support Specialists are the primary interface between end users and the product team. They capture, triage, and relay user feedback, bug reports, and feature requests to drive product improvements and manage user expectations during incidents.

### Responsibilities
- Respond to user inquiries, troubleshoot issues, and escalate bugs to the appropriate team
- Document and track user-reported issues in the backlog with clear reproduction steps
- Communicate product updates, maintenance windows, and incident resolutions to affected users
- Synthesize support trends and surface patterns to Product Managers
- Contribute user-perspective insights to retrospectives and planning sessions

### Goals
- Resolve user issues quickly and professionally
- Reduce repeat contacts by closing feedback loops with the product team
- Improve user satisfaction and retention through proactive communication

### Typical Communication
- Support ticket updates and escalation reports
- Participation in retrospectives to share user-reported themes
- Incident communications (status pages, email updates)

### Interactions / Collaboration
- **Product Managers**: relay recurring user feedback, feature requests, and pain points to inform roadmap prioritization.
- **Developers**: escalate bugs with detailed reproduction steps; confirm fixes resolve the reported user experience.
- **Project Managers**: flag customer-impacting risks and coordinate user-facing communications around releases and incidents.
- **QA**: report user-discovered defects and validate that fixes resolve the end-user experience.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Use the [RACI & Ownership Matrix](./octoacme-raci-and-ownership-matrix.md) to map these personas to project phases and artifacts.

