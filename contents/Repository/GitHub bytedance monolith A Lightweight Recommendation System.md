---
already_read: true
date: '2024-12-27'
link: https://github.com/bytedance/monolith
read_priority: 1
relevance: 0
source: Alpha Signal
tags:
- Deep_Learning
type: Content
upload_date: '2024-12-27'
---

https://github.com/bytedance/monolith

## Summary

Monolith is a deep learning framework for large-scale recommendation systems, built on TensorFlow. It introduces two key features:

1. **Collisionless Embedding Tables**: Ensures unique representations for different ID features.
2. **Real-Time Training**: Captures the latest trends and helps users discover new interests rapidly.

The framework supports both batch and real-time training and serving. It is primarily developed in Python and C++, with some Starlark, Go, Shell, Dockerfile, and Makefile components. The project includes a demo and tutorials for distributed async training and using the MonolithModel API. The source code can be compiled on Linux using Bazel 3.1.0, and a Python environment with specific dependencies is required for building and running the framework.

## Links

- [Monolith Framework Documentation](https://arxiv.org/abs/2209.07663) : This link points to the arXiv page for the Monolith framework, providing detailed documentation and technical specifications about the lightweight recommendation system.
- [Monolith Discussion Group](https://discord.gg/QYTDeKxGMX) : This link points to the Discord server for the Monolith project, where users can join to discuss, ask questions, and collaborate with the community.


## Topics

![[topics/Tool/Monolith]]