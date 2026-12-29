# Reproducibility and Independent Verification Framework

**Project:** PECULIAR PDF
**Document version:** 0.1.0
**Date:** 2026-12-29
**Status:** Engineering policy

## 1. Purpose

This framework establishes how PECULIAR PDF engineering claims, benchmark
results, extraction findings, and validation outcomes should be documented
and made available for independent examination.

Its objective is to strengthen the traceability, reproducibility, and
verifiability of the project's engineering record.

Peer review, internal testing, reproducibility, and independent verification
are distinct activities. Passing one does not automatically establish that
the others have been achieved.

## 2. Scope

The framework applies to public engineering documentation concerning:

- Software architecture and engineering decisions.
- PDF extraction and processing performance.
- Functional and regression testing.
- Semantic and structural validation.
- Financial documentary evidence extraction.
- Engineering experiments and performance investigations.
- Claims about demonstrated and proposed system capabilities.

It governs the quality and presentation of the public engineering evidence.
It does not itself release private source code, semantic models, datasets,
or implementation dependencies.

## 3. Evidence principles

PECULIAR PDF engineering records should follow these principles:

1. Traceability: material claims must be linked to identifiable evidence.
2. Reproducibility: computational procedures should be documented sufficiently
   for repetition under equivalent conditions.
3. Transparency: methods, assumptions, exclusions, and limitations must be
   disclosed.
4. Integrity: original observations must not be silently replaced by
   estimates or reconstructed results.
5. Proportionality: the strength of a claim must not exceed the strength
   of its supporting evidence.
6. Independent examination: evidence should be structured to permit
   scrutiny beyond the original author or development team.

## 4. Evidence classification

Every material engineering finding should be classified appropriately.

### 4.1 Measured

A result directly observed during an identified execution or experiment.
The record should identify the measurement procedure and relevant conditions.

### 4.2 Verified

A result checked against a defined test, validation procedure, or
independent examination. The verification method, scope, and whether the
activity was performed internally or independently must be stated.

Internal verification establishes that a defined check was performed by the
development team. It does not constitute independent verification.

### 4.3 Proposed

A target, requirement, intended capability, or engineering improvement
that has not yet been demonstrated.

### 4.4 Unverified

A claim or hypothesis for which sufficient supporting evidence is not
currently available.

These classifications must not be treated as interchangeable. In particular,
a proposed performance target is not an achieved benchmark, and an internal
test result is not automatically independent verification.

## 5. Evidence requirements

Where applicable, benchmark and validation records should identify:

| Evidence category | Information to record |
| --- | --- |
| Input identity | Document name or identifier, format, size, page count |
| Input integrity | Cryptographic hash, preferably SHA-256 |
| Software identity | Release identifier and exact source revision |
| Dependencies | Relevant runtime and dependency versions |
| Environment | Operating system, architecture, JVM, available memory |
| Configuration | Relevant execution parameters and configuration |
| Procedure | Commands, measurement method, and execution sequence |
| Results | Observations, timings, outputs, and test outcomes |
| Repeatability | Number of runs and observed variation, where measured |
| Limitations | Known constraints, exclusions, and unresolved issues |

Unavailable information must be identified as unavailable rather than
inferred or invented.

## 6. Independent verification levels

The following levels describe distinct scopes of external examination.
They are not automatically cumulative. Evidence supporting one level
must not be treated as proof that another level has been achieved.

### Level 1 — Documentary traceability

The engineering record identifies the relevant inputs, software revision,
environment, methodology, observations, and limitations.

### Level 2 — Evidence inspection

An independent examiner reviews the available execution records, test
results, benchmark outputs, and supporting documentation.

### Level 3 — Computational reproduction

An independent examiner repeats the documented computational procedure
using the identified software, inputs, and equivalent execution conditions.

### Level 4 — Independent replication

Another researcher investigates the same research question using new
inputs, independently collected evidence, or an alternative implementation.

These levels represent different forms of assurance. Documentary traceability
does not establish computational reproduction, and reproduction does not
establish independent replication.

## 7. Claim-to-evidence traceability

Material claims in public engineering documentation should be traceable
to supporting records.

Examples include:

- Performance claims linked to benchmark records.
- Functional claims linked to test specifications and outcomes.
- Validation claims linked to the applicable validation scope and results.
- Architectural claims linked to documented design decisions.
- Extraction claims linked to identifiable source evidence and evaluation
  procedures.

Where evidence is incomplete or inaccessible, the limitation must be
disclosed.

## 8. Reproducibility record

A reproducibility record should include, where applicable:

1. Experiment or benchmark identifier.
2. Research or engineering question.
3. Input identity and integrity hash.
4. Software release and source revision.
5. Runtime, dependencies, and environment.
6. Execution configuration and procedure.
7. Raw observations or retained output references.
8. Analysis and measurement methodology.
9. Results and relevant variation.
10. Acceptance criteria.
11. Limitations and deviations.
12. Verification status.

The record should distinguish original observations from subsequent
interpretation.

## 9. Independent examination and reporting

Independent examiners should be able to report:

- The evidence examined.
- The procedures attempted.
- Whether the documented procedure could be followed.
- Whether the reported results were reproduced.
- Differences between observed and reported results.
- Environmental or access limitations.
- Unresolved questions and recommendations.

A failed reproduction attempt is evidence that should be documented.
It should not be concealed or automatically interpreted as proof of
misconduct or invalidity. The cause must be investigated.

## 10. Access and disclosure limitations

The public engineering repository documents the project's engineering
record. It does not necessarily provide access to every resource required
to execute the complete system.

Where implementation code, semantic models, source documents, or other
dependencies are maintained separately and privately, the public record
must distinguish documentary inspectability from executable reproducibility.

No claim of complete independent reproducibility should be made unless
the necessary materials and execution conditions are actually available.

## 11. Acceptance criteria

A material engineering result is adequately documented under this framework
when:

- Its evidence classification is clear.
- Its supporting evidence can be identified.
- Relevant inputs and software revisions are traceable.
- The methodology and execution conditions are documented.
- Results are distinguishable from targets and estimates.
- Validation claims identify what was actually validated.
- Known limitations and unavailable evidence are disclosed.
- The level of independent verification is accurately represented.

## 12. Relationship with peer review

Peer review provides scholarly assessment of research methods, arguments,
results, and contributions. It does not necessarily involve inspection of
all raw data, execution of source code, or independent reproduction.

PECULIAR PDF therefore treats peer review as complementary to, rather than
a substitute for, reproducibility and independent verification.

The project's engineering credibility should rest on transparent,
traceable, and appropriately qualified evidence, regardless of whether
a particular result has undergone formal peer review.

## 13. Review and maintenance

This framework should be reviewed as the project's evidence-management,
benchmarking, testing, and independent-verification practices mature.

Changes to the framework should be documented through the public
engineering repository's version history.
