---
date: '2026-12-09'
type: Concept
---

Asynchronous I/O is a system design pattern where input/output operations are performed in the background, allowing the main processing thread to continue executing other tasks. In the context of DuckDB 2.0, asynchronous I/O is used to improve performance for reading Parquet, CSV, and DuckDB's native storage files, particularly when accessing remote object storage like S3. This enables higher parallelism and faster query execution by overlapping I/O operations with query processing.