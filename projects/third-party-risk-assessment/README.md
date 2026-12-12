# Third-Party Risk Assessment – External IT Provider

**Project type:** Self-directed, simulated GRC case study  
**Focus:** Third-party risk management, information security, privacy, control assurance and risk-based vendor approval  
**Status:** Completed case study

> **Important disclaimer:** This is a fictional scenario created for learning and portfolio demonstration. It is not a real vendor assessment, audit, penetration test or client engagement. All vendor statements, findings, scores and decisions are illustrative.

## Executive overview

This case study evaluates an external IT provider and a proposed subprocessor that may access organizational SharePoint content, user accounts, business documentation and personal data. The assessment follows a risk-based approach: identify information assets and data flows, evaluate inherent risk, examine security controls and supporting evidence, document gaps, verify remediation, assess residual risk, and define approval conditions.

The central decision is **Conditional Approval with restricted access**, subject to verified controls, documented risk-owner acceptance, time-bound exceptions and ongoing monitoring.

## Scenario

The organization is considering an external IT provider. The provider states that:
- data is hosted in the United States on AWS;
- data is encrypted;
- backups are performed daily;
- administrative access is protected by MFA;
- encryption keys are managed by the provider through AWS KMS;
- administrative logs are retained for 30 days;
- the provider has no ISO/IEC 27001 certification;
- two subprocessors are involved;
- Standard Contractual Clauses (SCCs) are proposed for the relevant international data transfer.

During the assessment, gaps are identified in access reviews, offboarding documentation and the evidence supporting log retention and protection. A proposed new subprocessor also requires separate due diligence.

## Assessment approach

1. Define scope, assets, data types, access paths and third parties.
2. Identify inherent risks and assess likelihood and impact using an illustrative 1–5 scale.
3. Map security and privacy requirements to controls and evidence.
4. Record gaps and agree remediation actions, owners and deadlines.
5. Verify remediation using evidence and control testing.
6. Assess residual risk and recommend risk treatment.
7. Apply change management to new subprocessors and material service changes.
8. Define approval conditions, least-privilege access and continuous monitoring.

## Key outcomes

- **Inherent risk:** 20/25 (Likelihood 4 × Impact 5) – illustrative assessment.
- **Residual risk:** 10/25 (Likelihood 2 × Impact 5) – illustrative assessment after assumed implementation and verification of controls.
- **Risk treatment:** Conditional approval, with formal acceptance by the authorized Risk Owner.
- **Access decision:** Restricted access based on least privilege; no broad or standing access by default.
- **Subprocessor change:** Additional due diligence required before the new subprocessor receives access.
- **Exceptions:** Time-bound, documented, reviewed and owned by the designated Risk Owner.

The numerical bands must be interpreted using the organization's approved risk matrix; the scores above are not universal thresholds.

## Files in this case study

| File | Contents |
|---|---|
| [01 – Scenario and scope](01-scenario-and-scope.md) | Business context, scope, assets, data and assumptions |
| [02 – Risk assessment](02-risk-assessment.md) | Risk methodology, inherent and residual risk |
| [03 – Control assessment and evidence](03-control-assessment-and-evidence.md) | Control objectives, evidence requests and assessment |
| [04 – Remediation and validation](04-remediation-and-validation.md) | Gaps, corrective actions and verification |
| [05 – Risk treatment and final decision](05-risk-treatment-and-final-decision.md) | Treatment rationale, acceptance and access conditions |
| [06 – Change management](06-change-management.md) | Subprocessor due diligence and change triggers |
| [Risk register](risk-register.csv) | Illustrative risk register in CSV format |

## Frameworks and concepts referenced

- GDPR – data processing, processor/subprocessor oversight and international transfers
- Standard Contractual Clauses (SCCs) and transfer assessment
- ISO/IEC 27001 – information security management concepts
- SOC 2 – independent assurance reporting concept
- AWS Shared Responsibility Model and AWS KMS
- Least Privilege, MFA, privileged access management and audit logging
- Third-Party Risk Management (TPRM)
- Risk treatment, risk acceptance and continuous monitoring

**Scope note:** Mentioning a framework or control concept does not mean that compliance has been independently established. The assessment records what evidence would be required and what conclusions can reasonably be drawn from the fictional scenario.
