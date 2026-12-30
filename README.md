[![IAM Readiness Assessment: joiner, mover, leaver](iam-banner.gif)](02-solution-design.md)

# IAM Readiness Assessment: TechCorp (Simulation)

An identity and access management (IAM) case study: assessing a large company's IAM readiness, designing solutions, and planning the rollout.

> **Note:** Completed as part of the Tata Cybersecurity Analyst job simulation on Forage. TechCorp is a fictional client. This is practice work, not paid or client experience.

## Scenario

TechCorp is a global technology company with 150,000+ employees in 100+ countries. It is moving to the cloud and is concerned about data breaches. It already has an IAM strategy and wants to know whether that strategy still fits its needs.

My role in the simulation is IAM developer on a consulting team.

## Progress

| Phase | Focus | Status |
|---|---|---|
| 1. IAM fundamentals | Core concepts and case studies | Complete |
| 2. Readiness assessment | Key considerations, steps and checklist | Complete: [read it here](01-readiness-assessment.md) |
| 3. Solution design | Automated user lifecycle and stronger access control | Complete: [read it here](02-solution-design.md) |
| 4. Implementation plan | Rolling out the IAM platform | Next |

## Assessment approach

```mermaid
flowchart LR
    A[Meet stakeholders] --> B[Review current strategy]
    B --> C[List systems and users]
    C --> D[Find gaps]
    D --> E[Rank risks]
    E --> F[Report findings]
```

## Concepts applied

- User lifecycle: joiner, mover, leaver
- Least privilege and privilege creep
- Role-based and attribute-based access control (RBAC and ABAC)
- Multi-factor authentication (MFA) and single sign-on (SSO)
- Access reviews, audit logs and compliance
- Gap analysis and risk ranking
- Birthright access, provisioning and de-provisioning, and SCIM

## What I learned so far

- **Name the stage and the rule separately.** When a mover keeps old access, the lifecycle stage that failed is "mover," and the principle broken is least privilege.
- **Timing matters.** A mover's old access should end when the new role starts. Too early blocks their work, and too late leaves privilege creep.
- **Specific questions are easier to check.** "Is a leaver's access disabled within 24 hours?" can be answered and measured.
- **SCIM and SSO do different jobs.** SCIM creates and removes the account. SSO controls how the person signs in.
