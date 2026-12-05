---
description: 'Termbox release notes: what changed in each version, including ValueSet/$expand, ConceptMap/$translate, SNOMED CT ECL support, performance and conformance fixes.'
---

# Release Notes

## 1.0.3

- **ValueSet/$expand**: request validation improvements and rules engine fixes.
- **ConceptMap/$translate**: a map is still used when its `sourceScope` ValueSet cannot be found.

## 1.0.2

- **ConceptMap/$translate**: `group.unmapped` support (`fixed`, `use-source-code`, `other-map`).
- **ConceptMap/$translate**: source and target codes are checked against their CodeSystems.
- **Performance**: global language packs are cached.

## 1.0.1

- **ConceptMap/$translate**: reverse translation.
- **CodeSystem supplements**: global language packs support.
- **Canonical resolution**: contained ValueSets support.
- Bug fixes and conformance improvements in `$expand`, `$lookup`, `$validate-code`, supplements and canonical version resolution.

## 1.0.0

- **FHIR REST**: `read` interaction and instance-level operation invocation.
- **FHIR search**: `_elements` parameter support.
- **SNOMED CT**: Expression Constraint Language (ECL) support.
- **Implicit ValueSets**: `CodeSystem.valueSet` support.
- **Performance**: ECL evaluation, `$expand`, search and full-text search improvements.
- Bug fixes and further conformance improvements.

## 0.17.1

- Enable streaming ingestion for standalone CodeSystems
- CodeSystems reprops, ingestion and validation fixes
- Canonical resolution fixes

## 0.17.0

- Support for SNOMED CT post-coordination in `CodeSystem/$lookup`, `CodeSystem/$validate-code`, and `ValueSet/$validate-code`
- Bug fixes and other enhancements

## 0.16.0

- ConceptMap list/details UI pages, and a ConceptMap/$translate ops UI page
- CORS support for the FHIR API
- Lakebase Postgres instance support
- Bug fixes and other enhancements

## 0.15.0

- Fuzzy search support
- Binary package, extensional valueset support
- Performance improvements and bug fixes

## 0.14.0

- CodeSystem/$find-matches, basic support
- Multi-invoke support for CodeSystem/$find-matches
- FHIR search support for `name:contains` param
- ConceptMap/$translate support for codeableConcept
- Improved FHIR multi-version support (R4, R5, R6)
- Canonicals resolution improvements
- Bug fixes and general enhancements

## 0.13.1

- Readonly mode fixes.
- Include supplement bug fixes.

## 0.13.0

- Readonly mode and other toggles (ui, admin, fhir). See [Feature toggles](configuration.md#feature-toggles)
- Several FHIR API and content conformance and alignment improvements.
- Maybe fixes and enhancements.

## 0.12.2

- Performance improvements on pagination
- Fix memory leak on large data.yaml

## 0.12.1

- Multibranch valuesets pagination bug fixes

## 0.12.0

- $lookup: Support for accept-language HTTP header
- data.yaml: New source type: resource
- npm loader: Dependency control, see docs
- paging: Configurable total behavior
- Bug fixes and other enhancements

## 0.11.1

- Metrics endpoint and status codes fixes

## 0.11.0

- Support for `ConceptMap` and `ConceptMap/$translate`
- Support for SNOMED implicit concept maps
- Atom: support for `client_id_env` as well as `client_id_file` and `client_secret_file`
- Data.yaml: support for local npm packages
- Bug fixes and other enhancements

## 0.10.0

- JSON file ingestion improvements: Streaming JSON for lower memory consumption
- Prometheus metrics support (/metrics)
- Admin reset endpoint (/admin/reset)
- Some performance improvements
- Bug fixes and other enhancements

## 0.9.0

- FHIR Ops interface: Ability to run FHIR Operations from Termbox UI
- Resource details interface: Detailed view for CodeSystems and ValueSets
- Atom: Filter support
- Data Loader: sync: true option for content synchronization
- Bug fixes and other enhancements

## 0.8.0

- Support for syndication feed
- Support for batch request
- Data loading fixes

## 0.7.0

- Content preload from config file
- Support for gallery source
- Support for bundle source
- Support for supplements (data only)
- FHIR packages loading fixes
- Security patch for ValueSet operations

## 0.6.0

- FHIR package registry integration
- Licensing
- Ability to control ingestion resources
- Bug fixes

## 0.5.0

- Support for deleting CodeSystem and ValueSet via FHIR API
- Conformance bug fixes

## 0.4.0

- Performance improvements
- Binary ingestion improvements
- Support for the creation of CodeSystem and ValueSet via FHIR API
- Conformance bug fixes
