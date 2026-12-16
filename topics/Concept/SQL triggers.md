---
date: '2026-12-09'
type: Concept
---

SQL triggers are database objects that automatically execute a specified set of SQL statements in response to events such as INSERT, UPDATE, or DELETE operations on a table. DuckDB 2.0 introduces support for triggers, including BEFORE/AFTER triggers, FOR EACH ROW/STATEMENT, transition tables, and multiple triggers per event. Triggers are useful for maintaining audit logs, enforcing data integrity, and incrementally updating materialized views.