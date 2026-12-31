---
title: Course overview
---
# Course overview

[Return to course home](../)

| Module | Topics | Practical activity |
| --- | --- | --- |
| 1. Identity foundations | OIDC, JWT, issuer, audience, subject, threat model | Map trust boundaries |
| 2. Entra federation | App registrations, federated credentials, tenant selection | Configure sandbox trust |
| 3. GitHub controls | Environment protection, branch restrictions, workflow permissions | Create protected workflow |
| 4. Azure authorisation | RBAC scope, Reader role, separation of duties | Inspect authorised resources |
| 5. Validation | Account context, token errors, negative access tests | Diagnose mismatches and validate denied access in sandbox |
| 6. Governance | Audit evidence, revocation, incident response | Independent configuration review |

## Practical pathway

Guided lab: configure an Entra workload identity, assign scoped Reader access, configure GitHub environment variables, run Azure Login using OIDC, inspect sandbox resources and sign out. Independent lab: reproduce the pattern in a separate authorised sandbox and document trust restrictions. No destructive operations or production writes are required.

## Assessment plan

Diagnostic pre-assessment and formative checks after each module. Proposed summative assessment: trust design (25%), federation configuration (25%), least-privilege controls (25%), validation and evidence (25%). Proposed pass threshold: 80%, with all critical security controls satisfied. Post-assessment measures knowledge gain; follow-up evaluates transfer to workplace practice. Assessment instruments are linked below; provisioned lab environments are not yet released.

## References

- [GitHub OIDC in Azure](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-azure)
- [Microsoft workload identity federation](https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation)
- [Azure RBAC](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview)

Design targets: ADDIE, revised Bloom taxonomy, Kirkpatrick evaluation, WCAG 2.2 AA and relevant ISO 21001, ISO 29993 and ISO/IEC 27001 principles. Formal conformance has not been assessed.

## Start learning

- [Module 1 — Identity foundations](../module-1/)
- [Module 2 — Microsoft Entra federation](../module-2/)
- [Module 3 — GitHub Actions security](../module-3/)
- [Module 4 — Azure RBAC and least privilege](../module-4/)
- [Module 5 — Troubleshooting and evidence](../module-5/)
- [Module 6 — Governance and lifecycle](../module-6/)
- [Guided and independent practical labs](../labs/)
- [Assessment, rubric and impact evaluation](../assessment/)
