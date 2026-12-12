# 05 – Risk Treatment and Final Decision

## 1. Risk treatment decision

**Recommendation: Conditional Approval with Restricted Access**

The recommendation is based on the fictional scenario in which agreed security controls have been implemented and positively verified, residual risk has been assessed, and the authorized Risk Owner has formally accepted the remaining risk.

Conditional approval is not unconditional permission to access all organizational systems or data.

## 2. Conditions before access is granted

- Relevant security controls must be implemented and their effectiveness verified.
- Required contractual and data-protection arrangements must be reviewed and approved.
- Subprocessors and relevant data locations must be identified and assessed.
- International transfer safeguards must be evaluated for the actual transfer context.
- The residual risk must be documented and formally accepted by the authorized Risk Owner.
- Required access restrictions, monitoring and incident-notification arrangements must be in place.

## 3. Least-privilege access

Access should be limited to the specific systems, data and functions required to deliver the contracted service.

Expected measures include:
- named individual accounts rather than shared accounts;
- MFA for relevant user and privileged access;
- role-based permissions and least privilege;
- time-limited or just-in-time privileged access where feasible;
- approval for access changes;
- logging and monitoring of privileged activity;
- periodic access reviews;
- prompt revocation when access is no longer required.

The access model should be validated against the actual service architecture and business requirements.

## 4. Risk acceptance governance

The GRC Analyst documents the assessment and makes a recommendation. The designated Risk Owner, or other authorized governance body under the organization's policy, makes and records the risk-acceptance decision.

Any exception should include:
- clear description of the risk and affected assets;
- rationale for acceptance;
- current likelihood and impact assessment;
- compensating controls;
- named Risk Owner;
- approval date and expiry date;
- remediation plan, where applicable;
- review date and early-review triggers.

Risk acceptance should be time-bound. The 90-day period used in this case study is an illustrative scenario choice, not a universal rule.

## 5. Compensating controls for high-risk findings

The proposed subprocessor does not hold ISO/IEC 27001 certification or a SOC 2 report. It provides an independent penetration test report that identifies two high-risk findings.

The subprocessor states that one affected component cannot be immediately upgraded without substantial redevelopment. It proposes network isolation, restricted connectivity, monitoring and additional firewall rules.

The GRC position is to consider these controls only after:
- documenting the technical reason remediation is not currently feasible;
- verifying that the compensating controls reduce exploitability and exposure;
- confirming monitoring and alert escalation;
- documenting residual risk and a remediation roadmap;
- obtaining explicit, time-bound Risk Owner approval.

A monitoring control alone does not remove a vulnerability. Compensating controls must be appropriate to the vulnerability and independently validated where practicable.

## 6. Final decision

**Conditional Approval – Restricted Access**

The provider may be considered for onboarding only after all mandatory pre-access requirements are satisfied. Access must remain limited to the minimum resources necessary. The accepted exception must expire or be reviewed at the documented date, and any material change or security incident must trigger an earlier reassessment.

## 7. Ongoing monitoring

Monitoring should be proportionate to risk and include:
- periodic access and privileged-account reviews;
- review of security incidents and service changes;
- vulnerability and patch-management updates;
- review of subprocessor changes;
- evidence refresh and control assurance;
- reassessment at the agreed interval and upon material change;
- exit planning, data return/deletion and access revocation at contract end.
