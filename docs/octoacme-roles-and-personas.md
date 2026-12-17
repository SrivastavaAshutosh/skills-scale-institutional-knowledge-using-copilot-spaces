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

The following cross-functional roles make specialist responsibilities and handoffs explicit across the project lifecycle. A person may cover more than one role on a smaller team, but ownership for each responsibility should remain clear.

## Business Analysts

### Role Summary
Business Analysts turn stakeholder needs and product goals into clear, traceable requirements that the delivery team can estimate, build, and verify.

### Responsibilities
- Elicit and document business needs, workflows, constraints, and assumptions
- Translate needs into requirements and acceptance criteria with the Product Manager
- Track requirement changes, dependencies, and decisions
- Confirm that proposed solutions address the agreed business need

### Goals
- Give the team a shared understanding of the problem and expected outcomes
- Reduce ambiguity and late changes caused by missing requirements
- Keep requirements traceable to acceptance and validation

### Typical Communication
- Requirements and acceptance criteria in backlog items
- Workshops and reviews with stakeholders and the Product Manager
- Clarifications with Developers and QA/Testing during refinement and delivery

### Collaboration
Business Analysts work with the Product Manager to keep requirements aligned with product outcomes, and with the Project Manager to surface dependencies and changes that affect the plan. They collaborate with Developers on feasibility and with QA/Testing on criteria that can be verified; Stakeholders validate that the documented needs are accurate.

---

## UX/Product Designers

### Role Summary
UX/Product Designers research user needs and shape accessible, usable product experiences through flows, prototypes, and design specifications.

### Responsibilities
- Conduct or synthesize user research and identify usability needs
- Create and maintain user flows, prototypes, and interaction designs
- Consider accessibility and consistency in design decisions
- Validate designs with users or stakeholders and incorporate feedback

### Goals
- Make product experiences useful, understandable, and accessible
- Reduce design uncertainty before implementation
- Ensure delivered interactions support the intended user outcomes

### Typical Communication
- Design reviews, prototypes, and user research findings
- Handoffs and ongoing clarification with Developers
- Usability and accessibility findings shared with QA/Testing and the Product Manager

### Collaboration
UX/Product Designers align with the Product Manager on user outcomes and priorities, and with Business Analysts on user needs and requirements. They work with Developers to assess feasibility and clarify handoffs, with QA/Testing to include usability and accessibility in validation, and with Stakeholders to gather feedback.

---

## Technical Leads/Architects

### Role Summary
Technical Leads/Architects guide technical direction and integration so the solution is maintainable, reliable, and aligned with product needs.

### Responsibilities
- Guide architecture and technical design decisions
- Identify technical risks, integration points, and cross-team dependencies
- Establish and communicate engineering standards relevant to the work
- Support Developers with design choices and resolve technical blockers
- Coordinate technical input to test strategy and release readiness

### Goals
- Enable a coherent, maintainable implementation
- Surface technical trade-offs and risks early
- Support consistent quality across components and teams

### Typical Communication
- Technical design documents and architecture decision records
- Design and code reviews with Developers
- Risk and dependency updates with the Project Manager and Product Manager

### Collaboration
Technical Leads/Architects work with Developers on implementation and with QA/Testing on testability and technical quality. They inform the Project Manager about technical risks and dependencies, explain trade-offs to the Product Manager, and coordinate with Security/Privacy Leads and DevOps/SREs on controls and operational requirements.

---

## DevOps/Site Reliability Engineers (SREs)

### Role Summary
DevOps/SREs enable repeatable delivery and support service reliability, observability, and operational readiness.

### Responsibilities
- Maintain or enable build, test, and deployment pipelines and environments
- Define operational signals, monitoring, and alerting with the delivery team
- Assess reliability and deployment risks and support mitigation planning
- Prepare operational handoffs and participate in incident readiness as agreed

### Goals
- Make releases repeatable and observable
- Reduce deployment risk and improve service reliability
- Ensure teams can detect and respond to operational problems

### Typical Communication
- Pipeline, environment, and deployment documentation
- Operational readiness and reliability reviews
- Release coordination and incident handoffs

### Collaboration
DevOps/SREs partner with Developers and Technical Leads/Architects on pipelines, infrastructure, and service health, and with QA/Testing on representative test environments. They coordinate release risks and readiness with the Project Manager, align operational controls with Security/Privacy Leads, and provide Support/Success Representatives with relevant support and escalation information.

---

## Security/Privacy Leads

### Role Summary
Security/Privacy Leads help teams identify and address security, privacy, and compliance risks throughout delivery.

### Responsibilities
- Identify applicable security, privacy, and compliance requirements
- Facilitate threat and privacy risk assessments as appropriate
- Recommend controls and review mitigations for identified risks
- Advise on security/privacy verification and incident escalation paths

### Goals
- Address risks early rather than defer them to release
- Make required controls and security/privacy decisions visible
- Help deliver solutions that protect users and organizational data

### Typical Communication
- Risk assessments, control requirements, and review findings
- Security/privacy guidance for design and implementation
- Escalations through the applicable incident or risk process

### Collaboration
Security/Privacy Leads work with Technical Leads/Architects and Developers to identify and implement mitigations, and with QA/Testing to verify relevant controls. They advise the Project Manager on risks and escalation, help the Product Manager understand user and product trade-offs, and engage Stakeholders when decisions or approvals are required.

---

## Data/Analytics Leads

### Role Summary
Data/Analytics Leads define how teams will measure product outcomes and ensure the data used for decisions is meaningful and trustworthy.

### Responsibilities
- Translate success metrics into measurement and instrumentation requirements
- Define event, data, and reporting needs with relevant teams
- Check that data quality and metric definitions support reliable interpretation
- Analyze results and explain limitations or notable changes

### Goals
- Make success metrics measurable and interpretable
- Enable evidence-informed product and delivery decisions
- Avoid misleading conclusions from incomplete or inconsistent data

### Typical Communication
- Metric definitions and instrumentation requirements
- Dashboards and analysis shared with the Product Manager and Project Manager
- Data validation needs communicated to Developers and QA/Testing

### Collaboration
Data/Analytics Leads partner with the Product Manager to connect metrics to product goals and with the Project Manager to support progress and outcome reporting. They coordinate instrumentation with Developers, data validation with QA/Testing, and metric assumptions with Stakeholders.

---

## Customer Support/Success Representatives

### Role Summary
Customer Support/Success Representatives bring customer issues and readiness needs into project decisions and help teams prepare for post-release support.

### Responsibilities
- Share customer questions, feedback, and issue trends with the team
- Identify support, documentation, and training needs for planned changes
- Prepare or coordinate customer-facing support guidance
- Route post-release issues and feedback to the appropriate owners

### Goals
- Prepare support teams and customers for changes
- Shorten the path from customer feedback to investigation
- Help teams identify customer impact and recurring problems

### Typical Communication
- Support-readiness reviews and customer-facing guidance
- Release notes and escalation contacts
- Issue reports and feedback summaries after release

### Collaboration
Customer Support/Success Representatives coordinate with the Product Manager on customer impact and feedback priorities, and with the Project Manager on release communications and readiness. They work with Developers and QA/Testing to reproduce and validate issues, and with DevOps/SREs on operational escalation and incident handoffs.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

