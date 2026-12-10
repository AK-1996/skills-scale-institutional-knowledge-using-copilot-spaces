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

## Release Managers

### Role Summary
Release Managers coordinate release readiness and delivery to production. They balance schedule, quality, risk, rollback planning, and stakeholder communication.

### Responsibilities
- Plan deployment windows and release sequencing
- Coordinate go/no-go decisions with delivery and quality leads
- Maintain rollback and mitigation plans
- Verify release notes, production checks, and stakeholder announcements
- Track release readiness issues and unresolved risks

### Goals
- Deliver releases predictably with minimal operational disruption
- Ensure rollback and mitigation options are ready before deployment
- Keep stakeholders informed of release status and impact

### Interactions with Existing Roles
- Works with Project Managers on schedules, dependencies, and release risks
- Works with Developers on release candidates, deployment requirements, and rollback steps
- Works with QA/Testing on release validation and acceptance evidence
- Works with Stakeholders on timing, communications, and post-release status

### Typical Communication
- Release readiness and go/no-go reviews
- Deployment plans and rollback checklists
- Release announcements and post-deployment updates

---

## QA/Testing Leads

### Role Summary
QA/Testing Leads own the overall quality strategy and acceptance-quality gates. They help the team turn requirements into testable acceptance criteria and provide visibility into defects and coverage.

### Responsibilities
- Define test strategy, test scope, and quality gates
- Assess test coverage and prioritization
- Coordinate defect triage and validation
- Review acceptance criteria for testability
- Provide quality risk and readiness assessments

### Goals
- Detect defects early and prevent regressions
- Ensure acceptance criteria are measurable and validated
- Improve testability and quality practices across delivery work

### Interactions with Existing Roles
- Partners with Product Managers to clarify acceptance criteria and expected outcomes
- Works with Developers on test design, testability, defect resolution, and regression coverage
- Works with Project Managers to report quality risks and readiness
- Works with Release Managers to confirm release validation and smoke-test results

### Typical Communication
- Test plans and quality-readiness reports
- Defect triage and acceptance reviews
- Release go/no-go and sign-off discussions

---

## Scrum Masters / Delivery Facilitators

### Role Summary
Scrum Masters and Delivery Facilitators help teams maintain a sustainable flow of work. They facilitate agreed ceremonies, surface impediments, and encourage continuous improvement without taking ownership of delivery decisions.

### Responsibilities
- Facilitate planning, standups, reviews, and retrospectives
- Identify and help remove team-level delivery impediments
- Promote clear backlog readiness and agreed working agreements
- Coach teams on process consistency and psychological safety
- Highlight recurring flow, capacity, and dependency issues

### Goals
- Improve delivery flow and predictable team cadence
- Reduce avoidable meetings and coordination delays
- Create a safe environment for transparency and improvement

### Interactions with Existing Roles
- Works with Developers on blockers, capacity, and agreed team practices
- Works with Project Managers on dependencies, risks, and delivery coordination
- Works with Product Managers on backlog readiness and priority trade-offs
- Works with Stakeholders to ensure ceremonies and updates meet agreed communication needs

### Typical Communication
- Daily or team standups
- Sprint and backlog readiness sessions
- Retrospectives and improvement action follow-up

---

## Security Leads / Security Champions

### Role Summary
Security Leads and Security Champions provide security guidance throughout project delivery. They identify security risks, promote secure practices, and coordinate escalation or incident follow-through.

### Responsibilities
- Review architecture and implementation for security risks
- Set required security controls and evidence
- Support threat modeling and vulnerability triage
- Coordinate security incident or escalation procedures
- Track remediation actions and residual risk

### Goals
- Reduce exploitable and compliance risks
- Integrate security checks into normal delivery
- Ensure security decisions have clear owners and escalation paths

### Interactions with Existing Roles
- Works with Developers on secure design, implementation, and remediation
- Works with QA/Testing Leads on security testing and validation
- Works with Project Managers to document security risks, owners, mitigations, and escalations
- Works with Release Managers on security sign-off and deployment restrictions

### Typical Communication
- Threat modeling and security design reviews
- Vulnerability triage and remediation updates
- Security risk reviews and incident coordination

---

## Business Analysts

### Role Summary
Business Analysts clarify business needs and translate stakeholder context into actionable requirements. They help ensure that the team builds the right solution and has enough detail to validate it.

### Responsibilities
- Discover and document business processes and stakeholder needs
- Analyze requirements, assumptions, constraints, and dependencies
- Produce traceable, testable acceptance criteria
- Support prioritization and scope discussions
- Validate that delivered outcomes match the agreed need

### Goals
- Reduce ambiguity and rework caused by unclear requirements
- Connect stakeholder needs to measurable product outcomes
- Improve traceability from business need to implementation

### Interactions with Existing Roles
- Partners with Product Managers on outcomes, prioritization, and requirement validation
- Works with Developers on feasibility, scenarios, and implementation detail
- Works with QA/Testing Leads on acceptance criteria and test scenarios
- Works with Project Managers on scope, dependencies, decisions, and stakeholder alignment

### Typical Communication
- Discovery sessions and requirement workshops
- Process maps, decision logs, and acceptance criteria reviews
- Stakeholder walkthroughs and business validation

---

## Operations / Support Leads

### Role Summary
Operations and Support Leads ensure the service is ready to run and supportable after release. They represent operational health, monitoring, incident readiness, and the end-user support handoff.

### Responsibilities
- Define operational readiness, monitoring, and support requirements
- Coordinate runbooks, support processes, and escalation paths
- Track production issues and known limitations
- Feed operational observations into backlog and improvement work
- Support the handoff from delivery to operations

### Goals
- Improve service reliability and supportability
- Reduce time to detect, triage, and resolve production issues
- Ensure support teams have accurate information and clear escalation routes

### Interactions with Existing Roles
- Works with Developers on observability, diagnostics, runbooks, and issue fixes
- Works with QA/Testing Leads on operational scenarios and production-like validation
- Works with Release Managers on deployment readiness and post-release verification
- Works with Project Managers on operational risks and stakeholder communications

### Typical Communication
- Operational readiness reviews
- Monitoring and incident handoffs
- Known-issue and support-status updates

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

