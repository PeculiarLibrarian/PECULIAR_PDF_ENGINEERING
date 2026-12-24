# PDF Loader

## Overview

The PDF Loader is the source-ingestion component of the PECULIAR PDF Runtime. It converts source PDF documents into structured RDF evidence for subsequent processing stages.

Its primary responsibility is to establish a machine-readable representation of the source document while retaining the physical and textual evidence needed by downstream components.

## Architecture and Responsibilities

The Loader is responsible for:

- Establishing document and PDF representation resources.
- Identifying and representing individual pages.
- Recording page ordering and document membership.
- Extracting page text and text-position observations.
- Representing page dimensions and MediaBox and CropBox boundaries.
- Materializing extracted observations as RDF statements in the shared Jena model.

The Loader establishes the source-evidence foundation consumed by subsequent processing stages. It does not perform the responsibilities of downstream structural interpretation or financial assertion analysis.

## Validation

The Loader has been evaluated through two complementary validation approaches:

**Synthetic regression testing**

An independent test suite uses a deterministic, synthetic two-page PDF and isolated in-memory Jena models. It completed three tests comprising 258 assertions, with zero failures and zero errors.

**Production-document evaluation**

The EAAG 2023 Annual Report, comprising 67 pages, was used to evaluate extraction performance and RDF output fidelity. The direct Loader baseline completed in approximately 400 seconds and produced 4,881,830 final RDF model triples.

Further measurements and the detailed validation results are documented in:

- [Production baseline](baseline.md)
- [Bottleneck analysis](bottleneck-analysis.md)
- [Validation results](validation-results.md)

## Performance Assessment

RDF statement construction is the dominant measured component of Loader execution. Production evaluation of a pre-sized RDF statement buffer did not establish a repeatable end-to-end performance improvement.

The Loader meets the current single-document operational acceptance ceiling of 600 seconds for the evaluated EAAG workload. This finding does not establish throughput readiness for large-scale batch processing.

## Acceptance

The Loader satisfies its current functional, regression, and single-document operational acceptance criteria.

Its performance at larger workloads, including batch throughput and resource consumption under concurrent processing, remains an outstanding production engineering objective.

No repeatable production performance improvement is claimed.
