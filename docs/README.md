# PECULIAR PDF Runtime — Engineering Documentation

## Purpose

This documentation records the architecture, engineering decisions,
implementation evidence, performance measurements, and validation results
of the PECULIAR PDF Runtime.

The project is developed as a controlled, reproducible engineering effort.
Each processing layer is investigated, optimized, independently validated,
and documented before integration into the complete pipeline.

## Documentation Structure

- `architecture/`: system architecture and layer responsibilities.
- `architecture/decisions/`: permanent Architectural Decision Records.
- `engineering/`: layer-specific engineering records.
  - `engineering/financial-assertions/`: Financial Assertion Expert behaviour, evidence handling, and validation scope.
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
