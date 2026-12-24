# Benchmark Methodology

## Principles

1. Benchmark the actual production workload wherever possible.
2. Isolate the layer under investigation.
3. Avoid unrelated pipeline work.
4. Avoid shared persistent-store writes during isolated measurements.
5. Keep JVM heap limits consistent.
6. Record execution time, output size, and relevant resource metrics.
7. Compare equivalent workloads and equivalent output contracts.
8. Distinguish warm-up effects from repeatable performance.
9. Preserve raw evidence needed to reproduce conclusions.

## Reporting

Every benchmark report must state:

- Source workload identity.
- Software and runtime versions.
- JVM configuration.
- Execution scope.
- Measurement method.
- Output characteristics.
- Results and limitations.

## Integrity

A faster result is not an improvement if it loses source evidence,
changes semantic meaning, or violates the layer contract.
