---
title: Module 6 — Governance and lifecycle
---
# Module 6 — Governance and lifecycle

[Course overview](../overview/)

## Objectives
Design revocation, change control and periodic review; evaluate operational risk.

## Lesson 1 — Lifecycle
Maintain ownership, purpose, scope and review dates for workload identities. Use pull-request review for workflow changes. Revoke unused federated credentials and role assignments. Existing access tokens may remain valid until expiry; revocation is not necessarily instantaneous.

## Lesson 2 — Incident response
If a workflow is compromised, stop affected execution, restrict the environment, remove affected trust or assignments through authorised change control, preserve audit records and investigate downstream activity. Restore only after independent verification.

## Activity
Write a change request and rollback plan for a new environment. Include ownership, review criteria, evidence retention and incident escalation.

## Knowledge check
Why is removing a federated credential insufficient as the only incident response? Previously issued tokens and downstream effects may still need investigation.

[Continue to practical labs](../labs/)
