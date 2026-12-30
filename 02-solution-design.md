# Phase 3: IAM Solution Design

[Back to overview](README.md) | [Phase 2: Readiness assessment](01-readiness-assessment.md)

**Goal:** design IAM solutions for TechCorp's two focus areas: user lifecycle management and access control. Both are built on Microsoft Entra ID.

**Full document:** [IAM Solution Design (PDF)](TechCorp_IAM_Solution_Design.pdf)

## Solution 1: Automated user lifecycle

**Problem:** onboarding and offboarding are hard to manage, and manual work leads to errors.

```mermaid
flowchart LR
    A[HR system records the change] --> B[Entra ID updates the account]
    B --> C[SCIM updates connected apps]
    C --> D[Audit log records it]
```

| Stage | What happens | Result |
|---|---|---|
| **Joiner** | Entra ID provisions the account with birthright access plus the access the role needs | Ready to work on day one |
| **Mover** | New role permissions are added and old ones are removed | No privilege creep |
| **Leaver** | The account is disabled, open sessions end, and access to connected tools is removed | No orphaned accounts |

**Technologies:** HR system connection, Entra Lifecycle Workflows, SCIM

**Implementation**
1. Clean up HR records, such as job title, manager and end date.
2. Connect the HR system to Entra ID and test with a small group.
3. Build and test the joiner, mover and leaver workflows.
4. Connect apps in order of risk, then expand by region.

## Solution 2: Stronger access control

**Problem:** critical data and systems need better protection.

### Role-based access control (RBAC)

Permissions are attached to roles, and users are assigned to roles.

| Example role | Can access | Cannot access |
|---|---|---|
| All employees | Email, chat, HR self-service | Department systems |
| Finance Analyst | Finance reports, invoicing | Source code, payroll changes |
| Software Developer | Code repositories, test systems | Finance data, live customer data |
| Help Desk Agent | Ticketing, standard password resets | Admin accounts |

### Least privilege

Everyone starts with birthright access and their role. Anything more needs approval.

```mermaid
flowchart LR
    A[User requests access] --> B[Manager confirms the need]
    B --> C[Access granted with an end date]
    C --> D[Reviewed regularly]
```

### Multi-factor authentication (MFA)

Required for administrators first, because their accounts can do the most damage, and then for all users.

**Technologies:** Entra ID groups and roles, Entitlement Management, Conditional Access, Microsoft Authenticator, Privileged Identity Management (PIM), Access Reviews

**Implementation**
1. Define roles with department managers, starting with critical systems.
2. Turn on MFA for administrators, then for all users by region.
3. Move users from individual permissions to roles.
4. Start the request process and regular access reviews.

## How it helps the business

- **Security:** fewer orphaned accounts, and less damage from a stolen password
- **User experience:** access on day one, and one login with SSO
- **Efficiency:** automation replaces manual steps for 150,000+ employees
- **Competitive edge:** teams start faster and new cloud services can be added safely

## Why these choices

| Choice | Why | Instead of |
|---|---|---|
| HR as the starting point | HR knows first when someone joins, moves or leaves | Emails and manual tickets |
| Microsoft Entra ID | Accounts, SSO, MFA, requests and reviews on one platform | Okta, or several separate tools |
| RBAC | Simpler than managing permissions person by person | Individual permissions |
| MFA for administrators first | Protects the highest-risk accounts right away | Everyone on the same day |
| Rollout in stages | Problems are found early, while few people are affected | One company-wide launch |

## Assumptions to confirm

- Which HR system is used, and whether its records are accurate
- Which Microsoft licenses are owned, since some features need Entra ID P2 or Entra ID Governance
- Which older apps cannot connect to Entra ID directly
- Which privacy laws, such as GDPR, affect employee data in each country

This is a design on paper. It was not built in a live Entra ID environment.
