# AI Risk Management Lifecycle

AI risk management identifies, assesses, treats, and monitors risks throughout an AI system's lifecycle. It asks who may be affected, how harm could occur, and who is accountable for mitigation.

## Lifecycle

1. Map: define intended use, users, affected groups, context, dependencies, and foreseeable misuse.
2. Measure: assess hazards, likelihood, severity, exposure, and uncertainty.
3. Manage: prioritize mitigations, assign owners, define residual-risk acceptance, and escalation.
4. Govern: maintain policies, documentation, oversight, auditability, and review cadence.

Revisit the process when data, model, workflow, user population, or operating environment changes.

## Risk register

Record the risk scenario, affected stakeholders, trigger, likelihood and impact rationale, existing controls, evidence, residual risk, owner, due date, monitoring signal, and incident procedure. Avoid reducing complex harms to one score without explaining assumptions.

## Example: resume-screening assistant

Risks include proxy discrimination from historical hiring data, inaccessible workflows, fabricated explanations, recruiter automation bias, applicant privacy exposure, and behavior changes after a model update.

Controls may include subgroup evaluation, meaningful human review, candidate appeal paths, data minimization, output provenance, version pinning, and periodic audits. Human review is meaningful only when reviewers have authority, time, and evidence to challenge outputs.

## Release gates

Define prohibited uses, limitations, minimum performance criteria, subgroup tests, security/privacy evidence, fallback and rollback procedures, user disclosure, incident ownership, and monitoring. Record who accepts residual risks.

## Common mistakes

A checklist cannot replace context-specific analysis. Accuracy alone does not measure workflow harm. Vendor assurances do not replace independent testing. Monitoring and incident ownership must continue after launch.

References:
- NIST AI Risk Management Framework: https://www.nist.gov/itl/ai-risk-management-framework
- ISO/IEC 23894, AI risk management guidance.

Educational note, not legal advice. Applicable obligations depend on jurisdiction, sector, and use case.
