---
title: Module 3 — GitHub Actions security
---
# Module 3 — GitHub Actions security

[Course overview](../overview/)

## Objectives
Restrict workflow token permissions; protect environments; explain trusted execution boundaries.

## Lesson 1 — Permission scope
Set contents: read and id-token: write for the authentication job. The latter permits requesting an OIDC token; it does not grant Azure write permissions. Avoid unnecessary repository write permissions and untrusted pull-request execution in privileged jobs.

## Lesson 2 — Environment controls
Create a dedicated environment, restrict deployment branches, and use reviewers where appropriate. A subject tied to an environment relies on that environment's controls. Store non-secret client and tenant IDs as environment variables. Review action dependencies and pin verified commit SHAs in production.

## Activity
Review a workflow containing broad permissions and an unrestricted trigger. Produce a corrected version with manual dispatch, restricted environment and minimal permissions.

## Knowledge check
Does id-token: write grant Azure Contributor? No. Azure permissions are determined separately by RBAC.

[Continue to module 4](../module-4/)
