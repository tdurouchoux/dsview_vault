---
already_read: true
date: '2026-12-22'
link: https://the-decoder.com/runways-open-source-praxis-1-turns-video-ai-into-a-robot-controller/
read_priority: 0
relevance: 4
source: The Batch
tags:
- Computer_Vision
type: Content
upload_date: '2026-12-22'
---

https://the-decoder.com/runways-open-source-praxis-1-turns-video-ai-into-a-robot-controller/

## Summary

Runway released Praxis-1, an open-source video AI model repurposed for robot control, demonstrating strong performance in simulations and real-world tasks.

**Model Overview**
- Praxis-1 is open-source (weights + code) under Apache 2.0 license.
- Processes camera images, text instructions, and robot position data to predict movements.
- Built on a video model pretrained on general footage, then fine-tuned with human action and robot data.

**Performance & Benchmarks**
- Top World Action Model on Nvidia’s RoboLab-120 (46.2% success rate vs. FLUX 3 Action’s 42.9%).
- 88/100 task successes on a Franka robot arm (vs. FLUX 3 Action’s 80/100).
- 80% success rate on unseen robot (Google’s RT-1 platform) after 95 hours of fine-tuning (vs. RT-1’s 52.4%).

**Technical Details**
- Base model requires 80GB GPU memory; compressed version targets 32GB (RTX 5090).
- Fine-tuning data: 277h (Franka), 1.4k–2.6k hours (dual-arm robot).
- Pre-adapted versions for select robots available.

**Limitations**
- Struggles with similar-looking objects and vague instructions.
- Cannot autonomously plan complex multi-step tasks.
- Requires additional training for new robot systems.

## Links

- [Runway's Praxis-1 Research Report](https://runway.com/research/praxis-1-video-pretraining-to-robot-control) : Official research report by Runway detailing the Praxis-1 model, its architecture, training methodology, performance benchmarks, and limitations. This is the primary source for technical insights into the model.
- [Runway's Praxis-1 GitHub Repository](https://github.com/runwayml/praxis-1-oss) : Open-source repository for Praxis-1, containing the model's source code, pre-adapted versions for different robots, and implementation details under the Apache 2.0 license.
- [Runway's Praxis-1 Collection on Hugging Face](https://huggingface.co/collections/runwayml/praxis-1) : Hugging Face collection hosting the Praxis-1 model weights, including base and fine-tuned versions for various robot systems. This is the primary hub for downloading the model.
- [Nvidia's RoboLab-120 Leaderboard](https://research.nvidia.com/labs/srl/projects/robolab/leaderboard.html?family=all) : Benchmark leaderboard where Praxis-1's performance (46.2% success rate) is compared against other robot models in simulated tasks like sorting, grasping, and stacking objects.
- [Runway's Official News on Praxis-1 Release](https://runway.com/news/company-news/praxis-1-is-now-available) : Official announcement by Runway about the public release of Praxis-1, including details on licensing (Apache 2.0), commercial use, and initial testing results.


## Topics

![[topics/Model/Praxis 1]]

![[topics/Model/FLUX 3 Action]]

![[topics/Dataset/DROID]]

![[topics/Concept/World Models]]

![[topics/Dataset/RoboLab 120]]

![[topics/Platform/Hugging Face]]

![[topics/Tool/GitHub]]