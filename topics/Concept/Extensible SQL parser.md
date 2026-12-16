---
date: '2026-12-09'
type: Concept
---

An extensible SQL parser is a parser that allows dynamic modification of its grammar to support new SQL syntax and features. DuckDB 2.0 replaces its PostgreSQL-derived parser with a modern, PEG-based parser that can be extended at runtime. This enables third-party extensions to introduce entirely new SQL syntax, improving flexibility and extensibility for advanced use cases.