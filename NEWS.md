## 4.2.0
- [LIBFQMQUER-20](https://folio-org.atlassian.net/browse/LIBFQMQUER-20): Support MARC field parsing and MARC-aware validation
- [MODFQMMGR-1191](https://folio-org.atlassian.net/browse/MODFQMMGR-1191): Support multi-indicator querying in FQM
- [LIBFQMQUER-22](https://folio-org.atlassian.net/browse/LIBFQMQUER-22): Support byte-position MARC field names for control and leader fields
- [MODFQMMGR-1234](https://folio-org.atlassian.net/browse/MODFQMMGR-1234): Label MARC leader positions `LDR` instead of `ldr`

## 4.1.0
- [MODFQMMGR-889](https://folio-org.atlassian.net/browse/MODFQMMGR-889): Remove unsupported `contains` operators for predefined repeatable fields
- [MODFQMMGR-1056](https://folio-org.atlassian.net/browse/MODFQMMGR-1056): Improve support for JSONB arrays

## 4.0.2
- Update FQTM dependency to latest version

## 4.0.1
- Update FQTM dependency to latest version

## 4.0.0
- [MODFQMMGR-613](https://folio-org.atlassian.net/browse/MODFQMMGR-613): Implement optimized Contains and StartsWith operators
- [FOLIO-4238](https://folio-org.atlassian.net/browse/FOLIO-4238): Update Java to 21
- Upgrade to folio-query-tool-metadata 3.1.0

## 3.0.1
- Bump to folio-query-tool-metadata v3.0.2, which adds the jsonbArrayType field type ([MODFQMMGR-548](https://folio-org.atlassian.net/browse/MODFQMMGR-548))

## 3.0.0
- Use Ramsons version of folio-query-tool-metadata
- Upgrade dependencies [LIBFQMQUER-14](https://folio-org.atlassian.net/browse/LIBFQMQUER-14)
- Add support for query versioning [MODFQMMGR-388](https://folio-org.atlassian.net/browse/MODFQMMGR-388)

## 2.0.0
- [LIBFQMQUER-11](https://issues.folio.org/browse/LIBFQMQUER-11): Add support for nested data structures
- [LIBFQMQUER-12](https://issues.folio.org/browse/LIBFQMQUER-12): Resolve fields with idColumnName to the original column
- [MODFQMMGR-131](https://issues.folio.org/browse/MODFQMMGR-131): Add contains_all and not_contains_all operators
- Allow boolean values to be passed as strings in query request
- [MODFQMMGR-130](https://issues.folio.org/browse/MODFQMMGR-130): Add contains_any and not_contains_any operators
- [LIBFQMQUER-9](https://issues.folio.org/browse/LIBFQMQUER-9): Add missing info to the README

## 1.1.0
- [MODFQMMGR-87](https://issues.folio.org/browse/MODFQMMGR-87):Remove non-shared FQM code
- [MODFQMMGR-119](https://issues.folio.org/browse/MODFQMMGR-119): Add $empty FQL operator

## 1.0.0
- Initial release
