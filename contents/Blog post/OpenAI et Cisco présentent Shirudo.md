---
already_read: true
date: '2026-12-27'
link: https://openai.com/fr-FR/index/introducing-shirudo/
read_priority: 0
relevance: 3
source: Alpha Signal
tags:
- DevOps
- Data_Quality
type: Content
upload_date: '2026-12-27'
---

https://openai.com/fr-FR/index/introducing-shirudo/

## Summary

OpenAI and Cisco introduce Shirudo, an open-source runtime environment that enables live patching of Linux systems without requiring restarts or waiting for official fixes.

**Core concept**
- Shirudo ("shield" in Japanese) lets teams test and deploy temporary *shields* (eBPF-based protections) that block exploit paths while allowing legitimate traffic.
- Targets the gap between vulnerability disclosure and patch deployment, which can span days or weeks.

**Technical approach**
- Uses **eBPF** to inject lightweight, kernel-level programs that monitor and filter suspicious system calls in real time.
- Shields are **cryptographically signed** and verified before loading; Linux’s eBPF verifier enforces safety.
- **TPM-backed logging** provides a tamper-proof audit trail of shield load/unload events.

**Key capabilities**
- Hot-patching: shields attach to running processes (e.g., Elasticsearch) without downtime.
- Machine-speed defense: AI (e.g., Codex) can auto-generate and validate shields against known exploits (demonstrated with Java4Shell).
- Trusted deployment: operators must explicitly approve shields before activation.

**Validation example**
- A Codex-generated shield added input validation to Java’s Base64 decoder and blocked a live Java4Shell exploit against Elasticsearch while keeping the service online.

**Open collaboration**
- Source code (BSD-2-Clause for runtime, BSD/GPL dual-license for BPF programs) and docs are on GitHub.
- Community contributions welcomed for shields, runtime improvements, and Linux/eBPF enhancements.
- Quick-start VM guide, self-paced workshop (Isovalent), and a technical deep-dive webinar (Dec 15) available.

**Long-term vision**
- Infrastructure that adapts to emerging threats: minimal permissions, automated policy generation, and hardware-backed attestation.
- Goal: rapid identification of affected systems, validation of protections, and deployment of non-disruptive shields at scale.

## Links

- [Shirudo Technical Documentation](https://docs.shirudo.dev/index.html) : Comprehensive documentation for Shirudo, including setup, configuration, and usage guidelines for the open-source runtime environment designed to protect Linux systems in real-time.
- [Shirudo Quickstart Guide](https://docs.shirudo.dev/start/quickstart.html) : A step-by-step guide to quickly deploy and test Shirudo protections on a virtual machine, including signing, loading, and verifying test shields.
- [Shirudo GitHub Repository](https://github.com/shirudo-dev/shirudo) : The official GitHub repository for Shirudo, where developers can access the source code, contribute to the project, and explore the open-source implementation of the runtime environment.
- [Shirudo Contribution and Support Guide](https://docs.shirudo.dev/contribute/support.html) : Guidelines for contributing to Shirudo, including how to report issues, submit pull requests, and engage with the community for support and collaboration.
- [Isovalent Lab: Shirudo Getting Started](https://labs.isovalent.com/#/lab/shirudo-getting-started) : An interactive lab environment provided by Isovalent to help users get hands-on experience with Shirudo, including deploying and testing shields on target hosts.


## Topics

![[topics/Tool/eBPF]]

![[topics/Tool/Shirudo]]

![[topics/Concept/Trusted Platform Module TPM]]

![[topics/Tool/Codex]]