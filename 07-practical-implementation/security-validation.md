# Enterprise Security Validation

**Organisation:** FinRetail Global Pty Ltd  
**Prepared by:** Najib Rezai

---

## 1. Validation Objective

Evaluate whether selected cybersecurity controls
operate according to their intended security
requirements.

## 2. Security Validation Matrix

| ID | Test Scenario | Expected Result | Actual Result |
|---|---|---|---|
| VAL-01 | Conditional Access simulation | Intended policy applies | Pending |
| VAL-02 | Defender detection test | Security alert generated | Pending |
| VAL-03 | Email security review | Intended protection configured | Pending |
| VAL-04 | Storage configuration review | Appropriate restrictions configured | Pending |
| VAL-05 | Password spraying query | 1 suspicious IP returned | Pending |
| VAL-06 | Password spraying negative test | 0 rows returned | Pending |
| VAL-07 | Mailbox forwarding query | 2 suspicious rules returned | Pending |

## 3. Validation Status Definitions

| Status | Meaning |
|---|---|
| PASS | Observed result matches expected outcome |
| FAIL | Observed result differs from expectation |
| PARTIAL | Some required checks completed |
| SIMULATED | Tested using synthetic data or policy simulation |
| DEFERRED | Testing unavailable due to lab limitations |
| PENDING | Testing not yet performed |

## 4. Validation Evidence

For each completed test, record:

- Test date.
- Environment used.
- Security control tested.
- Expected result.
- Observed result.
- Supporting screenshot.
- Limitations and recommendations.

## 5. Validation Methodology

Security assurance requires configuration review,
positive testing, negative testing and evidence.

Simulation results are documented separately from
live security enforcement results.

## 6. Supporting Documentation

- [Security Controls](../07-practical-implementation/security-controls.md)
- [KQL Detection Rules](../04-soc-operations/kql-detection-rules.md)
- [Control Effectiveness](control-effectiveness.md)
- [Sanitised Evidence](../screenshots-sanitised/)

