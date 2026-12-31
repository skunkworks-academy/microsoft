---
title: Module 2 — Microsoft Entra federation
---
# Module 2 — Microsoft Entra federation

[Course overview](../overview/)

## Objectives
Distinguish application and service principal objects; configure exact federated trust; diagnose tenant mismatches.

## Lesson 1 — Identity objects
An application registration describes the workload identity; a service principal represents it in a tenant. Azure role assignments target the principal. Use the intended tenant and subscription; do not confuse application client ID with object ID.

## Lesson 2 — Trust configuration
Use the GitHub issuer https://token.actions.githubusercontent.com and the Azure token exchange audience api://AzureADTokenExchange. For a standard GitHub environment subject, use repo:OWNER/REPOSITORY:environment:ENVIRONMENT. Organisations using customised subject claims must use their actual configured format. Match the subject exactly. The Academy production baseline uses a customised ID-bearing subject, not the generic example.

## Activity
In an authorised sandbox, create or select a dedicated application registration, add a federated credential for your protected environment and record only non-secret identifiers in a private evidence record. Do not create a client secret.

## Knowledge check
Which value identifies the application for Azure Login? The client ID, not the service principal object ID.

[Continue to module 3](../module-3/)
