# ADR-002: Loader Ownership of PDF Source Reading

- Status: Proposed
- Decision type: Layer responsibility

## Context

The runtime needs a clearly defined boundary between reading the
original PDF and processing its structured representation.

## Decision

The Loader is responsible for reading the PDF source and materializing
source observations into the RDF model. Subsequent structural layers
should consume the represented evidence rather than independently
reopening and parsing the original PDF.

## Alternatives Considered

1. Allow downstream layers to reopen and inspect the PDF.
2. Centralize source reading and evidence capture in the Loader.

## Rationale

Centralizing source reading establishes a consistent evidence boundary,
reduces duplicated source processing, and supports reproducible
downstream transformations.

## Consequences

- Loader completeness and fidelity become critical.
- Downstream layers depend on the evidence represented by the Loader.
- Missing source evidence must be addressed at the appropriate boundary.
- Loader changes require regression validation of downstream consumers.

## Acceptance

Pending explicit architectural review and verification against
the complete implementation.
