# Public Test Specifications

This directory documents externally observable behavioural requirements
for the PECULIAR PDF processing system.

The runtime implementation and its internal regression tests remain private.

## Test specifications

- [PDF Loader Contract](loader-contract.md)

## Testing principles

Public test specifications focus on observable behaviour, output integrity,
input validation, and reproducibility.

They do not expose private implementation namespaces, internal algorithms,
or private semantic-model dependencies.

Reported test results must distinguish synthetic fixtures from production
documents and functional correctness from performance measurements.
