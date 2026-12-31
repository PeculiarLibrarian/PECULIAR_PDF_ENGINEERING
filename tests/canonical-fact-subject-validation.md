# CanonicalFact `hasSubject`: End-to-End Identification and RDF Handoff

**Validation date:** 31 December 2026  
**Validation status:** Regression validated  
**Pipeline boundary:** Structural Interpretation → Financial Assertion Expert

## 1. Objective

Validate that a documentary reporting entity identified during structural interpretation can be reused as the subject of a PADI CanonicalFact, preserving its documentary designation and source evidence in the shared RDF model.

The implementation uses the same Apache Jena RDF model throughout the handoff. No parallel JSON representation or semantic transport layer is introduced.

## 2. Handoff architecture

The validated process comprises three operations:

1. **Structural Role Inference** identifies a reporting entity from documentary text and produces a specification containing its designation and source text-position observation references.
2. **Structural Interpretation** materializes the specification as a DocumentaryEntity in the shared RDF model, preserving its designation and source observation relationship.
3. **Financial Assertion Expert** identifies the materialized DocumentaryEntity and reuses its URI as the CanonicalFact `padi:hasSubject` value.

The handoff is:

`Documentary text and source observations → Reporting-entity specification → DocumentaryEntity → CanonicalFact hasSubject`

## 3. Subject identity and provenance

The resulting RDF graph preserves the following relationships:

| RDF element | Responsibility |
|---|---|
| DocumentaryEntity | Represents the entity designation identified in the document. |
| `rdfs:label` | Preserves the observed documentary designation. |
| `hasSourceTextPositionObservation` | Links the documentary entity to its original Loader observation. |
| `padi:Entity` | Establishes compatibility with the PADI subject identity contract. |
| `padi:hasName` | Preserves the observed designation as a PADI entity name. |
| `padi:hasSubject` | Connects the CanonicalFact to the identified subject. |
| `dimensionEvidence` | Links the subject to documentary presentation evidence. |
| `sourceLocator` | Retains the original text-position observation URI in the evidence record. |

The Financial Assertion Expert materializes documentary PresentationEvidence containing the observed designation, source document identifier, and original observation URI.

This establishes traceability between the CanonicalFact subject and the documentary evidence supporting its identification.

A documentary designation does not, by itself, establish the external legal or organizational identity of the reporting entity. Such resolution requires independent evidence.

## 4. Regression validation

The integration regression exercises the actual reporting-entity specification producer, Structural Interpretation materialization, and CanonicalFact materialization.

It verifies that:

- The reporting-entity producer identifies the expected documentary designation.
- The generated specification retains its source observation URI.
- Structural Interpretation materializes the DocumentaryEntity in the shared RDF model.
- The Financial Assertion Expert reuses the generated entity URI as `padi:hasSubject`.
- The entity satisfies the PADI Entity class contract.
- The observed designation is preserved through `padi:hasName`.
- The original Loader observation URI remains linked to the DocumentaryEntity.
- Documentary PresentationEvidence is linked to the subject.
- The evidence retains its source document identifier and original observation URI.
- The resulting CanonicalFact satisfies the applicable SHACL validation contract.

### Test result

| Measurement | Result |
|---|---:|
| Tests executed | 40 |
| Assertions executed | 341 |
| Failures | 0 |
| Errors | 0 |

**Result:** The regression suite completed successfully on 31 December 2026.

## 5. Validation boundary

This result establishes the subject-identification and RDF materialization handoff at the component integration level.

The test uses a controlled documentary fixture and test-provided text-position observation data. The actual reporting-entity producer, Structural Interpretation materializer, and CanonicalFact materializer are exercised. The test does not independently validate full PDF extraction by the Loader.

Accordingly, this result does not establish:

- Successful identification across arbitrary production PDFs.
- Resolution to an external legal or organizational identity.
- Successful production materialization for the previously tested annual report.
- Completion of the other CanonicalFact semantic elements.
- Completion of the entire financial assertion pipeline.

These remain separate validation objectives.

## 6. Engineering conclusion

The `padi:hasSubject` identification and RDF handoff is regression validated.

A documentary reporting entity produced by Structural Role Inference and materialized by Structural Interpretation can be reused by the Financial Assertion Expert as the CanonicalFact subject in the shared RDF model.

The documentary designation and source observation provenance are preserved, and the resulting subject satisfies the applicable PADI identity and financial presentation evidence contracts.

This completes the current subject-identification work at the tested component-integration boundary.

The next CanonicalFact element, `padi:hasPredicate`, requires an independent identification and validation process. Successful Subject validation is not evidence that Predicate or the complete CanonicalFact contract has been satisfied.
