---
already_read: true
date: '2026-12-23'
link: https://github.com/anthropics/rattle/tree/main
read_priority: 0
relevance: 5
source: Fireship
tags:
- Development_tool
type: Content
upload_date: '2026-12-23'
---

https://github.com/anthropics/rattle/tree/main

## Summary

Rattle is a Rust-like, dependently-typed language for writing high-performance, formally verified programs with strong correctness guarantees.

**Core goals**
- End-to-end verification from source to executable bytes on x86 Linux
- Memory safety by default, scaling to functional correctness proofs
- 10× faster debug builds than Rust, <100 ms incremental builds
- Self-hosted, verified O3 backend competitive with LLVM O3

**Key artifacts**
- `rattle/`: compiler, program logic, stdlib, examples
- `antt/`: dependent type theory and proof assistant for contracts/proofs
- `x86-model/`: formal x86/Linux model in Lean and AnTT

**Technical highlights**
- Functions annotated with `requires`/`ensures` contracts in AnTT
- Fully defined MIR semantics; contracts lifted to proof obligations
- Backend proves semantic preservation down to x86/Linux model
- Frontend (Rattle→MIR) currently trusted; compiler bootstrapped from AnTT

**Demos**
- Verified compiler (expr→x86), zlib (1.5× faster than libdeflate), ray tracer (physics→SIMD/threads)
- AnTT: 230k+ Mathlib theorems, GRH proof (1.4 GB proof terms)
- x86 model: boots Linux to shell, runs GCC/Python/Doom/Lean, verified expr compiler

**Security/limitations**
- Not audited; known holes; trusted base includes AnTT, Rust toolchain, x86/Linux model
- Assumes bug-free processor/kernel, no debugger, no `/proc` writes
- No protection against hostile build files/forged caches
- Proofs end at model; no guarantees for programs built without proofs

**Open challenges**
- Unifying effect systems for syscalls/panics/termination
- Contract legibility, incremental adoption, scaling to distributed systems
- Proving abort-freedom, liveness, constant-time, FFI, kernel support
- Multi-target verification, toolchain/package management

## Links

- [Rattle Language Guide](https://github.com/anthropics/rattle/tree/main/rattle/docs/GUIDE.md) : A guide to writing Rattle programs, including compiler building instructions and foundational concepts for the Rattle language.
- [AnTT Primer](https://github.com/anthropics/rattle/tree/main/antt/docs/primer.md) : An introduction to AnTT, the dependent type theory and proof assistant used for writing contracts and proofs in Rattle.
- [Verified Compiler Example](https://github.com/anthropics/rattle/tree/main/rattle/examples/exprc/README.md) : A demonstration of a verified compiler from a small expression language to x86 executables, showcasing Rattle's correctness guarantees.
- [Verified zlib Implementation](https://github.com/anthropics/rattle/tree/main/rattle/examples/zlib/README.md) : A verified zlib decompression library that outperforms unverified alternatives, demonstrating Rattle's performance and correctness in real-world applications.
- [Formal x86 Processor Model](https://github.com/anthropics/rattle/tree/main/x86-model/README.md) : A formal model of x86 processors and Linux processes, including executable specifications and benchmarks for real-world applications.


## Topics

![[topics/Tool/Rattle]]

![[topics/Tool/AnTT]]

![[topics/Model/x86 processor model]]

![[topics/Concept/Dependent type theory]]

![[topics/Tool/Rust]]

![[topics/Tool/Bazel]]

![[topics/Library/Lean]]