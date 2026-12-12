# 04 – Remediation and Validation

## 1. Identified gaps

The fictional assessment identifies the following gaps:

| ID | Gap | Risk implication |
|---|---|---|
| G-01 | No documented periodic privileged-access review | Excessive or obsolete access may remain undetected |
| G-02 | No documented offboarding procedure | Accounts or credentials may remain active after personnel leave or change roles |
| G-03 | Insufficient evidence that logging retention and protection are effective | Security events may be difficult to detect, investigate or reconstruct |

## 2. Remediation plan

| Gap | Required action | Evidence required | Validation |
|---|---|---|---|
| G-01 | Establish periodic access reviews with defined owner, scope, frequency and escalation | Approved procedure, completed review sample, remediation tickets | Sample review of user/role population and confirmation that inappropriate access is removed |
| G-02 | Document and implement joiner-mover-leaver and offboarding controls | Approved procedure, workflow, completed offboarding records | Sample terminated or transferred users and verify timely access removal |
| G-03 | Define risk-based log sources, retention, integrity protection and review responsibilities | Logging standard, configuration evidence, retention settings, sample logs, alert/review records | Test retrieval over the agreed period, inspect access restrictions and integrity protections, verify monitoring operation |

The required log-retention period must be determined by the organization based on risk, business needs, contractual and legal obligations, and investigation requirements. No single retention period is universally sufficient.

## 3. Evidence collection

The provider should submit evidence mapped to each agreed remediation action. Evidence should be dated, scoped and attributable to the relevant environment.

Examples:
- configuration exports or screenshots with sufficient context;
- approved procedures and standards;
- access-review records and closure tickets;
- offboarding records with timestamps;
- sample security logs and retention configuration;
- test results and remediation records.

Sensitive information should be redacted where appropriate, without removing the information needed to validate the control.

## 4. Control testing and validation

The GRC Analyst should not close a finding solely because the provider states that it has been fixed.

Validation should determine whether:
- the control has been implemented;
- it operates as designed;
- it covers the agreed systems and users;
- exceptions are identified and handled;
- evidence supports the claimed result.

Where appropriate, perform sampling, walkthroughs, configuration inspection or independent retesting.

## 5. Escalation

If a material gap remains unresolved:
- maintain or increase the risk rating as justified;
- withhold access or restrict the affected service;
- request a revised remediation plan and target date;
- escalate to the designated Risk Owner and relevant security/privacy stakeholders;
- document any exception and compensating controls;
- obtain formal, time-bound risk acceptance where permitted by policy.

A GRC Analyst recommends and records; the authorized Risk Owner decides whether residual risk may be accepted.
