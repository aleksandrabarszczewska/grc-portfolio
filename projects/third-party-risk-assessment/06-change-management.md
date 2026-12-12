# 06 – Third-Party Change Management

## 1. Scenario

After the initial assessment, the provider proposes replacing an existing subprocessor with a new third party that will have access to organizational data.

This is a material supply-chain change. The existing approval does not automatically extend to the new subprocessor.

## 2. GRC decision

**Decision: Additional due diligence required before access is granted.**

The assessment should be proportionate to the proposed subprocessor's role, data access, location, criticality and ability to affect the organization's security or privacy.

## 3. Due diligence scope

| Area | Questions and evidence |
|---|---|
| Identity and ownership | Legal entity, ownership, relevant corporate details |
| Service scope | What service is provided and why is the subprocessor needed? |
| Data access | What data, systems and accounts can it access? |
| Data locations | Where is data stored, processed and accessed remotely? |
| Security controls | Access management, MFA, encryption, key management, logging, vulnerability management |
| Assurance | Independent audit or assessment reports, penetration testing and remediation evidence |
| Privacy | Processing roles, data categories, retention, deletion and data-subject support |
| International transfers | Transfer mechanism, assessment and supplementary measures where required |
| Contractual flow-down | Security, confidentiality, incident notification, audit and deletion obligations |
| Resilience | Backups, recovery, incident response and business continuity |

## 4. Certification and alternative assurance

The absence of ISO/IEC 27001 or SOC 2 does not automatically disqualify the subprocessor. However, the subprocessor must provide sufficient, relevant and credible evidence for the risk level.

In this scenario, the subprocessor provides an independent penetration test. The report identifies two high-risk findings and five medium-risk findings, with no critical findings.

The absence of critical findings does not mean that the environment is safe. High-risk findings require analysis, remediation or an appropriately approved exception supported by validated compensating controls.

## 5. Penetration test response

The GRC Analyst should:
1. Confirm the test scope, date, methodology and independence of the tester.
2. Review the technical details and business relevance of each finding.
3. Require a remediation plan with owners and deadlines.
4. Require retesting or other suitable verification.
5. Consider compensating controls only where remediation is not currently feasible.
6. Document residual risk and obtain formal approval for any exception.

The GRC Analyst does not independently certify the technical security of the environment based solely on a penetration test report.

## 6. Change approval controls

Before the new subprocessor receives access:
- complete due diligence;
- review relevant contractual and privacy arrangements;
- update the subprocessor register and data-flow documentation;
- reassess risks and controls;
- obtain the required business, security, privacy and risk-owner approvals;
- confirm that access is restricted to the minimum necessary.

## 7. Change triggers

A new assessment or targeted reassessment should be triggered by:
- a new or replacement subprocessor;
- a change in data location or transfer route;
- material changes to system architecture or access privileges;
- a significant security incident;
- major changes in the service or data categories;
- a material change in ownership or control;
- expiry or material change of assurance evidence.

The organization should define notification and approval timelines in its contract and third-party management procedure.
