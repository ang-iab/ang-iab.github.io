---
layout: page
title: research
permalink: /research/
nav: true
nav_order: 1
description: Multimodal foundation models, vision-language model reliability, failure discovery, and targeted model repair.
---

## Research experience

### Physical Superintelligence Lab, University of Southern California

Undergraduate Researcher · June 2025–Present

I conduct research on multimodal foundation models, focusing on vision-language model reliability, reinforcement learning-based failure discovery, and visual reward modeling for robotic learning. Related work includes [Large Reward Models](https://arxiv.org/abs/2603.16065) and [FuzzingRL](https://arxiv.org/abs/2603.06600).

## Selected research project

### Failure-Driven Repair of Vision-Language Models

Independent Research · First-Author Research · June–November 2026

I independently conceived and implemented a verified failure-driven repair pipeline for Qwen3-VL-8B-Instruct using minimal-pair mining, LLM-based verification, fact-grounded corrective targets, and LoRA fine-tuning with replay. This work investigates whether high repair accuracy reflects genuine improvement in visual reasoning or conceals new shortcuts and regressions.

Key findings from the arXiv manuscript include:

- Pair accuracy improved from 10.0% to 82.8% across five training seeds on 1,500 image-disjoint, failure-mined validation pairs, with 82.9% accuracy on a separate held-out test set.
- Overall accuracy improved from 87.4% to 92.4% on independently labeled pairs not selected for model failure, with spatial relation accuracy rising from 66.7% to 96.8%.
- Language shortcuts and regressions in negation and two-image reasoning were identified that repair accuracy alone failed to reveal. Targeted multi-image replay was evaluated as a mitigation strategy.

**Workshop paper:** _When Repair Accuracy Misleads: Spatial Gains and Hidden Costs in a VLM_ — AAAI 2027 Workshop on Geometric and Spatial Reasoning in Vision-Language Models (GSR-VLM).

**arXiv version:** [_When Repair Accuracy Misleads: Training a VLM on Its Own Failures_](https://arxiv.org/abs/2611.32982).

## Earlier research experience

### Laboratory of Microfabrication, Institute of Physics, Chinese Academy of Sciences

Research Assistant · May–August 2023

I assisted with microelectronic substrate fabrication for terahertz communication devices using lift-off processes. I operated cleanroom equipment including mask aligners, ICPCVD systems, and electron-beam evaporation tools.

For a complete list of papers, visit my [publications page]({{ '/publications/' | relative_url }}).
