# PDF Loader: Public Behavioural Test Specification

## 1. Purpose

Define the observable behaviour expected from PDF document ingestion.

The Loader must represent source-document and page evidence in a structured
RDF graph while preserving document structure, text, positioning, and
provenance.

## 2. Test fixture

Use a deterministic synthetic PDF containing two pages.

The fixture should include:

- Distinguishable text on each page.
- Multiple text observations.
- Unicode text.
- Valid page dimensions.

Each test execution must use an isolated RDF model.

## 3. Behavioural requirements

### 3.1 Document representation

Verify that extraction produces document and representation resources
with the required relationships.

### 3.2 Page structure

Verify:

- Correct page count.
- Page ordering and sequence positions.
- Page membership in the document.
- MediaBox and CropBox representation.

### 3.3 Text evidence

Verify:

- Page text is represented.
- Text-position observations are retained.
- Unicode content is preserved.
- Text observations retain their page associations.

### 3.4 Deterministic output

Extract the same fixture independently into separate RDF models.

Verify that the resulting RDF graphs are isomorphic.

### 3.5 Invalid inputs

Verify that extraction rejects:

- A missing PDF source.
- A blank document URI.

## 4. Recorded regression evidence

The private regression suite executed on 2026-12-23 reported:

| Measure | Result |
|---|---:|
| Tests | 3 |
| Assertions | 258 |
| Failures | 0 |
| Errors | 0 |
| RDF statements per extraction | 1,484 |
| Independent extraction runs | 3 |

The independently generated RDF graphs were isomorphic.

**Recorded disposition: PASS.**

## 5. Scope limitations

The two-page synthetic fixture does not establish comprehensive PDF feature
coverage.

The recorded suite does not establish coverage of:

- Image extraction.
- Graphics extraction.
- Bookmarks and outlines.
- Comprehensive visual observations.
- Large-document performance.
- Concurrent document processing.
- Production batch throughput.

## 6. Production validation distinction

Production-document evaluation is documented separately in
[Loader validation results](../docs/engineering/loader/validation-results.md).

Matching production statement and triple counts establish output-count
consistency, not complete RDF graph equivalence.

Synthetic functional regression results must not be presented as production
performance evidence.
