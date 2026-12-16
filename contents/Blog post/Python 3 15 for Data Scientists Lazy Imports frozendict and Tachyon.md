---
already_read: true
date: '2026-11-30'
link: https://codecut.ai/python-3-15-features-data-scientists/
read_priority: 0
relevance: 3
source: Data Elixir
tags:
- Python
type: Content
upload_date: '2026-11-30'
---

https://codecut.ai/python-3-15-features-data-scientists/

## Summary

Python 3.15 introduces key features for Data Scientists, including lazy imports, immutable dictionaries, and an improved profiler.

**Performance & Imports**
- `lazy import` delays module loading until first use, speeding up script startup (20x faster in tests where the module is unused).
- Example: `lazy import pandas as pd` loads pandas only when `pd` is first called.

**Data Structures**
- `frozendict` (PEP 814) is a built-in immutable dictionary that prevents accidental modifications.
- Attempting to modify a `frozendict` raises a `TypeError`.
- Updates require explicit creation of a new dict (e.g., `new_dict = old_dict | {"key": value}`).

**Syntax Improvements**
- Unpacking in comprehensions (PEP 798) allows flattening lists or merging dicts in one line:
  - Lists: `[*group for group in column_groups]` flattens nested lists.
  - Dicts: `{**layer for layer in layers}` merges dicts, with later keys overriding earlier ones.

**Profiling**
- Tachyon is a new low-overhead profiler (4% slowdown vs. cProfile’s 3.4x).
- Samples running processes without restarting (`python -m profiling.sampling attach -d 5 <PID>`).
- Generates flame graphs to visualize bottlenecks (e.g., `add_tip_rate` taking 78.5% of runtime).

**Error Messages**
- Suggests corrections for missing attributes (e.g., `Did you mean '.data.shape'?`).
- Hints for common mistakes (e.g., `.push()` on lists suggests `.append()`).

**Other Improvements**
- UTF-8 is now the default encoding for `open()`, ensuring cross-platform consistency.
- Tab completion for imports in interactive shells now suggests module contents.

## Links

- [PEP 810 – Lazy Imports](https://peps.python.org/pep-0810/) : PEP 810 introduces the `lazy` keyword for imports in Python 3.15, allowing modules to be loaded only when first used, which can significantly improve startup performance for data science scripts.
- [PEP 814 – frozendict: Immutable Dictionaries](https://peps.python.org/pep-0814/) : PEP 814 proposes a built-in `frozendict` type in Python 3.15, providing immutable dictionaries to prevent accidental modifications in data pipelines.
- [PEP 798 – Unpacking in Comprehensions](https://peps.python.org/pep-0798/) : PEP 798 allows unpacking operators (`*`, `**`) inside comprehensions in Python 3.15, enabling cleaner flattening and merging of collections like lists, sets, and dictionaries.
- [PEP 686 – UTF-8 as Default Encoding](https://peps.python.org/pep-0686/) : PEP 686 makes UTF-8 the default encoding for Python 3.15, reducing cross-platform issues with file reading and ensuring consistent behavior across different operating systems.
- [Python 3.15 What’s New Documentation](https://docs.python.org/3.15/whatsnew/3.15.html) : Official Python 3.15 release notes detailing all new features, improvements, and changes, including those relevant to data scientists.


## Topics

![[topics/Library/frozendict]]

![[topics/Tool/Tachyon]]

![[topics/Concept/Lazy Imports]]

![[topics/Concept/PEP 810]]

![[topics/Concept/PEP 814]]

![[topics/Concept/PEP 686]]

![[topics/Concept/flame graph]]

![[topics/Dataset/NYC Yellow Taxi Trip Records]]