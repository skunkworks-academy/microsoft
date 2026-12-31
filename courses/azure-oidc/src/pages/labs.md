---
title: Practical labs
---
# Practical labs

[Course overview](../overview/)

## Guided lab — Passwordless Azure resource inventory
Estimated duration: 60–90 minutes. Use only an instructor-authorised sandbox; learners need permission to create an application registration and an authorised administrator to assign Reader. Do not use production resources.

1. Create a dedicated application registration and record its client and tenant IDs. Identify the service principal object ID for the role assignment.
2. Configure a GitHub environment named azure-readonly with branch restrictions. Configure the matching federated credential in Entra. Verify the actual subject format used by your organisation.
3. Have the authorised administrator assign Reader at the sandbox resource-group scope. Review other effective assignments.
4. Add AZURE_CLIENT_ID, AZURE_TENANT_ID, AZURE_SUBSCRIPTION_ID and AZURE_RESOURCE_GROUP as environment variables.
5. Add the following illustrative workflow under .github/workflows/azure-readonly.yml. It is a lab template, not a reproduction of private production identifiers.

```yaml
name: Azure read-only lab
on: workflow_dispatch
permissions:
  contents: read
  id-token: write
jobs:
  inventory:
    runs-on: ubuntu-latest
    environment: azure-readonly
    steps:
      - uses: azure/login@v2
        with:
          client-id: ${{ vars.AZURE_CLIENT_ID }}
          tenant-id: ${{ vars.AZURE_TENANT_ID }}
          subscription-id: ${{ vars.AZURE_SUBSCRIPTION_ID }}
      - name: Verify account and inventory
        env:
          LAB_RG: ${{ vars.AZURE_RESOURCE_GROUP }}
        run: |
          az account show --query '{tenant:tenantId,subscription:id}'
          az resource list --resource-group "$LAB_RG" --query '[].{name:name,type:type}'
      - name: Sign out
        if: always()
        run: az logout
```

6. Run manually from the approved branch. Verify account context, resource inventory and successful sign-out. Pin action revisions to reviewed immutable SHAs before production adoption.
7. Submit redacted workflow evidence and role-scope review. Do not publish actual tenant identifiers or resource inventories.
8. Ask the authorised administrator to remove temporary assignments and trust when the lab ends.

## Independent lab — Trust design and negative testing
Reproduce the design in a separate disposable sandbox. Demonstrate that an unauthorised environment cannot exchange tokens using an isolated test workflow. Demonstrate management-plane write denial only against an approved disposable target and under instructor supervision; stop if unexpected privileges are found. Document expected versus actual outcomes. No production writes.

## Evidence checklist
Commit SHA, run ID, environment controls, scoped RBAC evidence, redacted positive/negative results, cleanup record. Instructor-provisioned environments and automated evidence collection are not available in this release.

[Assessment](../assessment/)
