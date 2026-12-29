# Peculiar Library
## Financial Assertion Extraction Service Delivery Requirements Specification

**Document ID:** PL-SDR-001
**Version:** 0.1 — Initial Draft
**Status:** Proposed requirements for review
**Business offering:** Financial Assertion Extraction
**Initial service area:** Kenya
**Initial exchange coverage:** Nairobi Securities Exchange (NSE)
**Baseline:** Peculiar Library Public Website and Storefront Business Requirements Specification (BRS) v0.1
**Prepared:** 28 December 2026

---

## 1. Purpose

This specification defines how Peculiar Library will deliver its Financial Assertion Extraction offering to customers.

It translates the business objectives and scope established in the BRS into operational requirements covering:

- Discovery of the Financial Assertion Extraction service.
- Identification of companies, reporting periods and source documents.
- Extraction and organisation of financial assertions.
- Preservation of source evidence and provenance.
- Access to a consistent underlying assertion state through multiple representations.
- Delivery, retrieval and subsequent use of extracted information.
- Service quality, transparency and customer support.

This document specifies required business behaviour. It does not certify that every requirement has already been implemented.

## 2. Service Definition

### 2.1 Principal service

Peculiar Library provides Financial Assertion Extraction from corporate financial documents within its approved coverage.

The service transforms information contained in financial documents into structured financial assertions associated with relevant documentary evidence and provenance.

The business offering is the extracted financial information, not a collection of unrelated file formats.

### 2.2 Underlying information state

The service shall maintain one logically coherent financial assertion state.

That state shall preserve, as applicable:

- Financial assertion identity.
- Assertion values and associated financial concepts.
- Relevant units, periods and contextual information.
- Relationships between assertions.
- Source-document references.
- Documentary evidence supporting extracted assertions.
- Provenance and processing information.
- Relevant qualification, uncertainty or extraction limitations.

### 2.3 Multiple representations

The same underlying assertion state shall support multiple representations, subject to the capabilities and limitations of each representation.

| Representation or mechanism | Business purpose |
|---|---|
| RDF | Semantic representation of assertions and their relationships. |
| JSON | Structured interchange and application consumption. |
| CSV | Tabular consumption and spreadsheet analysis. |
| Markdown | Human-readable presentation and documentation. |
| TDB2 | Persistent RDF dataset storage and query mechanism. |
| Other supported representations | Additional delivery modalities subject to requirements and validation. |

A change in representation must not silently change the identity, meaning or source provenance of an assertion.

Where a representation cannot express all the semantic relationships available in the underlying state, that limitation must be documented.

TDB2 shall be treated as a database and data-access mechanism. Whether customers receive direct database access or use an intermediary service interface remains an open business decision.

## 3. Initial Service Coverage

### 3.1 Geographical and exchange scope

The initial service shall focus on:

- Country: Kenya.
- Securities exchange: Nairobi Securities Exchange.
- Corporate financial documents associated with the approved NSE coverage.

The Johannesburg Stock Exchange, other South African markets and other international exchanges are excluded from this initial scope.

### 3.2 Industry coverage

The initial source collection includes documents associated with the following industry categories:

- Agriculture.
- Automotive and Accessories.
- Banking.
- Commercial and Services.
- Diversified.
- Energy and Petroleum.
- Financial Services.
- Insurance and Investment.
- Manufacturing and Allied.
- Media and Publishing.
- Real Estate.
- Telecommunications and Technology.

The presence of a company or document in the source collection does not automatically mean its financial assertions have been extracted, validated or published.

Published coverage must be based on actual processing and release records.

## 4. Service Delivery Lifecycle

### 4.1 Discovery

Customers shall be able to discover:

- What Financial Assertion Extraction provides.
- Which market and exchange are covered.
- Which companies and reporting periods have available information.
- Which representations are supported.
- What documentary evidence and provenance information accompany the results.
- Known limitations and coverage gaps.

### 4.2 Information identification and request

Customers shall be able to identify the financial information they require.

The request process should support identification of:

- Listed company or reporting entity.
- Reporting period.
- Relevant financial document, where known.
- Required information or extraction scope.
- Preferred representation or access mechanism.

The service must distinguish between information already extracted and available for delivery and information requiring additional processing.

### 4.3 Processing and extraction

Where processing is required, the service shall:

1. Identify the relevant source document.
2. Process the document through the extraction workflow.
3. Identify and organise financial assertions.
4. Associate assertions with documentary evidence.
5. Preserve relationships and provenance.
6. Record processing outcomes and applicable limitations.

The service shall not present an unsuccessful or incomplete extraction as a completed result.

### 4.4 Quality and release control

Before results are made available as published service outputs, the release process shall establish:

- The identity of the source document.
- The relevant extraction and processing status.
- The availability of supporting evidence.
- The applicable validation status.
- Known limitations affecting interpretation.
- The representations approved for delivery.

Processing completion, technical validation and business approval for publication must remain distinguishable.

### 4.5 Representation and delivery

The service shall make approved financial assertion information available through supported representations.

All representations shall derive from the same underlying assertion state rather than independently maintained collections of financial assertions.

The service shall identify the representation supplied and communicate any limitations relevant to its use.

### 4.6 Retrieval and subsequent access

Customers should be able to retrieve previously released information without having to treat each representation as a separate financial information product.

The service should preserve sufficient identifying information to associate a retrieved representation with its underlying assertion state and source documents.

### 4.7 Customer support and feedback

The public website shall provide a means for customers to:

- Make service enquiries.
- Report inaccessible or apparently incomplete information.
- Request clarification about extraction results.
- Report suspected errors or provenance issues.
- Request information about coverage and availability.

## 5. Business Requirements

| ID | Requirement |
|---|---|
| SDR-001 | The service shall provide Financial Assertion Extraction as its principal business offering. |
| SDR-002 | Initial service coverage shall be limited to the Kenyan market and NSE-related corporate financial documents. |
| SDR-003 | The service shall distinguish source documents, extracted assertions, published results and processing records. |
| SDR-004 | Each published assertion shall retain an appropriate association with its supporting source evidence. |
| SDR-005 | The service shall maintain one logically coherent underlying assertion state. |
| SDR-006 | Supported representations shall derive from that underlying state. |
| SDR-007 | The service shall support RDF, JSON, CSV and Markdown representations, subject to release and validation requirements. |
| SDR-008 | TDB2 shall be recognised as a persistence and query mechanism, not automatically treated as a customer download format. |
| SDR-009 | The service shall communicate which companies, reporting periods and documents have available extracted information. |
| SDR-010 | The service shall distinguish information available for retrieval from information requiring further processing. |
| SDR-011 | The service shall communicate extraction limitations and relevant validation status. |
| SDR-012 | The service shall provide a customer-facing enquiry and feedback mechanism. |
| SDR-013 | The service shall avoid presenting unsupported assertions of completeness, accuracy or assurance. |
| SDR-014 | The service shall preserve sufficient identifiers and provenance to associate different representations with the same underlying information state. |
| SDR-015 | The service shall maintain a record of which outputs have been approved for publication. |

## 6. Information and Provenance Requirements

The service shall treat documentary evidence and provenance as integral parts of the offering.

For each published extraction, the information record should identify, where available:

- Reporting entity.
- Document title and document type.
- Reporting period.
- Source-document identity.
- Extraction status.
- Assertion identifiers.
- Relevant evidence references.
- Validation and publication status.
- Applicable limitations.

The service should make it possible to move from a published financial assertion to its supporting documentary evidence.

Where a particular representation cannot carry all provenance information directly, an associated provenance record or retrieval mechanism shall be provided.

## 7. Service Quality Requirements

### 7.1 Consistency

Different representations of the same assertion state must not contradict one another because of separate maintenance or uncontrolled transformation.

### 7.2 Traceability

Published assertions must have traceable relationships to their source material, subject to the evidence available.

### 7.3 Transparency

The service must distinguish measured and verified outcomes from estimates, assumptions and unverified information.

### 7.4 Availability

The service should communicate whether an output is available, undergoing processing, incomplete, unavailable or withdrawn.

### 7.5 Reproducibility

The service should retain sufficient source and processing identification to support investigation and reproducibility of published results.

The availability of processing records shall not be represented as proof of computational reproducibility where required inputs, software, dependencies, or execution conditions are inaccessible.

### 7.6 Security and access control

Customer access to published information and internal processing resources shall be governed by defined access permissions.

Public access to the website shall not imply public access to internal databases, source repositories or private implementation resources.

## 8. Proposed Service Delivery Architecture

The following describes the logical business flow, not a claim that all customer-facing components currently exist.

**Customer-facing layer**
- Public website and service information.
- Coverage discovery.
- Service enquiry and request intake.
- Retrieval of approved outputs.

**Financial information processing layer**
- Source-document identification.
- Financial Assertion Extraction.
- Evidence and provenance association.
- Processing and validation records.

**Underlying information layer**
- One coherent financial assertion state.
- Persistent semantic data.
- Assertion identity and relationships.
- Supporting evidence and provenance.

**Representation and access layer**
- RDF.
- JSON.
- CSV.
- Markdown.
- Other approved representations.
- Database-backed query access where authorised.

The internal GitHub repository, Peculiar Library Web, is a source repository supporting the website implementation. It is not the customer-facing storefront or the service itself.

## 9. Service Delivery Design Acceptance Criteria

The service delivery design will be considered aligned with this specification when the following can be demonstrated:

These criteria assess alignment of the proposed service delivery design with the business requirements. They do not, by themselves, establish production readiness, operational acceptance, or fulfilment of customer service commitments. Operational acceptance criteria shall be defined before the service is released for customer use.

1. A customer can identify the Financial Assertion Extraction offering and understand its initial NSE coverage.
2. Available company, reporting-period and document coverage can be distinguished from unprocessed source material.
3. A published financial assertion can be associated with its supporting source evidence.
4. The same underlying assertion state can be represented in the supported formats.
5. Representation changes do not silently create different assertion identities or financial meanings.
6. Limitations of representations that cannot express the complete underlying semantic state are documented.
7. Processing, validation and publication statuses are distinguishable.
8. Customers can identify how to make enquiries and report issues.
9. Internal processing resources are not inadvertently exposed through public customer access.
10. Published coverage claims correspond to actual processing and release evidence.

## 10. Open Business Decisions

The following decisions require explicit approval before the corresponding service commitments can be finalised.

### OBD-001 — Customer access model

Determine whether customers will receive:
- Public access to selected published outputs.
- Registered access to a wider information collection.
- Paid access to selected outputs or services.
- Institutional or enterprise access.
- A combination of these arrangements.

No pricing or payment arrangement is assumed in this draft.

### OBD-002 — Delivery model

Determine whether customer delivery will use downloadable representations, an online query interface, an API, customer-specific extraction services or a combination.

### OBD-003 — Database access

Determine whether TDB2 remains exclusively an internal persistence and query mechanism or whether a controlled database-backed access service will be offered to customers.

### OBD-004 — Processing requests

Determine whether customers can request extraction of documents not yet processed and how such requests will be assessed and fulfilled.

### OBD-005 — Initial publication coverage

Approve the companies and reporting periods to prioritise for the initial public service.

### OBD-006 — Commercial model

Determine whether the initial storefront will support online transactions or begin with service enquiries and manually managed fulfilment.

### OBD-007 — Customer priority

Identify the primary customer group for the initial release, such as researchers, financial analysts, investors, financial institutions or other professional users.

## 11. Requirements Governance

This specification is a proposed operational requirements document derived from the established Peculiar Library Public Website and Storefront Business Requirements Specification (BRS) v0.1 baseline.

It does not amend the BRS or establish that proposed service features have been implemented.

Changes to approved business scope, access arrangements, customer commitments and service coverage shall be documented and reviewed before adoption.

The terms used to express requirements have the following meanings:

- **Shall:** A mandatory requirement.
- **Must:** A mandatory condition, where used in explanatory statements.
- **Should:** A recommended behaviour that is not mandatory unless formally adopted.
- **May:** A permitted behaviour or optional capability.

Implementation evidence and service acceptance evidence shall be maintained separately from the requirements themselves.

---

**End of initial draft**
