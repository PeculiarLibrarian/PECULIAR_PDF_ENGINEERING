# Processing Layer Boundaries

| Layer | Primary responsibility |
|---|---|
| Core | Establish the document model and foundational resources. |
| Loader | Read PDF source structures and materialize source observations. |
| Physical | Represent physical document and page structure. |
| Spatial | Represent spatial relationships and positioning. |
| Content | Represent document content structures. |
| Tabular | Identify and represent tabular structures. |
| Hierarchical | Represent document hierarchy. |
| Relationships | Establish relationships among represented resources. |
| Interpretation | Produce higher-level semantic interpretations. |
| Final SHACL | Validate the resulting RDF graph against authoritative shapes. |
| Financial Assertion Expert | Extract and assess financial assertions from available evidence. |

## Boundary Governance

Each layer must document:

- Accepted inputs.
- Produced outputs.
- Permitted dependencies.
- Prohibited responsibilities.
- Data and evidence preservation requirements.
- Validation criteria.

Detailed contracts must be established from implementation inspection
and recorded evidence, not inferred from layer names alone.
