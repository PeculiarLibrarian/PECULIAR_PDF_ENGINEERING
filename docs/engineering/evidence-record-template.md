# Engineering Evidence Record Template

**Project:** PECULIAR PDF
**Record identifier:** [Unique identifier]
**Record version:** 0.1.0
**Date:** [YYYY-MM-DD]
**Status:** [Proposed / In progress / Completed]

## 1. Record purpose

Describe the engineering question, experiment, benchmark, test, or
validation activity being documented.

## 2. Objective

State what the activity is intended to establish or evaluate.

## 3. Evidence classification

Select the applicable classification:

- [ ] Measured
- [ ] Verified
- [ ] Proposed
- [ ] Unverified

Explain the classification and its basis.

## 4. Scope

Describe:

- Components or processing layers examined.
- Inputs and outputs within scope.
- Functional or performance characteristics examined.
- Explicit exclusions.

## 5. Input identification

| Attribute | Recorded value |
| --- | --- |
| Input identifier | |
| Filename or document reference | |
| Format | |
| File size | |
| Page count or record count | |
| SHA-256 | |
| Access restrictions | |

Do not include confidential source material or sensitive information
in public records.

## 6. Software and execution environment

| Attribute | Recorded value |
| --- | --- |
| Software/project | |
| Release or version | |
| Source revision/commit | |
| Operating system | |
| Hardware architecture | |
| CPU | |
| Available memory | |
| Runtime and version | |
| Relevant dependencies | |
| Configuration reference | |

Record unavailable information explicitly.

## 7. Methodology

Describe the procedure sufficiently for another examiner to understand
what was performed.

Include, where applicable:

1. Preparation and input selection.
2. Execution procedure.
3. Commands or invocation method.
4. Measurement instruments and methods.
5. Test or validation criteria.
6. Data processing and analysis.
7. Deviations from the intended procedure.

## 8. Observations and results

Record original observations separately from interpretation.

| Measurement or observation | Result | Unit | Evidence reference |
| --- | --- | --- | --- |
| | | | |

Identify relevant output files, execution logs, test reports, and
validation reports where available.

## 9. Repeatability

| Attribute | Recorded value |
| --- | --- |
| Number of executions | |
| Execution conditions | |
| Minimum observed result | |
| Maximum observed result | |
| Mean or median, if calculated | |
| Variability, if calculated | |

Do not report statistical summaries unless the underlying observations
and calculation method are available.

## 10. Verification

Record internal and independent verification activities separately.
Distinguish activities that have been completed from those that are planned
or have not been performed.

### 10.1 Internal verification

- [ ] Internal test execution
- [ ] Internal result inspection

For each completed activity, identify the responsible team member or role,
procedure, date, scope, and supporting evidence.

Internal verification does not constitute independent verification.

### 10.2 Independent verification

- [ ] Evidence inspection by an independent examiner
- [ ] Independent computational reproduction
- [ ] Independent replication

For each completed activity, identify the independent examiner, procedure,
date, scope, and supporting evidence where disclosure is appropriate.

An activity must not be marked complete merely because it is planned.

## 11. Acceptance criteria

State the criteria established before or during the activity and identify
whether each criterion was met.

| Criterion | Expected outcome | Observed outcome | Assessment |
| --- | --- | --- | --- |
| | | | |

Explain any criteria introduced or changed after execution.

## 12. Limitations and deviations

Document:

- Missing or inaccessible evidence.
- Environmental differences.
- Unavailable dependencies.
- Input restrictions.
- Measurement uncertainty.
- Failed or incomplete executions.
- Other factors affecting interpretation.

## 13. Findings and interpretation

Summarise what the evidence establishes.

Distinguish direct observations from explanations, interpretations,
and hypotheses.

Do not generalise beyond the inputs, environment, and procedures examined.

## 14. Evidence references

| Reference | Description | Location or access method |
| --- | --- | --- |
| | | |

## 15. Conclusion and status

State the conclusion supported by the evidence.

**Evidence classification:** [Measured / Verified / Proposed / Unverified]

Verification levels describe distinct scopes of examination. They are not
automatically cumulative. Evidence supporting one level must not be treated
as proof that another level has been achieved.

**Verification level:** [Documentary traceability / Evidence inspection /
Computational reproduction / Independent replication / Not established]

**Outstanding work:** [Describe remaining work or state none.]

---

*This template supports consistent evidence documentation. Completing it
does not, by itself, establish independent verification or reproducibility.*
