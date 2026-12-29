# PDF Loader: Validation Results and Acceptance

## 1. Assessment Summary

The PECULIAR PDF Loader has completed internal synthetic-PDF regression testing and production-document evaluation.

The results document functional regression coverage, preservation of observed production output counts across the evaluated runs, and EAAG execution times below the previously documented internal 600-second single-document threshold.

Production performance improvement from RDF statement buffer pre-sizing remains inconclusive.

## 2. Acceptance Criteria

The Loader is evaluated against the following criteria:

- Correct representation of source documents and pages.
- Preservation of required page, text, and text-position observations.
- Correct RDF relationships and physical page metadata.
- Deterministic RDF graph output for identical synthetic input.
- Rejection of invalid extraction inputs.
- Execution below the previously documented internal 600-second single-document threshold for the evaluated EAAG workload.

Performance improvement is evaluated separately from functional correctness. Meeting the operational execution ceiling does not establish an optimization benefit or production-scale batch throughput.

## 3. Synthetic-PDF Regression Suite

**Date:** 2026-12-23

**Test source:** Maintained in the private runtime repository; not included in this public engineering record.

**Fixture:** Deterministic synthetic two-page PDF generated with PDFBox 3.0.1.

**RDF target:** Isolated in-memory Jena models.

### 3.1 Results

| Measure | Result |
|---|---:|
| Tests executed | 3 |
| Assertions | 258 |
| Failures | 0 |
| Errors | 0 |
| RDF statements per extraction | 1,484 |
| Separate extraction runs observed | 3 |

### 3.2 Coverage

The suite exercises the public `loader/extract-physical-observations!` entry point and validates:

- Document and representation resources and their relationships.
- Page count, ordering, sequence positions, and page membership.
- MediaBox and CropBox resources.
- Page text and text-position observations, including Unicode.
- Deterministic RDF graph output across separate extractions.
- Rejection of a missing PDF and a blank document URI.

Each observed extraction produced 1,484 RDF statements. Repeated extraction into separate in-memory models produced isomorphic RDF graphs. These were internal project regression tests; the separate models do not constitute independent external verification.

### 3.3 Limitations

The regression fixture is synthetic and contains two pages. It does not establish comprehensive coverage of every PDF feature.

In particular, the suite does not establish coverage of image extraction, graphics, bookmarks, or visual observations. It is a functional regression suite, not a production-scale performance benchmark.

**Synthetic regression disposition: PASS.**

## 4. Production Extraction Evaluation

**Date:** 2026-12-22

**Source:** EAAG 2023 Annual Report.

**Document length:** 67 pages.

**SHA-256:** `7dd5605295e63ae55dcbfdf7f853b79612827522b91537b34f2d4db8d7e69875`

Two separate pre-sized Loader executions were evaluated using direct extraction into isolated in-memory Jena models.

### 4.1 Output Fidelity Measurements

| Output | Reference | Pre-sized run A | Pre-sized run B |
|---|---:|---:|---:|
| Page count | 67 | 67 | 67 |
| RDF statements | 4,676,921 | 4,676,921 | 4,676,921 |
| Final Jena model triples | 4,881,830 | 4,881,830 | 4,881,830 |

Both runs produced matching page, statement, and final triple counts.

These matching counts establish output-count consistency. They do not independently prove complete RDF graph isomorphism against an unmodified production baseline.

No downstream processing stage or TDB2 publication was included in these measurements.

### 4.2 Performance Measurements

| Stage | Pre-sized run A (ms) | Pre-sized run B (ms) |
|---|---:|---:|
| PDF text extraction | 33,341.151 | 38,544.428 |
| RDF materialization | 354,180.725 | 389,226.775 |
| RDF model insertion | 29,437.742 | 33,626.199 |
| RDF statement construction | 324,649.559 | 355,452.299 |
| Visual stream scanning | 584.444 | 449.727 |
| Total elapsed | 389,395.115 | 429,668.740 |

The initial unmodified production baseline recorded 399.694704 seconds.

The two pre-sized runs completed in approximately 389.4 and 429.7 seconds. Their variation does not establish a repeatable performance improvement.

## 5. Pre-Sizing Evaluation

The pre-sized RDF statement buffer is provisionally retained.

The production runs preserved the measured statement and triple counts. However, the performance results were variable, and the available measurements do not establish a statistically reliable speedup.

**Production performance improvement: INCONCLUSIVE.**

No production optimization benefit is claimed.

## 6. Validation Summary

| Validation area | Result |
|---|---|
| Synthetic regression suite | PASS |
| Regression assertions | 258; zero failures and zero errors |
| Repeated synthetic RDF graph consistency | PASS |
| Production page-count consistency | PASS |
| Production RDF statement-count consistency | PASS |
| Production final triple-count consistency | PASS |
| Previously documented internal 600-second threshold | PASS for evaluated EAAG workload |
| Repeatable pre-sizing performance improvement | INCONCLUSIVE |
| Large-scale batch throughput | NOT ESTABLISHED |

## 7. Limitations and Outstanding Production Objectives

The available evidence is bounded by the evaluated synthetic fixture and one production financial report.

It does not establish comprehensive extraction coverage across all PDF features, representative performance across diverse financial reports, or statistical repeatability across a broad production workload.

It also does not establish memory stability, concurrent processing capacity, or batch throughput at production scale.

These are separate performance and scalability objectives. They are not implied by successful single-document extraction.

## 8. Acceptance Decision

**The available evidence supports the documented Loader contract for the tested synthetic fixture and records the single-document execution results for the evaluated EAAG workload only.**

The synthetic regression suite completed without failures or errors. The EAAG production evaluation preserved the measured page count, RDF statement count, and final model triple count across the two pre-sized executions. The measured execution times remained within the previously documented 600-second single-document operational ceiling.

The 600-second ceiling is treated here as a previously documented internal acceptance criterion. The available records do not establish its approval authority, approval date, or formal authorization history. It is not presented as an externally approved service-level agreement.

The pre-sized RDF statement buffer remains provisionally retained, but its production performance benefit is unproven.

**Acceptance is limited to the validated Loader contract for the tested synthetic fixture and the recorded single-document execution results for the evaluated EAAG workload. It does not establish a formally approved service-level commitment, production-scale batch throughput, or overall pipeline performance.**
