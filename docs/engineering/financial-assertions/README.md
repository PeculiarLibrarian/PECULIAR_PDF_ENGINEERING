# Financial Assertion Expert

## 1. Purpose

The Financial Assertion Expert is the downstream financial-evidence analysis
component of the PECULIAR PDF Runtime.

It operates on the RDF representation produced by the preceding document
processing stages. Its purpose is to collect, organize, interpret, and validate
documentary evidence relevant to financial assertions while retaining links
to the source document context.

It is not, by itself, an independent audit opinion or a guarantee that reported
financial values are economically correct.

## 2. Evidence Collection

The implementation collects several categories of documentary evidence:

- Textual evidence associated with document pages.
- Text-position observations used in documentary-line reconstruction.
- Tabular cell evidence.
- Table-header and unit-header evidence.
- Structural interpretations associated with extracted content.
- Documentary section and reporting-period context.
- Financial presentation declarations.

Evidence collection retains page-level source associations. The implementation
also partitions textual evidence and reconstructs documentary lines to support
subsequent analysis.

## 3. Tabular Evidence and Assertion Candidates

The financial assertion extractor identifies table-cell evidence and associated
header evidence. It constructs assertion candidates from extracted tabular
content rather than treating isolated numeric strings as sufficient evidence.

The expert enriches candidates using structural interpretations, documentary
context, column-header information, and reporting-period information.

The implementation includes handling for header association, including
span-covered headers and cases where a header cannot be associated
unambiguously.

Candidate extraction and enrichment should not be confused with proof that a
candidate is a valid financial assertion. Subsequent validation and source
grounding remain necessary.

## 4. Financial Presentation Context

The expert identifies financial presentation declarations, including:

- Currency indications.
- Scale declarations.
- Rounding declarations.
- The documentary table scope to which presentation context applies.

These declarations provide context for interpreting reported values. They are
not equivalent to independently verifying exchange rates, accounting policies,
or the underlying financial transactions.

## 5. Source Grounding and Provenance

The implementation includes source-grounding validation and retains documentary
page associations for extracted evidence.

The intended evidence chain connects a candidate to its documentary context,
including the relevant page, text, table, and header observations where
available.

This is important because a numeric value without its documentary context may
be ambiguous. Page provenance and header associations help preserve the
information needed to interpret the value.

The presence of provenance links does not, by itself, establish that every
possible assertion is correctly interpreted or that every source association
has been validated across all PDF layouts.

## 6. Financial Value Observation Validation

The expert loads financial-presentation ontology and SHACL shape resources.
It uses these resources to validate financial value observations generated
from extracted candidates.

This validation is distinct from the general document-level SHACL validation
performed at the pipeline boundary.

The two validation concerns should not be conflated:

- Document-level validation addresses applicable structural and semantic
  constraints on the processed document representation.
- Financial-presentation validation addresses constraints applicable to the
  financial value observations handled by the expert.

## 7. Regression-Test Coverage

The runtime regression tests include coverage for:

- Textual evidence partitioning and page provenance.
- Text-position ordering and provenance.
- Incomplete text-position observations and invalid observations.
- Hierarchical content evidence grouped by page.
- Integration of textual evidence partitions.
- Table-cell and table-header evidence provenance.
- Table assertion candidate values and header associations.
- Header association under span coverage and unassociated-header conditions.
- Fragment alignment and position-span requirements.
- Tabular observation selection.
- Source-grounding checks.
- Financial value observation validation.

These tests establish coverage of specified behaviours. They do not, by
themselves, establish comprehensive correctness across all financial
document types or successful end-to-end production validation.

## 8. Performance and Memory Considerations

The expert performs evidence processing over a potentially large RDF model.
Text-position evidence is streamed into documentary-line reconstruction rather
than retained as a redundant aggregate result.

This implementation choice is intended to reduce unnecessary intermediate
memory retention. Its effectiveness under representative production workloads
must be evaluated through measured execution and memory evidence.

No general throughput, memory ceiling, or concurrent-processing guarantee is
claimed in this document.

## 9. Limitations and Validation Status

The implementation and regression tests establish the presence of the
described mechanisms and test coverage for selected behaviours.

The available evidence does not establish:

- Complete financial assertion extraction across all PDF layouts.
- Independent verification of the truth of reported financial figures.
- Full accounting-standard compliance or audit assurance.
- Comprehensive accuracy across multiple issuers, reporting periods, and
  document types.
- Production-scale throughput or memory stability across a representative
  workload.
- Successful end-to-end validation of every pipeline stage for every input.

These are separate evaluation objectives requiring documented test
workloads, acceptance criteria, and reproducible results.

## 10. Implementation References

Primary runtime implementation:

- `financial_assertion_expert.clj`
- `financial_assertion_extractor.clj`

Regression coverage:

- `optimization_regression_test.clj`

The implementation is maintained in the separate PECULIAR PDF Runtime
repository. This document records public engineering behaviour and validation
scope; it does not reproduce private implementation details or internal
algorithmic logic.
