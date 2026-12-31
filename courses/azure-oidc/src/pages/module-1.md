---
title: Module 1 — Identity foundations
---
# Module 1 — Identity foundations

[Course overview](../overview/)

## Objectives
Explain the difference between authentication and authorisation; interpret issuer, audience and subject claims; model the trust boundary.

## Lesson 1 — Why federation
A stored client secret is a reusable credential until expiry or revocation. OIDC federation instead exchanges a short-lived GitHub-issued token for a Microsoft Entra access token, provided the configured trust matches. This reduces secret distribution but does not eliminate the risk of compromised workflows.

## Lesson 2 — Token anatomy
A JWT contains header, payload and signature. Base64 decoding does not validate authenticity. The issuer identifies the token authority, audience identifies the intended recipient, subject identifies the workload context, and expiry limits validity. Entra validates the token against its trust configuration. Never paste live tokens into third-party decoders.

## Activity
Draw the flow: GitHub runner → GitHub OIDC issuer → Entra token exchange → Azure Resource Manager. Mark each trust boundary and identify what an attacker controlling a workflow could do.

## Knowledge check
Why is federation not equivalent to unlimited Azure access? Explain before checking the answer: Entra authentication establishes identity; Azure RBAC separately determines permissions.

[Continue to module 2](../module-2/)
