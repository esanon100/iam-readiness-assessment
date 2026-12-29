# Phase 2: IAM Readiness Assessment

[Back to overview](README.md)

**Goal:** find out how TechCorp manages access today, what is missing, and what to check first.

## Key considerations

| Fact | Why it matters | What to check |
|---|---|---|
| 150,000+ employees | Managing access by hand would be slow and risky | How much of the process is automated |
| 100+ countries | Different privacy laws apply, such as GDPR in the EU | Whether access rules and records meet each one |
| Employees, partners and customers | Each group needs different access | How RBAC and ABAC separate them |
| Move to the cloud | Old and new systems must work together securely | How they connect and how legacy systems will be retired |
| Concern about data breaches | Access controls and governance must be strong | MFA, offboarding speed and log reviews |

## Assessment steps

1. **Meet stakeholders** to learn how TechCorp manages access today and what needs to be addressed.
2. **Review the current IAM strategy** to see how well it covers goal alignment, user lifecycle, access controls, compliance and governance, and integration.
3. **List systems and users** to know who works with TechCorp and who has access to what.
4. **Find gaps** by comparing where TechCorp is now with where it wants to be.
5. **Rank the risks** to triage and fix the most serious ones first.
6. **Report findings** to TechCorp's leadership, with the gaps and recommended next steps.

## Readiness checklist

### User lifecycle management
- [ ] Is a leaver's access disabled right away, or within a set limit such as 24 hours?
- [ ] Is a mover's old access removed when they start their new role?

### Access control mechanisms
- [ ] Do users have only the access their job needs?
- [ ] Is MFA required for all users?

### Compliance and governance
- [ ] Are access logs audited across the entire company, not just certain departments?
- [ ] Do managers review their team's access regularly?

### Integration with existing systems
- [ ] Is the HR system connected to IAM, so changes happen automatically?
- [ ] When a user's details change in one system, do the others update too?

### Cloud services integration
- [ ] Do cloud apps follow the same access rules as older systems?

### Enhanced user experience
- [ ] Can users reach their apps with one login (SSO)?
- [ ] Can users safely reset their own passwords without calling the help desk?

The boxes are unchecked because this is the assessment plan. The simulation did not include access to TechCorp's systems.
