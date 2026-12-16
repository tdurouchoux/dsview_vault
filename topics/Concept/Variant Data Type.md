---
date: '2026-04-26'
type: Concept
---

A flexible, binary-encoded format for storing semi-structured data, supporting a wider range of types than JSON (e.g., DATE, TIMESTAMP). It enables efficient querying through techniques like shredding (converting nested fields into primitive types), with optimizations for performance including filter and projection pushdown. The VARIANT type in DuckDB is a first-class SQL data type designed for such data, shredded into a columnar format for storage and query efficiency, with features like automatic schema detection, compression, and fast execution of operations on nested data.