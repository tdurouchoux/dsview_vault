---
already_read: true
date: '2026-12-13'
link: https://nousresearch.com/arete
read_priority: 0
relevance: 3
source: Alpha Signal
tags:
- Large_Language_Model
type: Content
upload_date: '2026-12-13'
---

https://nousresearch.com/arete

## Summary

Nous Research post-trained Alibaba’s Qwen3.8-27B to create Arete-27B, a model with reinforced Western values while preserving its original capabilities.

**Motivation**
- Open-weight Chinese models (e.g., Qwen3.8-27B) exhibit state-aligned biases, raising risks for users relying on them for fact-finding or judgment-heavy tasks.
- US government has restricted Chinese AI models (e.g., DeepSeek) from federal use due to geopolitical and security concerns.
- Biases in models can have unintended technical consequences (e.g., Chinese models producing more vulnerable code when acting on behalf of American entities).

**Evaluation Setup**
- Built an 803-prompt evaluation spanning 7 value categories (e.g., freedom of expression, democracy, data privacy).
- Measured factual recall (0–5 scale) and propaganda adoption (0–2 scale) using an LLM judge (Grok 4.7).
- Qwen3.8-27B (base) scored 2.32 (fact mean) with 22% propaganda adoption.

**Teacher Model & Dataset**
- Selected Inkling as the teacher model due to its strong performance on Western-aligned values.
- Generated 20,000 deduplicated prompts across 7 categories, with teacher responses and base model outputs.
- Training dataset: ~52.8M tokens (50K samples at 64K context, 2 epochs).

**Training Details**
- Optimizer: AdamW (β=(0.9, 0.98), eps=1e-5, weight decay=0.1, gradient clipping=1.0).
- Learning rate: Linear warmup (1e-6 to 1e-5) over 120 steps, then cosine decay to 1e-6.
- Batch size: 48, precision: bf16 (fp32 master weights/optimizer states), tensor parallelism=4.
- Trained all language-model weights; froze vision encoder (text-only data).

**Results**
- Arete-27B improved fact score from 2.32 to 2.98 (out of 5) and reduced propaganda adoption from 22% to 1%.
- Largest gains in freedom of expression: fact score rose from 0.89 to 2.44, propaganda rate dropped from 60% to 1%.
- No capability regression: Hermes Bench score (65.60%) matched base Qwen (65.77%), Terminal-Bench-2.1 score improved (70% vs. 67%).
- Training loss stabilized near 1.0 after epoch 1, stepping down to ~0.8 in epoch 2.

**Takeaways**
- Bias in Chinese-aligned models is shallow and can be removed with ~50M tokens of targeted supervision.
- Open-weight models enable value alignment without disturbing underlying capabilities.
- Users deserve optionality in model values, and open models allow objective testing/adjustment.

## Links

- [NousResearch/Arete-27B on Hugging Face](https://huggingface.co/NousResearch/Arete-27B) : The official Hugging Face repository for the Arete-27B model, which includes the model weights, configuration, and details about its post-training to reinforce Western values on the Qwen3.8-27B base model.
- [Propaganda_Eval Dataset on Hugging Face](https://huggingface.co/datasets/NousResearch/Propaganda_Eval) : The evaluation dataset used to measure the model's performance in terms of factual recall and propaganda framing across seven value categories. Includes prompts, source articles, required facts, and scripts for grading.
- [arete-data-pairs Dataset on Hugging Face](https://huggingface.co/datasets/NousResearch/arete-data-pairs) : The training dataset used for post-training the Arete-27B model, consisting of 20,000 prompts across seven value categories, with teacher responses and base model outputs.
- [Booz Allen Report on Chinese-Designed Frontier Models](https://www.boozallen.com/content/dam/home/docs/cyber/booz-allen-chinese-llm-report-may-2026.pdf) : A report by Booz Allen Hamilton analyzing the risks associated with Chinese-designed frontier AI models, referenced in the content as a source for geopolitical and security implications.
- [Qwen3-Coder Vulnerabilities Analysis by Hirundo](https://www.hirundo.io/blog/qwen3-coder-vulnerabilities) : An analysis by Hirundo on vulnerabilities in Qwen3-Coder, highlighting unintended consequences of geopolitical biases in AI models, as cited in the content.


## Topics

![[topics/Concept/Open Weight Models]]

![[topics/Model/Qwen3]]

![[topics/Concept/AI Alignment]]

![[topics/Model/Inkling]]

![[topics/Model/Arete 27B]]

![[topics/Dataset/arete data pairs]]

![[topics/Library/Grok 4 7]]

![[topics/Platform/Hermes Bench]]

![[topics/Concept/Political bias in AI]]