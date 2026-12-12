# 02 – Risk Assessment

## 1. Methodology

The fictional assessment uses a qualitative 5×5 risk model:

**Risk score = Likelihood × Impact**

Each factor is scored from 1 to 5. The organization's approved definitions and risk appetite would govern the interpretation of the resulting score in a real engagement.

| Score | Likelihood – illustrative description | Impact – illustrative description |
|---|---|---|
| 1 | Rare | Negligible |
| 2 | Unlikely | Minor |
| 3 | Possible | Moderate |
| 4 | Likely | Major |
| 5 | Almost certain | Severe |

The scale is illustrative and should be replaced with the organization's approved methodology.

## 2. Principal risk scenario

**Risk statement:** Inadequate governance or compromise of the external provider's privileged access, data handling or subprocessor arrangements could result in unauthorized disclosure, modification, loss or unavailability of organizational information, including personal data.

### Inherent risk

- Likelihood: **4/5**
- Impact: **5/5**
- Score: **20/25**

The high impact rating reflects the potential sensitivity and business importance of the information and systems in scope. The likelihood score is an initial scenario-based judgment, not a statistical prediction. It should be supported by threat information, exposure, architecture and control context in a real assessment.

### Key risk drivers

- External provider access to organizational documents and accounts.
- Administrative access and provider-managed encryption keys.
- International hosting and data-transfer considerations.
- Subprocessor involvement and possible onward access.
- Insufficient evidence regarding log retention and protection.
- Missing documented access-review and offboarding processes.

## 3. Residual risk

After the scenario assumes that agreed controls have been implemented and their effectiveness has been positively verified:

- Likelihood: **2/5**
- Impact: **5/5**
- Score: **10/25**

The likelihood decreases because preventive and detective controls reduce the probability of unauthorized access or reduce exposure. Impact remains high because, if a severe incident occurs, the potential consequences may still be significant.

This is an illustrative residual score. A real assessment would document the evidence supporting each rating and use the organization's risk matrix to determine the category.

## 4. Important scoring distinction

A weakness in logging can make an incident harder to detect, investigate or reconstruct. It does not necessarily increase the probability that the incident itself will occur.

The assessment should distinguish:
- likelihood of an incident occurring;
- likelihood that an incident will go undetected;
- ability to investigate and contain an incident;
- resulting business and regulatory impact.

This prevents a control weakness from being assigned to the wrong risk dimension.

## 5. Risk treatment options

| Treatment | Meaning |
|---|---|
| Mitigate | Implement or improve controls to reduce likelihood and/or impact |
| Avoid | Do not start or discontinue the activity creating the risk |
| Transfer / share | Allocate or share certain financial or contractual consequences; underlying accountability may remain |
| Accept | A formally authorized Risk Owner accepts the residual risk within the organization's governance process |

The GRC Analyst assesses, challenges and recommends. The authorized Risk Owner or management accepts residual risk; the analyst does not accept it on their behalf.
