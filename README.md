# BomSphere-SBOM-Analysis-Platform
BomSphere, an offline Software Bill of Materials (SBOM) platform built entirely with Python, designed to simplify software supply chain security and enables security professionals and developers to scan projects or upload existing files to analyze software components, vulnerabilities, and policy violations through an intuitive, 

# BomSphere SBOM Test Dataset

This dataset contains synthetic SBOM fixtures for testing a local SBOM parser.
It is intentionally synthetic: package names/versions resemble common ecosystems,
but this is not a claim that these files were generated from a real build or that
the listed dependency graph reflects upstream package metadata.

## Files

- `cyclonedx/bomsphere-demo.cdx.json` — CycloneDX 1.6 JSON fixture.
- `spdx/bomsphere-demo.spdx.json` — SPDX 2.3 JSON fixture.
- `negative-tests/malformed-json.json` — invalid JSON syntax; parser should reject gracefully.
- `negative-tests/unsupported-format.json` — valid JSON but not an SBOM format.
- `negative-tests/spdx-missing-required-fields.json` — intentionally incomplete SPDX-like JSON.

## Positive fixture coverage

- Application/document metadata and timestamps
- 8 library/package records
- Versions, descriptions, suppliers/originators
- PURLs and package-manager external references
- MIT and Apache-2.0 license declarations
- SHA-256 checksums/hashes
- Dependency relationships
- CycloneDX properties and external references

## Suggested acceptance checks

1. Detect CycloneDX vs SPDX by document fields, not filename alone.
2. Extract all 8 packages/components from each positive fixture.
3. Preserve package name, version, license, checksum and PURL.
4. Build dependency relationships without treating package order as dependency order.
5. Report missing/unknown fields without crashing.
6. Reject malformed JSON and unsupported formats with useful error messages.
7. Do not report vulnerability findings from these files: no CVE assertions are included.

## Important

The positive files are parser/feature test fixtures, not vulnerability intelligence.
For vulnerability testing, ingest a separately sourced VDR/VEX or SBOM that contains
verified vulnerability records, and retain its source and retrieval date.
