---
title: Assessment and rubric
---
# Assessment and rubric

[Course overview](../overview/)

## Diagnostic assessment (before learning)
Answer without references: (1) What does OIDC replace in this scenario? (2) What are issuer, audience and subject? (3) Which control grants Azure access? (4) What does id-token: write enable? (5) How would you verify least privilege? Score each answer 0–2 against the criteria below.

## Summative knowledge assessment
1. Explain token exchange and why short-lived tokens still require trust controls.
2. Distinguish client ID from service principal object ID.
3. Explain the effect of an environment mismatch.
4. Design a minimal-permission workflow for inventory.
5. Explain why a successful resource listing cannot prove write denial.
6. Design a revocation and audit plan.

## Practical assessment
Submit the independent lab evidence and a threat model. Total 100 points; proposed pass threshold 80, with no critical security failure.

| Criterion | Points | Full-credit evidence |
| --- | ---: | --- |
| Trust design | 25 | Correct issuer, audience, subject and threat boundaries |
| Federation configuration | 25 | Successful passwordless exchange in correct tenant, no secret |
| Least privilege | 25 | Appropriate scoped role, environment and workflow controls, effective access review |
| Validation and governance | 25 | Redacted reproducible evidence, negative test results, cleanup and revocation plan |

Award 0 for absent evidence, 10 for incomplete or materially incorrect work, 20 for correct work with minor omissions, 25 for complete verified evidence per criterion. Critical failures: exposed credential, unauthorised production action, unjustified privilege escalation or fabricated evidence. Remediate and reassess before passing.

## Instructor answer guide
OIDC replaces distributed long-lived cloud credentials; issuer identifies token authority, audience identifies intended recipient, subject identifies the workload; RBAC grants Azure authorisation; id-token: write permits OIDC token requests; effective role review and authorised negative testing establish least privilege. For summative questions, evaluate reasoning and evidence against the module explanations and rubric, not exact wording.

## Post-course impact
Repeat the five diagnostic questions with equivalent scenarios, scoring 0 (incorrect), 1 (partial), 2 (correct and justified). Report post minus pre score out of 10; do not invent learner results. Collect reaction feedback on relevance and clarity. At 30–60 days, request evidence of workplace application and measure actual reduction in long-lived credentials or inappropriate role assignments where records exist. These are Kirkpatrick-aligned evaluation instruments, not reported outcomes.

No automated grading, learner records or certificate issuance is connected yet.
