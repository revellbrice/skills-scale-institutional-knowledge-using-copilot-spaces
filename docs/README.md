# OctoAcme Project Management Docs

Welcome to the OctoAcme Project Management documentation. This collection provides comprehensive guidance for running projects at OctoAcme, from initiation through retrospective and continuous improvement.

## Quick Links to Process Documents

- **[OctoAcme Project Management Overview](./octoacme-project-management-overview.md)** — Concise introduction to our approach, roles, and key artifacts
- **[Project Initiation Guide](./octoacme-project-initiation.md)** — Steps to validate and authorize work, align stakeholders, and create a lightweight plan
- **[Project Planning](./octoacme-project-planning.md)** — Turn approved initiatives into actionable plans and backlog for delivery
- **[Execution & Tracking](./octoacme-execution-and-tracking.md)** — Guidance for managing day-to-day execution and tracking progress toward milestones
- **[Risk Management & Communication](./octoacme-risks-and-communication.md)** — Identify, manage, and communicate risks and dependencies
- **[Release & Deployment Guide](./octoacme-release-and-deployment.md)** — Standardize releases to production and reduce risk
- **[Retrospective & Continuous Improvement](./octoacme-retrospective-and-continuous-improvement.md)** — Capture learnings and convert them into actionable improvements
- **[Roles and Personas](./octoacme-roles-and-personas.md)** — Definitions of typical roles and responsibilities at OctoAcme

---

## OctoAcme Project Management Overview

### Core Approach & Principles

OctoAcme operates on a structured yet iterative project lifecycle that prioritizes customer value, clear ownership, and data-informed decision-making. The organization applies a five-phase approach spanning **Initiation → Planning → Execution → Release → Retrospective**, with distinct gates and deliverables at each stage. Core principles emphasize psychological safety, small incremental deliveries, and transparent communication across cross-functional teams. Each project is governed by a **Project Manager** (who coordinates delivery and timelines) and a **Product Manager** (who defines outcomes and measures success), working alongside developers, QA specialists, and stakeholders to ensure alignment and accountability.

### Workflows & Execution Rhythm

The team maintains a steady cadence through **daily standups (15 min)**, **weekly delivery syncs**, and **sprint-based iterations** using a GitHub Projects board with columns: Backlog → Ready → In Progress → In Review → QA → Done. Work is broken into small pull requests (≤400 lines when possible) with clear acceptance criteria, automated CI testing, and mandatory code review approval before merging. Planning activities include T-shirt sizing, Definition of Done documentation, dependency mapping, and risk identification. Execution is tracked via velocity metrics and burndown, with a formal escalation path for blockers: team-level triage → PM escalation to Product Lead → sponsor-level intervention for business-impacting issues.

### Risk Management & Communication Strategy

OctoAcme maintains a live **Risk Register** tracking ID, description, impact, likelihood, owner, and mitigation status, reviewed weekly during syncs. Stakeholders are segmented by communication need (engineering, sales, support, sponsors), receiving regular **weekly status updates** summarizing progress, next steps, risks, and decisions required. Incident communication follows a blameless retrospective model with triage summary, actions, and expected timeline. Cross-team dependencies are marked on the project board and escalated during weekly syncs to prevent delays.

### Quality Assurance & Continuous Improvement

Quality gates include **unit tests for new logic**, **integration tests where applicable**, **end-to-end smoke tests** before release, and **security scanning in CI**. Manual QA validates feature acceptance against documented criteria. Each sprint or milestone concludes with a **Demo/Review**, and retrospectives are held post-sprint or after incidents to capture learnings, identify 2–3 actionable improvements, and track their implementation. Release management includes pre-release verification (passing CI, security scans, release notes, rollback plans) and post-deploy monitoring, with a documented incident playbook for rapid rollback and root-cause analysis if production issues occur.

---

## How to Use These Docs

- **Getting Started?** Begin with the [Project Management Overview](./octoacme-project-management-overview.md) for a high-level orientation.
- **Starting a New Project?** Follow the [Project Initiation Guide](./octoacme-project-initiation.md) to validate and authorize work.
- **Ready to Build?** Use [Project Planning](./octoacme-project-planning.md) to structure your backlog and timeline.
- **Executing?** Reference [Execution & Tracking](./octoacme-execution-and-tracking.md) for day-to-day guidance.
- **Managing Risk?** Consult [Risk Management & Communication](./octoacme-risks-and-communication.md) for issue escalation and stakeholder updates.
- **Preparing to Release?** Use [Release & Deployment Guide](./octoacme-release-and-deployment.md) to ensure quality and safety.
- **Wrapping Up?** Run a retrospective using [Retrospective & Continuous Improvement](./octoacme-retrospective-and-continuous-improvement.md) to capture learnings.

For role-specific guidance, see [Roles and Personas](./octoacme-roles-and-personas.md).

---

## Contributing to Process Docs

Found a gap or want to improve these docs? Use the **[Add Content to Project Management Process Docs](../.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml)** issue template to request updates or propose new content.
