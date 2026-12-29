# PECULIAR PDF Runtime — Engineering Documentation

## Purpose

This documentation records the architecture, engineering decisions,
implementation evidence, performance measurements, and validation results
of the PECULIAR PDF Runtime.

The project follows a documented, reproducibility-oriented engineering
process. Each processing layer is investigated, optimized where appropriate,
validated against defined criteria, and documented before integration into
the complete pipeline. Independent verification is identified separately
and claimed only where supporting evidence exists.

## Documentation Structure

- `architecture/`: system architecture and layer responsibilities.
- `architecture/decisions/`: permanent Architectural Decision Records.
- `engineering/`: layer-specific engineering records.
  - `engineering/financial-assertions/`: Financial Assertion Expert behaviour, evidence handling, and validation scope.
  - `engineering/loader/`: PDF Loader baselines, bottleneck analysis, and validation results.
  - `engineering/reproducibility-and-independent-verification.md`: evidence traceability, reproducibility, and independent verification policy.
  - `engineering/evidence-record-template.md`: standard record format for benchmarks, experiments, tests, and validation evidence.
- `requirements/`: business and service-delivery requirements.
  - `requirements/financial-assertion-extraction-service-delivery-requirements-v0.1.md`: Financial Assertion Extraction Service Delivery Requirements, version 0.1.
- `benchmarks/`: benchmark methodology and comparable performance evidence.

## Engineering Governance

Every material architectural decision must record:

1. Context and problem.
2. Decision and rationale.
3. Alternatives considered.
4. Consequences and constraints.
5. Evidence supporting acceptance.

Every layer must document its baseline, bottleneck analysis,
implementation changes, validation results, and outstanding limitations.

Proposed decisions and performance targets must not be represented
as accepted decisions or measured results.

## Publication Integrity

Published documentation must distinguish measured facts from estimates,
proposals, and engineering judgments.

Credentials, access tokens, confidential source documents, and other
sensitive information must never be published.
