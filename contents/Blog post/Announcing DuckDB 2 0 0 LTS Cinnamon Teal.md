---
already_read: true
date: '2026-12-09'
link: https://duckdb.org/2026/10/21/announcing-duckdb-200
read_priority: 0
relevance: 4
source: Data Elixir
tags:
- Development_tool
type: Content
upload_date: '2026-12-09'
---

https://duckdb.org/2026/10/21/announcing-duckdb-200

## Summary

DuckDB 2.0.0 LTS "Cinnamon Teal" is a major feature release introducing server mode, async I/O, VARIANT type improvements, triggers, and extensibility enhancements.

**Key Features**
- Introduces Quack protocol for client-server mode with `CONNECT` statement for remote DB access.
- CLI supports `-serve` and `-connect` for quick Quack server/client setup.
- Asynchronous I/O for Parquet/CSV/native storage improves remote read performance.
- VARIANT type now fully integrated with shredded storage and Parquet support.
- Agent mode in CLI optimizes output for AI agents (compact tables, JSON errors, query cost warnings).
- New PEG-based SQL parser replaces PostgreSQL-derived parser, enabling extensible grammar.
- C API v2 allows extensions to expose file systems and table functions.
- Custom extension repositories can be hosted and signed by organizations.

**SQL Features**
- Triggers support `BEFORE`/`AFTER`, `FOR EACH ROW/STATEMENT`, and transition tables.
- New SQL syntax: `$variable` shorthand, data-modifying CTEs, `NEAREST` joins, nested schemas.
- JSON mutation functions (`json_set`, `json_insert`, etc.) for document modifications.

**Performance & Internals**
- ICU library removed; timezone/calendar/collation now handled natively (faster, ~45kB data).
- Requires C++17 compiler; Clang now default for release builds.
- Deprecations: single-arrow lambda syntax, amalgamation builds, macOS x86_64 (phased out).

**Migration Notes**
- Storage format backward-compatible (2.0 can read older DBs, but not vice versa).
- Breaking changes include storage format, lambda syntax, and compiler requirements.
- Recommended to test in shadow systems before production upgrade.

## Links

- [DuckDB 2.0.0 Release Page on GitHub](https://github.com/duckdb/duckdb/releases/tag/v2.0.0) : Official release page for DuckDB 2.0.0 LTS 'Cinnamon Teal' on GitHub, containing detailed release notes, changelog, and download links for the new version.
- [DuckLake 1.1 Release Notes](https://ducklake.select/2026/10/21/ducklake-11/) : Release notes for DuckLake 1.1, a new specification and reference implementation for DuckDB, highlighting updates and features introduced in this version.
- [DuckDB Community Extensions](https://duckdb.org/community_extensions/) : Documentation and resources for DuckDB's community extensions, including how to install, host, and manage third-party extensions.
- [DuckDB Contribution Guidelines](https://github.com/duckdb/duckdb/blob/main/CONTRIBUTING.md) : Guidelines for contributing to the DuckDB project, including how to report issues, submit pull requests, and engage with the community.
- [DuckDB Status Page](https://status.duckdb.org/) : Status page for DuckDB services, providing real-time updates on system availability, incidents, and maintenance windows.


## Topics

![[topics/Library/DuckDB]]

![[topics/Tool/DuckLake]]

![[topics/Concept/Variant Data Type]]

![[topics/Platform/Quack protocol]]

![[topics/Concept/Asynchronous I O]]

![[topics/Concept/Agent mode]]

![[topics/Concept/SQL triggers]]

![[topics/Concept/Extensible SQL parser]]

![[topics/Library/Iceberg extension]]

![[topics/Concept/SQL dialect additions]]