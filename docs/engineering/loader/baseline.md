# PDF Loader: Production Performance Baseline

## 1. Purpose

This document records the production workload and initial performance measurements for the PECULIAR PDF Loader.

The baseline provides a reference for evaluating subsequent performance changes. It measures direct Loader execution rather than the complete PDF processing pipeline.

## 2. Workload Identity

| Attribute | Value |
|---|---|
| Document | EAAG 2023 Annual Report |
| Pages | 67 |
| PDF version | 1.7 |
| Outline present | No |
| Bookmark count | 0 |
| File size | 1,464,075 bytes |
| SHA-256 | `7dd5605295e63ae55dcbfdf7f853b79612827522b91537b34f2d4db8d7e69875` |
| Measurement date | 2026-12-22 |

## 3. Execution Environment

| Attribute | Environment |
|---|---|
| Java | OpenJDK 21.0.11 |
| Maven | 3.9.14 |
| Initial JVM heap | 256 MiB |
| Maximum JVM heap | 2 GiB |
| Execution mode | Direct Clojure invocation of the Loader |
| RDF model | Isolated in-memory Jena model |

## 4. Initial Production Measurement

The initial direct Loader invocation recorded the following results:

| Metric | Result |
|---|---:|
| Total Loader execution | 399.694704 seconds |
| Pages processed | 67 |
| Final RDF model triples | 4,881,830 |

The execution time corresponds to approximately 6 minutes and 40 seconds.

The measured operation was `extract-physical-observations!`.

## 5. Measurement Scope

The measurement covers direct Loader extraction into an isolated in-memory Jena model.

It excludes:

- Execution of downstream processing stages.
- Complete PDF pipeline execution.
- Shared TDB2 publication.
- Subsequent financial assertion analysis.

The baseline is therefore a measurement of the Loader's extraction workload, not an end-to-end processing-time measurement.

## 6. Performance Objectives

The following values are proposed engineering milestones rather than demonstrated capabilities or delivery guarantees.

| Milestone | Proposed execution time |
|---|---:|
| Initial improvement objective | 240 seconds or less |
| Subsequent improvement objective | 120 seconds or less |
| Stretch objective | 60 seconds or less |

All performance objectives are subordinate to preservation of source evidence, RDF semantics, and extraction fidelity.

## 7. Interpretation and Limitations

The initial baseline represents one recorded execution. It does not establish a statistical performance distribution or demonstrate repeatability across multiple controlled runs.

The initial measurement also does not isolate the individual costs of PDF text extraction, visual stream scanning, RDF statement construction, or Jena model insertion.

Subsequent instrumented measurements identify RDF statement construction as the dominant measured cost. Those findings are documented separately in [Bottleneck Analysis](bottleneck-analysis.md).

The baseline is a reference measurement, not evidence that a particular optimization has succeeded.
