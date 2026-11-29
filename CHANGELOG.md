# Changelog

This file records notable changes to the project.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
This project follows
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.4.1](https://github.com/Technosorcery/qso-io/compare/v0.4.0...v0.4.1) - 2026-11-29

### Changes

- Surface blocking cargo-deny advisories in Actions

## [0.4.0](https://github.com/Technosorcery/qso-io/compare/v0.3.0...v0.4.0) - 2026-11-28

### Breaking changes

Replace unmaintained Chrono with Jiff 1.0.3. The public date and time types
change:

- `Value::Date` contains `jiff::civil::Date` instead of `chrono::NaiveDate`.
- `AdifTime::time()` returns `jiff::civil::Time` instead of `chrono::NaiveTime`.
- `ArrlSection::from_date()` and `ArrlSection::deleted_date()` return
  `Option<jiff::civil::Date>` instead of `Option<chrono::NaiveDate>`.

Callers that name these Chrono types or use Chrono-specific methods must
update to the Jiff types and APIs. For example, use
`date.strftime("%Y%m%d")` instead of `date.format("%Y%m%d")`.

ADIF date and time validation, error spans, and source precision are
preserved. Minute-precision `HHMM` and second-precision `HHMMSS` remain
distinct, including explicitly supplied zero seconds. Leap seconds remain
invalid ADIF input.

### Changes

- Replace Chrono with Jiff for ADIF dates and times
- Check dependency security, maintenance and licenses

## [0.3.0](https://github.com/Technosorcery/qso-io/compare/v0.2.0...v0.3.0) - 2026-11-21

### Changes

- Reject empty program IDs in strict ADI application fields
- Add a streaming ADI writer

## [0.2.0](https://github.com/Technosorcery/qso-io/compare/v0.1.0...v0.2.0) - 2026-11-19

### Changes

- Document and verify ADX parser support
- Add typed ADX parsing and document rules
- Add permissive ADX parsing with located warnings
- Lend ADI headers and propagate diagnostics by value
- Extract reusable ADIF value parsing
- Drop the unused Unreleased changelog section
- Write direct instructions in project and release guides
- Clarify ADIF documentation with STE writing rules

## [0.1.0](https://github.com/Technosorcery/qso-io/releases/tag/v0.1.0) - 2026-11-17

### Added

- Strict and permissive parsers for ADI headers and QSO records.
- ASCII, ISO-8859-1 (Latin-1), and UTF-8 decoding, with field lengths
  interpreted as bytes or Unicode scalar values.
- Typed field values with arbitrary-precision integers and exact decimal
  numbers.
- Strict parsing using ADIF 3.1.8 field definitions, USERDEF types and
  constraints, and application-field type consistency.
- Input bytes, source spans, and case-insensitive field lookup with ambiguity
  diagnostics.
- Permissive parsing that keeps duplicate fields and decoding errors when
  field boundaries are known.

Minimum Rust version: 1.88. The license is MIT OR Apache-2.0.
