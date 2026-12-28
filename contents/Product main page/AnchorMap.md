---
already_read: true
date: '2026-12-28'
link: https://jacobgil.github.io/anchormap/
read_priority: 0
relevance: 5
source: Linkedin
tags:
- Dimensionality_reduction
type: Content
upload_date: '2026-12-28'
---

https://jacobgil.github.io/anchormap/

## Summary

AnchorMap is a state-of-the-art dimensionality reduction method that outperforms 14 others across 180 datasets by better preserving both local neighborhoods and global layout.

**Performance & Benchmarking**
- Ranks first among 15 methods on 178/180 public datasets at default settings.
- Leads in global structure preservation (distance correlation, DEMaP, class-centre order).
- Second only to t-SNE in local structure (LCMC, 10-NN recall, trustworthiness, continuity).
- Mean scores higher than competitors even where some methods win on specific metrics (e.g., NCVis+ on 98/178 for distance correlation).

**Key Features**
- Preserves local neighborhoods sharply (like t-SNE/UMAP) while maintaining interpretable global layout (like PCA).
- Works for 2-D and 3-D embeddings.
- GPU (PyTorch+CUDA) and CPU (C++/OpenMP) engines with identical results for a given seed/thread count.
- Scales efficiently: 1M points in 14s (GPU) or 152s (CPU, 4 threads).

**Technical Approach**
- Combines t-SNE’s local objective with anchor-based global constraints (LMC/MiCS).
- Uses fused Triton kernels (GPU) or OpenMP (CPU) for speed.
- Five-step pipeline: micro-centre initialization, neighbor attraction, anchor ramp-in, joint optimization, and refinement.

**Installation & Usage**
- `pip install anchormap` (CPU) or `pip install "anchormap[gpu]"` (GPU).
- Basic API: `Y = AnchorMap().fit_transform(X)` for 2-D, `n_components=3` for 3-D.
- Presets available (e.g., `preset='global'` for stronger global structure).

**Ablations & Trade-offs**
- Anchors are critical: removing them drops global rank from 2.2 to 8.5 in distance correlation.
- Ramp-in prevents cluster tearing; random starts degrade continuity.
- Global weight tuning trades local vs. global performance (preset `'global'` emphasizes global).

**Benchmark Details**
- Metrics: LCMC, trustworthiness, continuity, 10-NN recall (local); distance correlation, DEMaP, class-centre order (global).
- Competitors include t-SNE, UMAP, PaCMAP, TriMap, PHATE, DREAMS, NCVis+, MERIDIAN, cuML, TorchDR, PCA.
- Reproducible: code and commands for all scores/timings provided in [GitHub repo](github.com/jacobgil/anchormap).

## Links

- [MERIDIAN GitHub Repository](https://github.com/openevidence/meridian) : GitHub repository for MERIDIAN, a dimensionality reduction method mentioned in the benchmark as a competitor to AnchorMap. It is a multi-scale particle-mesh manifold embedding tool.
- [TorchDR GitHub Repository](https://github.com/TorchDR/TorchDR) : GitHub repository for TorchDR, a library for dimensionality reduction that includes implementations of various methods, including those compared in the AnchorMap benchmark.
- [NCVis+ GitHub Repository](https://github.com/SeanPedersen/ncvis-plus) : GitHub repository for NCVis+, a noise contrastive approach for scalable visualization, which is one of the methods benchmarked against AnchorMap.
- [AnchorMap GitHub Repository](https://github.com/jacobgil/anchormap) : GitHub repository for AnchorMap, the primary tool discussed in the content. It includes the source code, installation instructions, and additional resources for the method.


## Topics

![[topics/Library/AnchorMap]]

![[topics/Model/PaCMAP]]

![[topics/Model/PHATE]]

![[topics/Model/TriMap]]

![[topics/Model/MERIDIAN]]

![[topics/Concept/Local and Global Structure Preservation]]

![[topics/Concept/Dimensionality Reduction]]

![[topics/Concept/t SNE]]

![[topics/Concept/UMAP]]