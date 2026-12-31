---
title: Module 4 — Azure RBAC and least privilege
---
# Module 4 — Azure RBAC and least privilege

[Course overview](../overview/)

## Objectives
Compare management-plane and data-plane access; select an appropriate scope; assess inherited permissions.

## Lesson 1 — Role scope
Azure RBAC combines a security principal, role definition and scope. A Reader assignment at resource group scope permits management-plane reads within that scope, not arbitrary data-plane access. Inherited roles and other assignments may broaden effective access.

## Lesson 2 — Verification
Confirm tenant and subscription using az account show. Inspect resources with az resource list --resource-group followed by the authorised resource group name. Successful reads demonstrate access, not absence of writes. Review effective assignments and use an approved disposable environment for negative authorisation tests.

## Activity
Compare Reader at resource-group scope with Contributor at subscription scope. Justify the smallest scope for a resource inventory task and document any inherited roles.

## Knowledge check
Why not assign Contributor for inventory? It grants unnecessary management-plane modification privileges.

[Continue to module 5](../module-5/)
