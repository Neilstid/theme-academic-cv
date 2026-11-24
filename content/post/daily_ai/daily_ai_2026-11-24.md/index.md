---
title: "Z AI’s GLM-5.4: The 750B Loop Transformer Redefining Depth in Reasoning"
summary: "Z AI unveils GLM-5.4, a groundbreaking 750B-parameter Loop Transformer that runs 28 layers twice per forward pass, achieving reasoning depth comparable to 2T-3T parameter models with just ~10% additional compute. This architecture introduces gated progressive updates, hybrid KV caching, and sparse attention reuse to enable efficient, deep reasoning—all while targeting generalized coding, multimodal creativity, and long-context tasks. Early benchmarks on a 30B ablation show double-digit gains in math and science reasoning, with plans for open weights and API access on the horizon."
date: 2026-11-24
math: true
authors:
    - admin
tags:
  - Artificial Intelligence
  - Loop Transformer
  - GLM-5.4
  - Z AI
  - Large Language Models
  - NLP
  - Deep Learning
  - Reasoning Models
  - Multimodal AI
  - Generalized Coding
banner: media/banner_z_ai_s_glm-5_4_the_750b_loop_transformer_redefining_depth_in_reasoning.png
image:
  caption: 'Z AI’s GLM-5.4: The 750B Loop Transformer Redefining Depth in Reasoning'
  filename: 'media/banner_z_ai_s_glm-5_4_the_750b_loop_transformer_redefining_depth_in_reasoning.png'

---

> 🎙️ **Listen to the podcast version of this article:**
> <audio controls src="index.mp3"></audio>



---

> 💡 **TL;DR:** Z AI’s GLM-5.4 is a 750B-parameter Loop Transformer that re-runs 28 layers twice per forward pass, delivering reasoning depth akin to 2T-3T models with minimal compute overhead. Early ablations show +11.3 points on AIME25 and +8.7 on GPQA-Diamond, while innovations like gated updates and hybrid KV caching keep costs in check. API access is live, with open weights planned post-safety validation.

| Metric / Innovation Area | Insight / Takeaway |
|--------------------------|---------------------|
| **Architecture** | Loop Transformer: 28 GLM-5 layers × 2 passes, achieving 2T-3T parameter-level reasoning with 750B scale. |
| **Compute Efficiency** | ~10% additional training compute for the looped variant (30B ablation). |
| **Benchmark Gains** | +11.3 (AIME25), +8.7 (GPQA-Diamond), +7.3 (AA-LCR) in 30B tests; output length reduced by 2–14.9%. |
| **Performance** | 200 tokens/s off-peak, 70–80 tokens/s at peak; fused kernels reduce memory traffic. |
| **KV Cache Optimization** | Hybrid cache: sparse KV reuse + sliding window for second loop, limiting overhead to 1 window. |
| **Access & Pricing** | Available via GLM Coding Plan (Lite: $12.6/mo, Pro: $56/mo, Max: $117.6/mo); API and open weights upcoming. |
| **Multimodal Use Cases** | Generalized Coding: video, games, 3D shaders, CAD, and robotic arm design demos. |
| **Context Window** | Deployed at 1M tokens (unofficial); 128K max output for GLM-5.3. |

---
### The Loop Transformer: A Paradigm Shift in Depth Without Scale

Z AI’s GLM-5.4 doesn’t just push the boundaries of model size—it redefines how depth is achieved. Traditional transformers process each layer once per forward pass, but GLM-5.4 introduces a **Loop Transformer** architecture where a shared group of 28 layers executes *twice*. This isn’t a brute-force scaling play; it’s a surgical enhancement to reasoning depth. By reusing layers, the model effectively simulates a deeper network without the quadratic compute and memory costs of adding new parameters. The result? A 750B-scale model that punches above its weight, matching the reasoning capabilities of models with 2–3 trillion parameters.

The inspiration here echoes a growing trend in AI: **compute-efficient depth**. Think of it like a chess grandmaster revisiting their own moves mid-game to refine strategy—GLM-5.4’s second pass acts as a "re-think

Written with [Argos](https://github.com/Neilstid/argos)
