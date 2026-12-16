---
already_read: false
date: '2024-05-29'
link: https://transformer-circuits.pub/2024/scaling-monosemanticity/index.html
read_priority: 1
relevance: 0
source: null
tags:
- Natural_Language_Processing
- Large_Language_Model
- AI_agent
type: Content
upload_date: '2024-05-29'
---

https://transformer-circuits.pub/2024/scaling-monosemanticity/index.html

## Summary

The paper presents a study on scaling monosemanticity to extract interpretable features from Claude 3 Sonnet, a medium-sized production model by Anthropic. The authors demonstrate that sparse autoencoders can produce interpretable features for large models, and these features are highly abstract, multilingual, multimodal, and generalizing between concrete and abstract references. The study also finds a systematic relationship between the frequency of concepts and the dictionary size needed to resolve features for them.

Key results include:
- Sparse autoencoders produce interpretable features for large models.
- Scaling laws can be used to guide the training of sparse autoencoders.
- The resulting features are highly abstract: multilingual, multimodal, and generalizing between concrete and abstract references.
- There appears to be a systematic relationship between the frequency of concepts and the dictionary size needed to resolve features for them.
- Features can be used to steer large models.
- The study observes features related to a broad range of safety concerns, including deception, sycophancy, bias, and dangerous content.

The paper also discusses the potential implications of these findings for the safety of large language models and outlines several open problems and challenges in the field of mechanistic interpretability. The authors caution against inferring too much from the mere existence of safety-relevant features and emphasize the need for further research to understand the implications of these features.

## Links

- [Anthropic Core Views on AI Safety](https://www.anthropic.com/news/core-views-on-ai-safety) : Anthropic's core views on AI safety, providing insights into their approach to ensuring the safety of AI systems.
- [Neel Nanda's Guide to Mechanistic Interpretability](https://www.neelnanda.io/mechanistic-interpretability/getting-started) : A guide to mechanistic interpretability, offering an introduction to the field and its key concepts.


## Topics

![[topics/Concept/Attribution]]

![[topics/Concept/Monosemanticity]]

![[topics/Concept/Feature Steering]]

![[topics/Concept/Sparse Autoencoders]]

![[topics/Concept/Feature Ablation]]

![[topics/Concept/Safety Relevant Features]]

![[topics/Concept/Scaling Laws]]

![[topics/Concept/Feature Survey]]

![[topics/Concept/Concept based Modeling]]

![[topics/Concept/Dictionary Learning]]