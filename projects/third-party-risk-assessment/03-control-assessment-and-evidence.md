# 03 – Control Assessment and Evidence

## 1. Assessment principle

A contractual promise, a control and evidence of that control are different things:

- **Requirement:** What the organization expects or requires.
- **Control:** The process or technical measure designed to meet the requirement.
- **Evidence:** Information demonstrating that the control exists and operates effectively.

A policy or questionnaire response may describe a control, but does not necessarily demonstrate operating effectiveness.

## 2. Control domains

| Domain | Control objective | Example evidence |
|---|---|---|
| Identity and access management | Only authorized individuals receive appropriate access | User and role exports, approval records, access review results |
| Privileged access | Administrative access is restricted and controlled | PAM configuration, privileged account inventory, MFA configuration, session logs |
| MFA | Strong authentication is enforced for relevant accounts | Configuration exports, conditional access policies, test results |
| Data modification | Changes to organizational data are authorized and traceable | Role permissions, change logs, approval workflow, sample audit trail |
| Encryption | Data is protected in transit and at rest | Architecture and configuration evidence, encryption settings |
| Key management | Cryptographic keys are governed and access is restricted | KMS key policies, key administrator list, rotation settings, access logs |
| Logging and monitoring | Security-relevant events are captured, protected and reviewed | Logging configuration, sample logs, retention settings, alert rules, review records |
| Backup and recovery | Data can be restored within agreed requirements | Backup policy, job reports, restore-test results |
| Data retention and deletion | Data is retained and deleted according to documented requirements | Retention schedule, deletion procedure, deletion certificates or logs |
| Incident response | Incidents are identified, escalated and communicated | Incident response plan, exercise results, notification commitments |
| Subprocessor management | Downstream providers are identified and assessed | Subprocessor register, locations, services, access scope, due diligence |
| Personnel lifecycle | Access is changed or removed when roles end or change | Joiner-mover-leaver procedure, sample tickets and completion records |

## 3. Specific scenario observations

### Administrative access and MFA

The provider states that administrative access is protected by MFA. The assessment should verify:
- whether MFA is enforced for all relevant privileged accounts;
- whether individual accounts are used;
- whether emergency or break-glass accounts are controlled;
- whether access is granted on a least-privilege basis;
- whether privileged activity is logged and reviewed.

### Encryption keys

The provider states that it manages encryption keys through AWS KMS. The organization should review key policies, administrative roles, separation of duties, rotation and monitoring arrangements. Use of KMS alone does not demonstrate that the provider's key governance is appropriate.

### Logging

The provider states that administrative logs are retained for 30 days. Whether this is sufficient depends on the organization's risk, detection and investigation needs, contractual commitments and applicable requirements. The assessment should verify:
- which events are logged;
- whether timestamps are reliable and synchronized;
- who can access, alter or delete logs;
- whether logs are protected against tampering;
- whether alerts and reviews are performed;
- whether retention and retrieval meet agreed requirements.

The scenario initially identifies insufficient evidence of log-retention effectiveness and protection as a material gap.

### International transfers

The provider states that data is hosted in the United States and proposes SCCs. The assessment should identify the data exporter and importer, data categories, access locations, onward transfers, applicable transfer mechanism and whether supplementary measures are needed. SCCs are an important safeguard but are not, by themselves, proof that every transfer risk has been addressed.

## 4. Assurance where certification is absent

The absence of ISO/IEC 27001 or SOC 2 does not automatically require rejection. The organization can consider alternative, relevant and sufficiently reliable evidence, such as:
- independent security assessment reports;
- penetration test reports and remediation retest results;
- security policies and procedures;
- configuration evidence for critical controls;
- access review and offboarding records;
- incident response and recovery test results;
- vulnerability management records.

Evidence must be current, relevant to the service and systems in scope, and sufficiently independent for the risk involved.

## 5. Evidence quality checks

For each item, assess:
1. **Authenticity:** Is the evidence genuine and attributable to the provider?
2. **Relevance:** Does it cover the service, environment and data in scope?
3. **Currency:** Is it recent enough for the risk?
4. **Completeness:** Are there exclusions, limitations or missing periods?
5. **Operating effectiveness:** Does it show the control works, not merely that a policy exists?
6. **Independence:** Was the evidence produced or reviewed by a suitably independent party?
