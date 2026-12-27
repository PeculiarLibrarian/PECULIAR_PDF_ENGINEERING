# System Architecture Overview

## 1. Architectural Objective

The PECULIAR PDF Runtime transforms PDF source documents into structured,
semantically represented, and validated knowledge.

The architecture uses independently identifiable processing layers
with explicit responsibilities and measurable boundaries.

## 2. Processing Sequence

1. Core
2. Loader
3. Physical Structure
4. Spatial Structure
5. Content Structure
6. Tabular Structure
7. Hierarchical Structure
8. Relationships
9. Interpretation
10. Final SHACL Validation
11. Financial Assertion Expert

## 3. Architectural Principles

- Each layer has a defined responsibility.
- PDF source reading belongs to the Loader.
- Subsequent structural layers operate on the shared RDF model.
- Source evidence must remain traceable.
- Semantic correctness must not be sacrificed for performance.
- Each layer must be independently measurable and testable.
- Integration follows independent layer validation.

## 4. Validation

The complete architecture must ultimately demonstrate that independently
validated layers work together without violating their contracts,
semantic constraints, or evidence-preservation requirements.

## 5. Status

Implemented architectural overview. The runtime contains the staged
processing components described above. The implementation status of individual
contracts and the validation status of integrated processing remain distinct
engineering concerns.

## 6. Semantic Representation

The runtime uses RDF as its semantic representation. Structural processing
stages operate on a shared Apache Jena Model rather than exchanging independent
JSON or JSON-LD representations.

The Loader is responsible for reading PDF source material and establishing
documentary evidence. Subsequent stages enrich the shared RDF model with
physical, spatial, textual, tabular, hierarchical, relational, and interpretive
representations.

Source evidence and its document context are intended to remain traceable
through downstream processing. Semantic correctness and evidence preservation
take precedence over performance optimization.

## 7. Validation and Persistence

SHACL validation is used to enforce applicable semantic constraints at the
defined validation boundary. The Financial Assertion Expert performs
downstream financial evidence and assertion analysis.

The runtime uses Apache Jena TDB2 for persistent RDF storage and Apache Jena
Fuseki for serving the published dataset. Persistence validation is distinct
from successful in-memory extraction: publication must also establish that
the stored dataset can be reopened and verified.

## 8. Implementation and Evidence Status

The existence of a processing component does not, by itself, establish that
the complete pipeline has passed production validation.

Engineering claims are classified separately as:
- Implemented: the corresponding runtime component or mechanism exists.
- Regression-tested: the specified behaviour has passed its identified tests.
- Integration-validated: the components have passed the identified integrated
  execution and persistence checks.
- Not established: available evidence does not yet support the claim.

Performance results must identify their workload, execution conditions, and
measurement scope. A Loader measurement must not be represented as a complete
pipeline benchmark.
