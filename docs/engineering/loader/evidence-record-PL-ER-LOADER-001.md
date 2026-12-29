# Loader Engineering Evidence Record

## Record metadata

| Field | Value |
|---|---|
| Evidence record ID | PL-ER-LOADER-001 |
| Title | PDF Loader Functional and Production Performance Evidence |
| Record version | 0.1.0 |
| Evidence period | 22–23 December 2026 |
| Project | PECULIAR PDF |
| Component | PDF Loader |
| Record status | Historical evidence documented; source and reproducibility limitations remain |
| Evidence classifications | Measured; internally verified |
| Independent verification | Not established |

## 1. Purpose

This record consolidates the documented functional regression results and
production performance measurements for the PECULIAR PDF Loader.

It identifies the evaluated input, recorded execution environment, observed
results, relevant source-history information, acceptance statements, and
limitations. It distinguishes measured observations from engineering
interpretations and from claims that have not been independently established.

This record does not claim that the complete PDF processing pipeline was
validated, that the Loader is suitable for every PDF, or that the reported
performance is representative of batch or concurrent workloads.

## 2. Objective and scope

The evaluation addressed two related but distinct objectives:

1. Assess Loader behaviour using a deterministic synthetic two-page PDF
   fixture and repeated extraction into isolated in-memory RDF models.
2. Measure Loader execution against a production annual-report PDF, including
   selected extraction and RDF materialization costs.

The production measurements concern direct Loader execution and an in-memory
Jena model. They do not represent complete downstream pipeline execution,
persistent TDB2 publication, financial assertion extraction, or customer
service delivery.

The synthetic regression tests provide functional evidence for the tested
fixture and assertions. They are not a production-scale performance benchmark.

## 3. Production input identification

| Attribute | Recorded value |
|---|---|
| Document | EAAG 2023 Annual Report |
| Format | PDF 1.7 |
| File size | 1,464,075 bytes |
| Page count | 67 |
| Outline | Absent |
| Bookmarks | 0 |
| SHA-256 | `7dd5605295e63ae55dcbfdf7f853b79612827522b91537b34f2d4db8d7e69875` |
| Measurement date | 22 December 2026 |

The SHA-256 digest identifies the evaluated input file. It does not, by
itself, establish the completeness or availability of the execution
environment, source revision, or supporting dependencies.

## 4. Software and execution environment

The recorded environment included:

| Attribute | Recorded value |
|---|---|
| Java runtime | OpenJDK 21.0.11 |
| Maven | 3.9.14 |
| Initial JVM heap | 256 MiB |
| Maximum JVM heap | 2 GiB |
| RDF model | Isolated in-memory Apache Jena model |
| Execution scope | Direct Loader extraction |

The available evidence does not establish all hardware and environment
attributes for every recorded run. In particular, a complete per-run record
of CPU model, available physical memory, operating-system details, dependency
resolution state, and execution conditions is not available in the evidence
summarized here.

These omissions limit exact computational reproduction and performance
comparison.

## 5. Source revision provenance

The private runtime repository history identifies the following committed
Loader source states:

| Commit | Date | Description |
|---|---|---|
| `a6d9795ef1aa6695cc7aeb62170b5f8b9c7d3f81` | 21 December 2026 | Initial PDF pipeline publication |
| `8af6ce29b92da8f1f18e5ee3cff1d55981e999fb` | 24 December 2026 | Loader optimization and profiling |

The Loader production measurements are dated 22 December 2026. They therefore
predate the committed optimization revision `8af6ce2`.

The available Git history does not establish whether the 22 December
measurements were executed from a clean checkout of `a6d9795` or from a
working tree containing uncommitted changes. Consequently:

- `8af6ce2` is not identified as the source revision used for the
  22 December measurements.
- `a6d9795` is the preceding committed Loader source state, but cannot be
  asserted as the exact measured source state without further execution
  records.
- The exact source state used for each production measurement remains
  unverified.

The source repository is private. This public record does not publish private
implementation details or imply that the public engineering repository alone
contains everything needed to reproduce the measurements.

## 6. Methodology

### 6.1 Production evaluation

The production evaluation invoked the Loader directly against the identified
67-page PDF and an isolated in-memory Jena model.

Recorded measurements include total elapsed time, text extraction,
visual-stream scanning, RDF materialization, RDF statement construction,
and Jena model insertion.

The evaluation submitted 4,676,921 RDF statements and reported 4,881,830
final model triples in the detailed instrumented run.

### 6.2 Synthetic regression evaluation

The regression evaluation used a deterministic synthetic two-page PDF
generated with PDFBox 3.0.1.

Extraction was repeated into separate in-memory Jena models. The
documented tests covered:

- Document and representation resources.
- Page count, ordering, sequence, and membership.
- MediaBox and CropBox information.
- Page text and text-position evidence, including Unicode.
- Deterministic RDF graph output across repeated extractions.
- Rejection of a missing PDF and a blank document URI.

The regression results describe the tested fixture and assertions. They do
not establish coverage of all PDF structures, rendering behaviours, or
production document characteristics.

## 7. Production observations

### 7.1 Initial direct Loader baseline

| Metric | Observation |
|---|---:|
| Total elapsed time | 399.694704 seconds |
| Pages | 67 |
| Final RDF triples | 4,881,830 |

This was a single recorded baseline execution. It does not establish a
statistical performance distribution.

### 7.2 Detailed instrumented execution

| Metric | Observation |
|---|---:|
| Total Loader time | 393.537 seconds |
| PDF text extraction | 33.353 seconds |
| Visual-stream scan | 0.435 seconds |
| RDF materialization | 358.627 seconds |
| RDF statement construction | 333.342 seconds |
| Jena model insertion | 25.193 seconds |
| RDF statements submitted | 4,676,921 |
| Final RDF triples | 4,881,830 |
| Pages | 67 |

Within this instrumented execution, RDF statement construction accounted
for approximately 92.95% of RDF materialization time and approximately
84.7% of total Loader time. Jena insertion accounted for approximately
7.02% of RDF materialization time.

These percentages describe the recorded instrumented execution. They are
not universal proportions for other PDFs or execution environments.

The detailed instrumented run and the initial baseline reported the same
final triple count. Matching counts do not establish RDF graph isomorphism
or semantic equivalence between executions.

### 7.3 Pre-sized statement-buffer comparison

The documented comparison contains two unmodified measurements and two
pre-sized measurements.

| Metric | Unmodified A | Unmodified B | Pre-sized A | Pre-sized B |
|---|---:|---:|---:|---:|
| Total elapsed (ms) | 399,694.704 | 413,775.512 | 389,395.115 | 429,668.740 |
| RDF materialization (ms) | Not recorded | 378,268.448 | 354,180.725 | 389,226.775 |
| Statement construction (ms) | Not recorded | 347,508.365 | 324,649.559 | 355,452.299 |
| Model insertion (ms) | Not recorded | 30,664.907 | 29,437.742 | 33,626.199 |
| Statements submitted | 4,676,921 | 4,676,921 | 4,676,921 | 4,676,921 |
| Final triples | 4,881,830 | 4,881,830 | 4,881,830 | 4,881,830 |

The first pre-sized execution was approximately 5.89% faster than unmodified
B. The second pre-sized execution was approximately 3.84% slower than
unmodified B and approximately 10.34% slower than the first pre-sized
execution.

These observations do not establish a repeatable or attributable
end-to-end performance improvement. The available comparison is not a
statistically sufficient controlled experiment.

The pre-sized buffer was provisionally retained in the implementation.
Its production performance benefit remains unproven.

Matching statement and triple counts across these executions do not prove
graph isomorphism or complete semantic equivalence.

## 8. Synthetic regression results

The documented regression execution reported:

| Metric | Result |
|---|---:|
| Tests | 3 |
| Assertions | 258 |
| Failures | 0 |
| Errors | 0 |
| RDF statements per extraction | 1,484 |
| Separate extraction runs observed | 3 |

Repeated extraction into separate in-memory models produced isomorphic
RDF graphs for the synthetic fixture.

This supports deterministic graph output for the tested fixture and
implementation state. It does not establish determinism for every PDF,
every supported PDF feature, or every runtime configuration.

The test suite is internal project regression evidence. The available
records do not identify an external examiner or establish independent
verification.

## 9. Acceptance criteria and assessment

### 9.1 Functional regression

The documented synthetic regression suite completed with zero failures
and zero errors across three tests and 258 assertions.

**Assessment:** The recorded synthetic regression criteria were satisfied
for the tested fixture and assertions.

This assessment is limited to the documented test scope. It is not a
claim of comprehensive PDF conformance.

### 9.2 Single-document execution ceiling

Existing Loader documentation records a 600-second single-document
operational acceptance ceiling and marks the evaluated EAAG workload as
passing.

The measured direct Loader executions documented here were below that
recorded ceiling.

The available evidence does not establish the approval authority,
approval date, or formal authorization history for the 600-second threshold.
It is therefore reported as a previously documented internal acceptance
criterion, not as an independently verified or externally approved service
level.

**Assessment:** The recorded EAAG executions were below the documented
600-second ceiling.

### 9.3 Performance improvement

The pre-sizing comparison does not demonstrate a consistent improvement.

**Assessment:** A repeatable production performance benefit has not been
established.

### 9.4 Batch and pipeline performance

The direct Loader measurements do not establish batch throughput,
concurrent workload performance, full-pipeline completion time, or
production service capacity.

**Assessment:** These capabilities remain outside the demonstrated scope.

## 10. Verification status

| Verification category | Status |
|---|---|
| Recorded measurement inspection | Documented internally |
| Synthetic regression execution | Documented internally |
| Synthetic graph isomorphism across repeated extractions | Documented for the tested fixture |
| Exact production source revision | Not established |
| Independent evidence examination | Not established |
| Independent computational reproduction | Not established |
| Independent replication using new production inputs | Not established |

The available evidence supports documentary reporting of internal
measurements and test outcomes. It does not establish that an independent
party inspected the underlying execution artifacts, reproduced the
computations, or replicated the production evaluation.

Internal regression testing and repeated executions are not equivalent to
independent external verification.

## 11. Limitations and unresolved evidence gaps

1. The exact working-tree source state used for the 22 December production
   measurements has not been established.
2. The complete per-run hardware, operating-system, dependency, and
   configuration records are not available in this evidence summary.
3. The production performance comparison does not provide enough controlled
   repetitions for a statistically reliable performance conclusion.
4. Matching production statement and triple counts do not establish graph
   isomorphism or semantic equivalence.
5. Synthetic regression coverage is limited to the documented two-page
   fixture and assertions.
6. The 600-second acceptance threshold's formal approval provenance is
   undocumented in the available record.
7. No independent examiner, independent computational reproduction, or
   independent replication is documented.
8. Batch throughput, concurrent processing, memory behaviour under broader
   workloads, and complete pipeline performance are not established by
   these direct Loader measurements.
9. The private runtime and other required project resources are not
   distributed through this public engineering record. The public record
   alone is insufficient for complete computational reproduction.

## 12. Findings

The evidence supports the following bounded findings:

- The Loader completed the documented synthetic regression suite with
  three tests, 258 assertions, zero failures, and zero errors.
- Repeated extraction into separate in-memory models produced isomorphic
  RDF graphs for the synthetic fixture.
- The evaluated 67-page EAAG PDF was processed in the recorded direct
  Loader executions in less than the previously documented 600-second
  single-document ceiling.
- RDF statement construction was the dominant measured cost in the
  detailed instrumented execution.
- The pre-sized statement-buffer comparison did not establish a
  repeatable production performance improvement.
- The exact source state used for the 22 December production measurements
  remains unresolved.
- Independent verification and full computational reproducibility have
  not been established.

These findings must not be extended to untested PDFs, batch workloads,
concurrent processing, or the complete PDF processing pipeline.

## 13. Conclusion and evidence status

**Conclusion:** The available records document internal functional
regression results and production Loader performance observations for the
specified synthetic fixture and EAAG annual-report workload.

The evidence is sufficient to report those bounded observations and the
identified engineering findings. It is not sufficient to claim independent
verification, exact source-level reproducibility of the production runs,
a repeatable performance improvement from pre-sizing, or general
production-scale throughput.

**Evidence status:** Internally documented; limitations disclosed;
independent verification not established.

## 14. References

- `docs/engineering/evidence-record-template.md`
- `docs/engineering/reproducibility-and-independent-verification.md`
- `docs/engineering/loader/README.md`
- `docs/engineering/loader/baseline.md`
- `docs/engineering/loader/bottleneck-analysis.md`
- `docs/engineering/loader/validation-results.md`

The runtime source repository is private. The source-history identifiers
in Section 5 are included for provenance distinction, not as a claim that
the public engineering repository contains the corresponding source.
