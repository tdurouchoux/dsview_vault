---
date: '2026-11-30'
type: Library
---

A built-in immutable dictionary implementation in Python 3.15, designed to prevent accidental modifications to configuration dictionaries or other data structures. Unlike regular dictionaries, `frozendict` cannot be altered after creation, ensuring data integrity in pipelines or shared configurations. Changes require explicit creation of a new `frozendict` using the `|` operator.