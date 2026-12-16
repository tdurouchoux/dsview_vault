---
already_read: false
date: '2026-12-16'
link: https://arxiv.org/pdf/2611.08465
read_priority: 3
relevance: 0
source: Alpha Signal
tags:
- Large_Language_Model
type: Content
upload_date: '2026-12-16'
---

https://arxiv.org/pdf/2611.08465

## Summary

MAEMs introduce a reinforcement learning-based approach to generate text that maximally activates given residual stream directions in language models, offering a verifiable and scalable alternative to corpus search or natural-language autoencoders (NLAs) for interpretability tasks.

**Key Contributions and Results**
- **MAEM Development**: Trained language models (metamodels) that generate text exemplars strongly activating residual stream directions from a subject model, using a label-free RL objective to maximize cosine similarity.
- **Performance**: Outperforms corpus search (10M tokens) on held-out activations, languages/domains, and SAE features, achieving 89% activation of held-out SAE features.
- **Applications**: Successfully interprets steering vectors, recovers LoRA backdoor payloads, verbalizes model workspace content, and generates SAE feature descriptions.
- **Verification**: MAEM exemplars can be verified via forward pass on the subject model, ensuring grounded and robust interpretability.

**Method**
- **Objective**: Maximize cosine similarity between target direction and activations of generated text.
- **Training**: Supervised fine-tuning (SFT) followed by RL, using diverse residual stream directions (corpus activations, SAE features).
- **Architecture**: Injects direction vectors into the MAEM, which generates text optimized for alignment with the target direction.

**Evaluation**
- **Held-out Activations**: MAEM best-of-8 outperforms corpus search, GCG, EPO, and untrained baselines in cosine similarity.
- **Generalization**: Performs well across 21 unseen languages/domains, including non-English and code/math, despite training only on English data.
- **Steering Vectors**: Matches NLA performance in identifying concepts, surpassing J-lens and corpus search.
- **Backdoor Detection**: Recovers payloads from rank-1 LoRA backdoors more effectively than corpus search.
- **Workspace Verbalization**: Competitive with NLA in naming workspace content, outperforming J-lens and Patchscopes.
- **SAE Features**: Activates 89% of held-out SAE features, with 30% exceeding corpus peak activation.

**Limitations**
- **Failure Cases**: ~11% of SAE features remain unactivated; failures concentrate among rare or positional features (e.g., lists, tables).
- **Diversity**: MAEM samples exhibit lower diversity (Vendi score: 2.2) compared to corpus search (2.9) and NLA (2.0), impacting feature description recall.
- **Coherence**: MAEM outputs are coherent and often more probable than source passages, though less fluent than NLA descriptions.

**Advantages Over Baselines**
- **Scalability**: Trains on diverse, unlabeled directions without human/LLM-written data.
- **Verifiability**: Exemplars can be validated via forward pass, reducing subjectivity in interpretability.
- **Transferability**: Single checkpoint generalizes across multiple direction types (natural activations, SAE features, steering vectors).

**Future Work**
- Addressing feature rarity and positional dependencies to improve activation coverage.
- Enhancing sample diversity to improve recall in automated interpretability tasks.
- Exploring cross-architecture transferability and integration with other metamodels.

## Links



## Topics

![[topics/Model/MAEM]]

![[topics/Model/Qwen3]]

![[topics/Library/BatchTopK SAE]]

![[topics/Dataset/Ultra FineWeb]]

![[topics/Concept/Activation Inversion]]

![[topics/Concept/Steering Vectors]]

![[topics/Concept/LoRA Backdoors]]

![[topics/Concept/Sparse Autoencoders]]

![[topics/Concept/Model Workspace]]

![[topics/Platform/Hugging Face]]