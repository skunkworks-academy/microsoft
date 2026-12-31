---
title: Module 5 — Troubleshooting and evidence
---
# Module 5 — Troubleshooting and evidence

[Course overview](../overview/)

## Objectives
Diagnose federation failures; separate authentication and authorisation errors; document reproducible evidence.

## Lesson 1 — Failure isolation
Check the issuer, audience, exact subject, tenant and client ID when token exchange fails. Check environment selection and id-token permission if no OIDC token can be requested. An Azure authorisation error after login usually requires inspecting role assignments and scope, not issuing a new client secret.

## Lesson 2 — Evidence
Record commit SHA, workflow run ID, job outcome, authorised scope and redacted logs. Never record tokens or credentials. The verified Academy baseline completed passwordless login, account verification, scoped resource inspection and sign-out; denial of write operations was not independently tested.

## Activity
Simulation: a workflow uses environment staging while the trust is configured for azure-readonly. Identify the mismatch and propose the narrowest correction. Do not change the production trust.

## Knowledge check
Does a successful login prove Reader-only access? No; verify effective authorisation separately.

[Continue to module 6](../module-6/)
