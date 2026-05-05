# OctoAcme Project Management Docs

## Overview

OctoAcme uses a **customer-centric, iterative project management framework** designed to deliver consistent, customer-focused results. Our approach emphasizes:

- **Customer-first prioritization**: Every decision is grounded in delivering customer value and usability.
- **Iterative delivery**: We deliver small, testable increments rather than big-bang releases, enabling rapid feedback and course correction.
- **Clear ownership**: Each project has a named Project Manager and Product Lead with explicit responsibilities.
- **Data-informed decisions**: We measure impact through success metrics and adapt based on evidence.
- **Psychological safety**: We encourage feedback, learning, and candor from all team members.

## Project Lifecycle

OctoAcme follows a five-phase project lifecycle:

1. **Initiation**: Define the problem statement, identify stakeholders, establish success criteria, and decide go/no-go for planning.
2. **Planning**: Break work into shippable increments, identify dependencies and risks, estimate scope, and create a release plan.
3. **Execution**: Manage day-to-day delivery through daily standups, code reviews, testing, and continuous progress tracking.
4. **Release**: Deploy features to production following pre-flight checks, security scans, smoke tests, and rollback plans.
5. **Close & Retrospective**: Capture learnings, convert them to action items, and implement continuous improvements.

## Key Artifacts

- **Project Charter / One-pager**: Problem statement, goal, success metrics, stakeholders, timeline.
- **Roadmap and Release Plan**: High-level timeline, milestones, release schedule.
- **Sprint/Iteration Backlog**: Prioritized backlog with acceptance criteria and story estimates.
- **Acceptance Criteria & Definition of Done**: Clear quality standards for each work item.
- **Risk Register**: Ongoing tracking of identified risks, impact, likelihood, owners, and mitigation plans.
- **Retrospective Notes & Action Items**: Lessons learned and continuous improvement initiatives.

## Core Roles and Responsibilities

**Project Manager (PM)**
- Coordinates delivery, manages timelines, risks, and communications.
- Maintains project plans, facilitates meetings, and ensures transparent reporting.

**Product Manager (PdM)**
- Defines what should be built to maximize customer and business value.
- Prioritizes the backlog, validates solutions, and measures success metrics.

**Developers**
- Implement features to meet acceptance criteria.
- Write and maintain tests, participate in code reviews, and identify technical risks.

**QA/Testing**
- Validate quality and acceptance criteria through unit, integration, and end-to-end testing.
- Perform security scanning and manual feature acceptance.

**Stakeholders**
- Provide inputs, approvals, and guidance at decision gates.

## Communication Cadence

- **Weekly PM + PdM Sync**: Alignment on priorities, risks, and blockers.
- **Twice-Weekly Delivery Team Standups**: Progress updates, blocker resolution, dependency coordination.
- **Monthly Stakeholder Updates**: Status, milestones, and high-level decisions.
- **Ad-hoc Escalations**: Risk or blocker escalation paths for immediate attention.

## Quality Assurance Approach

Quality is built throughout the project lifecycle:
- **Unit and integration tests** for all new logic.
- **End-to-end smoke tests** for critical flows before release.
- **CI security scanning** to identify vulnerabilities early.
- **Manual QA** for feature acceptance and usability validation.
- **Rollback plans** documented for every release to minimize production risk.

## Continuous Improvement

After each sprint, release, or milestone, OctoAcme holds structured **retrospectives** to:
- Identify what went well and what could improve.
- Generate actionable items with clear owners and due dates.
- Measure the impact of improvements and celebrate successes.

---

## Project Management Docs Index

For detailed guidance on each phase and process, refer to the documents below:

- [Project Management Overview](./octoacme-project-management-overview.md) — High-level introduction to OctoAcme's approach, principles, and key artifacts.
- [Project Initiation Guide](./octoacme-project-initiation.md) — Steps to validate work, align stakeholders, and create a lightweight plan.
- [Project Planning](./octoacme-project-planning.md) — How to break work into shippable increments, estimate scope, and manage dependencies.
- [Execution & Tracking](./octoacme-execution-and-tracking.md) — Day-to-day execution, team rhythm, PR workflows, quality assurance, and metrics.
- [Risk Management & Communication](./octoacme-risks-and-communication.md) — Risk registers, stakeholder communication templates, and escalation paths.
- [Release & Deployment Guide](./octoacme-release-and-deployment.md) — Pre-release requirements, deployment checklists, rollback procedures, and release notes.
- [Retrospective & Continuous Improvement](./octoacme-retrospective-and-continuous-improvement.md) — Running retrospectives and converting learnings into action items.
- [Roles and Personas](./octoacme-roles-and-personas.md) — Detailed role descriptions and responsibilities for all key positions.

---

## How to Use These Docs

1. **New to OctoAcme?** Start with [Project Management Overview](./octoacme-project-management-overview.md) for a quick orientation.
2. **Starting a new project?** Follow the [Project Initiation Guide](./octoacme-project-initiation.md) and [Project Planning](./octoacme-project-planning.md).
3. **In execution phase?** Refer to [Execution & Tracking](./octoacme-execution-and-tracking.md) for daily guidance.
4. **Preparing a release?** Check [Release & Deployment Guide](./octoacme-release-and-deployment.md).
5. **Need process context?** Use the [Roles and Personas](./octoacme-roles-and-personas.md) guide to understand responsibilities.

Keep the Project Charter updated in your project repository. For Copilot Spaces integration, add process-specific docs to `.copilot/` to provide context-aware guidance.

---

## Purpose of This Knowledge Base

This documentation centralizes OctoAcme's project management practices to:
- **Reduce knowledge silos** by capturing tacit team insights in searchable, versioned artifacts.
- **Accelerate onboarding** by giving new team members equal access to processes, decisions, and rationale.
- **Enable consistency** across projects through standardized, repeatable workflows.
- **Support continuous improvement** by maintaining living documentation that evolves with team learnings.
- **Minimize single-person dependency** by ensuring critical processes are documented and accessible to all.