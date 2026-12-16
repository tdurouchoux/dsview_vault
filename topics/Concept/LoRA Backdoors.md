---
date: '2026-12-16'
type: Concept
---

LoRA backdoors refer to rank-1 LoRA adapters that contain trojan payloads, which are triggered by specific inputs to produce malicious or unintended outputs. In the paper, MAEMs are used to invert these backdoors by generating text that activates the write and read directions of the LoRA adapters, enabling the recovery of the payloads and triggers.