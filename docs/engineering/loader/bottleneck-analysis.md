# PDF Loader: Bottleneck Analysis and Optimization Evaluation

## 1. Scope

This analysis examines the principal execution costs of the PECULIAR PDF Loader using the EAAG 2023 Annual Report.

The evaluation distinguishes PDF extraction, visual stream scanning, RDF statement construction, and Jena model insertion.

All production measurements described here used direct Loader execution and an isolated in-memory Jena model.

## 2. Production Workload

| Attribute | Value |
|---|---|
| Document | EAAG 2023 Annual Report |
| Pages | 67 |
| Measurement date | 2026-12-22 |
| SHA-256 | `7dd5605295e63ae55dcbfdf7f853b79612827522b91537b34f2d4db8d7e69875` |

## 3. Instrumented Execution

The detailed instrumented measurement recorded:

| Measurement | Result |
|---|---:|
| Total Loader execution | 393.537 seconds |
| PDF text extraction | 33.353 seconds |
| Visual stream scanning | 0.435 seconds |
| RDF materialization | 358.627 seconds |
| RDF statement construction | 333.342 seconds |
| Jena model insertion | 25.193 seconds |
| RDF statements submitted | 4,676,921 |
| Final RDF model triples | 4,881,830 |
| Pages processed | 67 |

## 4. Bottleneck Identification

Statement construction accounted for approximately 92.95% of measured RDF materialization time and approximately 84.7% of total Loader execution time.

Jena model insertion accounted for approximately 7.02% of RDF materialization time.

These measurements identify RDF statement construction, rather than Jena batch insertion, as the principal measured optimization target.

The statement-construction measurement covers RDF resource, literal, and statement creation after its measurement interval begins. The insertion measurement covers the Jena `.add` operation. The broader materialization interval also includes setup and other function overhead.

The number of RDF statements submitted to Jena is distinct from the final number of triples in the model. The two measurements describe different aspects of materialization and should not be treated as interchangeable.

## 5. Measurement Variation

The original production baseline recorded 399.695 seconds and 4,881,830 final triples.

A detailed instrumented execution recorded 393.537 seconds and the same final triple count.

An earlier instrumented execution recorded 431.666 seconds.

These are individual executions rather than a statistically sufficient controlled comparison. Their elapsed-time differences do not establish a performance improvement. Matching triple counts provide output-size evidence but do not, by themselves, establish RDF graph equivalence.

## 6. Construction-Level Investigation

The measured bottleneck identifies several areas for further technical evaluation:

- Per-observation RDF resource creation.
- Typed-literal creation.
- Vocabulary and property lookup.
- Numeric conversion.
- Statement accumulation.

The objective is to reduce construction overhead without changing the RDF evidence contract or discarding source observations.

No reduction in evidence, removal of semantic properties, or alteration of RDF meaning is justified by the current measurements.

## 7. Pre-Sized RDF Statement Buffer Evaluation

### 7.1 Motivation

A synthetic collection benchmark using 4,676,921 additions recorded lower collection-addition time with a pre-sized `ArrayList` than with the default growth strategy.

That benchmark measured collection growth overhead. It did not measure complete RDF statement construction or end-to-end Loader performance.

A production evaluation was therefore necessary to determine whether the mechanism produced a measurable benefit under the actual PDF workload.

### 7.2 Implementation

The Loader's RDF statement `ArrayList` was initialized with an estimated capacity derived from text-position, span, and visual-observation counts. Dynamic capacity growth remained enabled.

### 7.3 Production Measurements

All measurements used the same EAAG PDF, direct Loader extraction, and an isolated in-memory Jena model.

| Measurement | Unmodified A | Unmodified B | Pre-sized A | Pre-sized B |
|---|---:|---:|---:|---:|
| Total elapsed (ms) | 399,694.704 | 413,775.512 | 389,395.115 | 429,668.740 |
| RDF materialization (ms) | Not recorded | 378,268.448 | 354,180.725 | 389,226.775 |
| Statement construction (ms) | Not recorded | 347,508.365 | 324,649.559 | 355,452.299 |
| Model insertion (ms) | Not recorded | 30,664.907 | 29,437.742 | 33,626.199 |
| RDF statements | 4,676,921 | 4,676,921 | 4,676,921 | 4,676,921 |
| Final triples | 4,881,830 | 4,881,830 | 4,881,830 | 4,881,830 |

The detailed unmodified measurement preceding run B also recorded:

| Measurement | Result (ms) |
|---|---:|
| RDF materialization | 358,626.607 |
| Statement construction | 333,342.214 |
| Model insertion | 25,193.142 |

### 7.4 Interpretation

The first pre-sized production run was 5.89% faster than unmodified run B.

The second pre-sized run was 3.84% slower than unmodified run B and 10.34% slower than the first pre-sized run.

The production measurements do not constitute a controlled, statistically sufficient paired experiment. Their variation prevents attributing the first run's lower elapsed time to pre-sizing.

The synthetic benchmark supports the mechanism of reducing backing-array growth. It does not establish a repeatable end-to-end Loader performance improvement.

### 7.5 Decision

**Disposition: Provisionally retained; production performance benefit unproven.**

The pre-sized buffer is retained provisionally. Both production evaluations preserved the observed RDF statement and final triple counts, and the capacity estimate does not disable dynamic growth.

These results do not establish RDF graph equivalence or a repeatable performance gain. No production speedup is claimed.

## 8. Engineering Assessment

The available measurements establish RDF statement construction as the dominant measured Loader cost.

They do not establish that collection pre-sizing materially improves total extraction performance.

Further optimization evaluation should concentrate on the construction path while preserving the existing source-evidence contract and shared-model architecture.

The current evidence does not justify replacing the Jena insertion strategy, reducing RDF observations, removing evidence properties, or changing RDF semantics.

## 9. Remaining Performance Limitations

The current measurements do not establish:

- A statistically reliable performance distribution across repeated runs.
- Performance across a representative range of PDF sizes and complexities.
- Memory consumption and garbage-collection behaviour across large workloads.
- Throughput under concurrent document processing.
- Production-scale batch completion times.

The single-document performance findings must not be interpreted as evidence of batch-processing readiness.
