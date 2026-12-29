---
already_read: true
date: '2026-12-29'
link: https://research.meta.ai/blog/muse-glimmer-1-5
read_priority: 0
relevance: 5
source: HuggingFace
tags:
- Large_Language_Model
type: Content
upload_date: '2026-12-29'
---

https://research.meta.ai/blog/muse-glimmer-1-5

## Summary

Muse Glimmer 1.5 is a 30B-parameter local multimodal model delivering best-in-class agentic and coding performance on consumer GPUs.

**Performance & Capabilities**
- 30B dense multimodal model outperforming 100B+ parameter models in agentic/coding tasks
- Natively supports image/video inputs
- Achieves top scores on benchmarks: 1,547 Elo (AA-Briefcase), 74.1% (DeepSWE), 32.1 (OSWorld)
- Fewer tool calls and shorter reasoning traces for efficiency (34 AA Index at 88.65M tokens)

**Local Deployment**
- Runs on single consumer GPU (Mac/PC) with full precision or quantized (INT4/NVFP4) variants
- 4-bit KV-cache quantization enables 1M token context in 32GB RAM
- muse-inference open-source package for local deployment (PyTorch/ExecuTorch/Helion)
- Supports llama.cpp, ExecuTorch, vLLM, SGLang, TorchTitan
- Throughput: 258 tok/s (RTX 5090 NVFP4) to 55 tok/s (Apple M5 Max) at 128K context

**Hardware Support**
- Quantized checkpoints for Apple Silicon, NVIDIA/AMD/Intel GPUs, CPUs
- NVFP4 for NVIDIA Blackwell+ (RTX 50-series), INT4 for others
- 2.0%/1.3% quality degradation for INT4/NVFP4 vs. full precision

**Availability**
- Apache 2.0 release on dev.meta.ai, Hugging Face
- Includes DFlash-2 drafters for speculative decoding
- Model card with safety evaluations per Meta Superintelligence Scaling Framework

## Links

- [Muse Glimmer 1.5 Model Card on Hugging Face](https://huggingface.co/meta-models/Muse-Glimmer-1-5-30B) : Official Hugging Face repository for Muse Glimmer 1.5, providing full-precision, INT4, and NVFP4 quantized weights, DFlash-2 drafters, and detailed model documentation.
- [Muse Inference GitHub Repository](https://github.com/meta-models/muse-inference) : Open-source inference engine optimized for running Muse Glimmer 1.5 locally, supporting tool calling, multi-sessions, and deployment across various hardware.
- [Muse Glimmer 1.5 Developer Documentation](https://dev.meta.ai/docs/muse-glimmer) : Comprehensive developer documentation for Muse Glimmer 1.5, including setup guides, quantization details, recommended sampling settings, and runtime support.
- [Muse Glimmer 1.5 Download Page](https://dev.meta.ai/platform/models/download/muse-glimmer-1-5) : Official download page for Muse Glimmer 1.5, offering access to the model in full precision and quantized variants for local deployment.
- [Meta AI Research Projects Overview](https://ai.meta.com/research/#projects) : Overview of Meta AI Research projects, including Muse Glimmer and other models, providing context on the broader research initiatives.


## Topics

![[topics/Model/Muse Glimmer 1 5]]

![[topics/Library/muse inference]]

![[topics/Tool/DFlash 2]]

![[topics/Library/TorchTitan]]

![[topics/Concept/Agentic Intelligence]]

![[topics/Platform/Hugging Face]]

![[topics/Library/vLLM]]

![[topics/Tool/SGLang]]

![[topics/Concept/Quantization]]

![[topics/Concept/Speculative Decoding]]