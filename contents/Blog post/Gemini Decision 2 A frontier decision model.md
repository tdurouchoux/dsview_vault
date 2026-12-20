---
already_read: false
date: '2026-12-20'
link: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/
read_priority: 5
relevance: 0
source: The Batch
tags:
- Large_Language_Model
type: Content
upload_date: '2026-12-20'
---

https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/

## Summary

Gemini Decision 2 is a new frontier decision model by Google DeepMind that offers faster speeds, higher accuracy, and native multimodal support at the same cost as its predecessor.

**Performance & Benchmarks**
- Frontier on the Artificial Analysis Decision Index with a score of 79 (up 13 points).
- End-to-end API latency reduced to 120-170 ms.
- Largest gains in multi-step reasoning, 256K long-context evaluation, rubric scoring, multilingual understanding, and native multimodal tasks.

**Key Features**
- Directly returns probability scores for input (text, images, audio, video, PDFs) in one step.
- Supports yes/no, multiple-choice, and rubric-scoring questions in parallel.
- No output-token fees; $0.10 per 1M input tokens.

**Practical Improvements**
- Long-context document evaluation (up to 256K tokens).
- Stronger visual grounding for image/video judgment.
- Higher scores on benchmarks like AA-Omniscience-Decision and MMLU-Pro.
- Better tool-use judgment for agentic routing and in-context ranking.

**Use Cases**
- YouTube: Evaluates content quality signals for recommendations.
- Google Shopping: Selects better offers by scoring reliability and pricing.
- Early adopters: Sort documents, review audio calls, and grade visual checks.

**Availability**
- Accessible via Google AI Studio, Gemini for business, and third-party frameworks (OpenRouter, LangChain, etc.).
- No-cost tier in Google AI Studio for prototyping.

## Links

- [Gemini Decisions API Documentation](https://docs.cloud.google.com/gemini/platform/models/capabilities/decisions) : Official documentation for the Gemini Decisions API, detailing its capabilities, usage, and integration for decision-making tasks with multimodal inputs.
- [Gemini Decisions API Playground](https://aistudio.google.com/apps/bundled/gemini-decisions-api-playground?fullscreenApplet=true) : Interactive playground to test and experiment with the Gemini Decisions API, allowing users to evaluate multimodal inputs and questions in real-time.
- [Gemini Decisions API Guides](https://aistudio.google.com/docs/decisions-api) : Comprehensive guides for the Gemini Decisions API, including setup, migration, calibration, and best practices for developers.
- [Google AI Studio API Keys](https://aistudio.google.com/api-keys) : Page for generating and managing API keys required to access Google AI Studio and its services, including the Gemini Decisions API.
- [LangChain Google Integrations](https://docs.langchain.com/oss/python/integrations/providers/google) : Documentation for integrating Google's AI models, including Gemini Decision 2, with LangChain for building advanced AI workflows.


## Topics

![[topics/Model/Gemini]]

![[topics/Platform/Gemini for business]]

![[topics/Library/google genai]]

![[topics/Dataset/Artificial Analysis Decision Index]]

![[topics/Dataset/AA Omniscience Decision]]

![[topics/Dataset/MMLU Pro]]

![[topics/Platform/Google AI Studio]]

![[topics/Concept/Decision models]]