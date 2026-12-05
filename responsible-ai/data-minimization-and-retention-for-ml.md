# Data Minimization and Retention for ML Systems

Responsible ML begins before training. Collecting and retaining more personal data than a task needs increases privacy, security, compliance, and operational risk.

## Data minimization
For each field, ask: What purpose requires it? Can a coarser or derived value work? Who needs access? How long is it needed? Could linkage expose sensitive information? Do not collect a field merely because it might be useful someday.

## Retention lifecycle
Define retention separately for raw records, cleaned datasets, feature tables, logs/traces, model artifacts, backups, and exports. Deleting a source row does not automatically remove it from cached datasets, embeddings, or backups.

## Practical controls
- Separate identifiers from analytical features where possible.
- Apply least-privilege access and audit sensitive-data access.
- Encrypt data in transit and at rest.
- Use synthetic or appropriately de-identified data for demos.
- Set documented deletion and backup-expiry procedures.
- Avoid logging full prompts or personal fields unless necessary.

Pseudonymization is not anonymization: linked data may still identify a person.

## ML-specific complications
Training can encode information from records even after the original dataset is deleted. Depending on the system and obligations, retraining, machine unlearning, or documented residual-risk controls may be needed. Embeddings can also reveal information and should be handled according to source sensitivity.

## Governance checklist
Document purpose, lawful basis where applicable, data categories, owners, retention periods, access roles, deletion workflow, incident response, and vendor sharing. Requirements vary by jurisdiction and use case; obtain appropriate legal review for real deployments.

## References
- NIST Privacy Framework: https://www.nist.gov/privacy-framework
- GDPR principles: https://eur-lex.europa.eu/eli/reg/2016/679/oj

**Practice:** create a data inventory for a student recommendation app and justify every collected field and its retention period.
