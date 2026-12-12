# 01 – Scenario and Scope

## 1. Business context

A fictional organization is considering engaging an external IT service provider. The provider would support systems and services that may involve access to organizational SharePoint content, user accounts, business documentation and personal data.

The engagement creates third-party risk because the provider and its subprocessors may store, process, administer or otherwise access information outside the organization's direct operational control.

## 2. Assessment objectives

- Determine what information and systems the provider can access.
- Understand where data is stored and processed.
- Identify provider and subprocessor access paths.
- Evaluate security and privacy controls using documented evidence.
- Identify gaps and define remediation requirements.
- Determine whether residual risk is acceptable to the authorized Risk Owner.
- Define conditions for onboarding and ongoing oversight.

## 3. In-scope assets and information

| Asset / information | Potential concern |
|---|---|
| SharePoint documents | Confidentiality, integrity, unauthorized disclosure or modification |
| User accounts | Unauthorized access, privilege misuse, account compromise |
| Personal data | GDPR obligations, access, processing, retention and transfer |
| Backups | Availability, recovery, retention and deletion |
| Administrative logs | Detection, investigation, accountability and forensic reconstruction |
| Encryption keys | Unauthorized decryption and key-management governance |
| Subprocessor services | Fourth-party access, location and control assurance |

The precise data categories, system architecture, access permissions and business criticality must be confirmed by the organization before a real engagement.

## 4. Scenario facts and provider statements

The provider makes the following statements in the fictional scenario:

- Data is hosted in the United States using AWS infrastructure.
- Data is encrypted.
- Daily backups are performed.
- Encryption keys are managed by the provider using AWS KMS.
- Administrative access uses MFA.
- Administrative logs are retained for 30 days.
- The provider does not hold ISO/IEC 27001 certification.
- Two subprocessors are involved.
- Standard Contractual Clauses (SCCs) are proposed for the relevant international transfer.

These are provider statements, not independently verified facts unless evidence is obtained and tested.

## 5. Assessment boundaries

This case study is a desk-based, simulated GRC exercise. It does not include:
- a real audit or certification assessment;
- an actual penetration test;
- direct inspection of an AWS environment;
- legal advice or a formal GDPR transfer impact assessment;
- confirmation that the fictional provider is compliant.

## 6. Key assumptions and limitations

- Risk scores are illustrative and use a 1–5 likelihood and impact scale.
- The organization's actual risk appetite and scoring thresholds are not provided.
- A lack of ISO/IEC 27001 or SOC 2 does not by itself prove that a provider is insecure.
- AWS infrastructure or AWS KMS use does not certify the provider's own configuration or controls.
- SCCs alone do not automatically resolve every international transfer concern; the transfer context, applicable safeguards and any supplementary measures require assessment.
- Log retention periods must be risk-based and aligned with operational, legal, contractual and investigative needs.
