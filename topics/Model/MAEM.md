---
date: '2026-12-16'
type: Model
---

Maximally-Activating Example Metamodels (MAEMs) are language models fine-tuned to generate text that maximizes activation for a given residual stream direction in a subject model. MAEMs are trained using a reinforcement learning objective that directly maximizes the cosine similarity between the target direction and the activations of the generated text. This approach is label-free, scalable, and verifiable, as the generated text can be independently checked by comparing the subject model's forward pass on the exemplars with the target activation.