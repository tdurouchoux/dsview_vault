---
date: '2026-11-30'
type: Concept
---

A feature introduced in Python 3.15 (via PEP 810) that allows modules to be imported lazily, meaning they are only loaded when first used rather than at the time the import statement is executed. This can significantly reduce startup time for scripts that import heavy libraries (e.g., pandas, scikit-learn) but do not use them immediately. Lazy imports are enabled using the `lazy` keyword (e.g., `lazy import pandas as pd`).