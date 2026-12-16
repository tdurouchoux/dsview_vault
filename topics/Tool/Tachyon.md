---
date: '2026-11-30'
type: Tool
---

A new sampling-based profiler introduced in Python 3.15, designed to profile running jobs without restarting them. Unlike traditional profilers like `cProfile`, which time every function call, Tachyon samples the running process at regular intervals (e.g., every millisecond) to estimate time spent in each function. This approach minimizes overhead and provides a flame graph for visualizing performance bottlenecks. Tachyon can also attach to already-running processes, making it suitable for long-running jobs.