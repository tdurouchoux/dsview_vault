---
date: '2026-12-16'
type: Library
---

BatchTopK SAE is a sparse autoencoder (SAE) architecture used for decomposing language model activations into interpretable features. It is trained on the residual stream of Qwen3.6-27B and is used to evaluate the performance of MAEMs in activating SAE features. The SAE is trained with a BatchTopK objective, which selects the top-k activations for each feature.