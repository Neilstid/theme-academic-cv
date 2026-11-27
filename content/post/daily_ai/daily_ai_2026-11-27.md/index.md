---
title: "Efficiency Unleashed: Qwen3.5-9B Outperforms GPT-120B, Tencent’s DFly2 Boosts Throughput by 81%, and Speculative Decoding Accelerates Tool Calls"
summary: "This article explores three groundbreaking advancements in AI efficiency: Alibaba’s Qwen3.5-9B, a 9B-parameter model that outperforms GPT-120B on GPQA Diamond while fitting in 6GB; Tencent’s DFly2, a speculative decoding method that reuses the target model’s sparse KV cache to achieve up to 81% throughput gains; and new benchmarks showing speculative decoding can speed up tool calls by 1.7x with proper KV caching."
date: 2026-11-27
math: true
authors:
    - admin
tags:
  - Artificial Intelligence
  - Large Language Models
  - Speculative Decoding
  - Efficiency
  - Qwen3.5-9B
  - DFly2
  - KV Cache
  - GPQA Diamond
  - NLP
  - Tencent
  - Alibaba
banner: media/banner_efficiency_unleashed_qwen3_5-9b_outperforms_gpt-120b_tencent_s_dfly2_boosts_throughput_by_81_and_speculative_decoding_accelerates_tool_calls.png
image:
  caption: 'Efficiency Unleashed: Qwen3.5-9B Outperforms GPT-120B, Tencent’s DFly2 Boosts Throughput by 81%, and Speculative Decoding Accelerates Tool Calls'
  filename: 'media/banner_efficiency_unleashed_qwen3_5-9b_outperforms_gpt-120b_tencent_s_dfly2_boosts_throughput_by_81_and_speculative_decoding_accelerates_tool_calls.png'

---

> 🎙️ **Listen to the podcast version of this article:**
> <audio controls src="index.mp3"></audio>



---

> 💡 **TL;DR:** Alibaba’s Qwen3.5-9B, a compact 9B-parameter model, achieves a score of 81.7 on the GPQA Diamond benchmark, surpassing OpenAI’s GPT-120B (71.5) while fitting in just 6GB of memory. Meanwhile, Tencent’s DFly2 open-sources a speculative decoding drafter that reuses the target model’s sparse KV cache, boosting long-context serving throughput by up to 81% without additional memory overhead. Finally, benchmarks reveal speculative decoding can accelerate tool calls by 1.7x—provided a KV cache is in place.

| **Metric / Innovation Area**               | **Insight / Takeaway**                                                                                     |
|-------------------------------------------|-----------------------------------------------------------------------------------------------------------|
| **Qwen3.5-9B Performance**                | 81.7 on GPQA Diamond (vs. GPT-120B’s 71.5), 6GB footprint, 262K context window, Apache 2.0 license.       |
| **DFly2 Throughput Gain**                 | Up to 81% throughput improvement on DeepSeek-V4.1-Flash (64K context), zero extra draft KV memory.       |
| **DFly2 Memory Efficiency**               | Reuses target’s sparse KV cache; no draft cache overhead (vs. 1.76x increase for conventional drafters). |
| **Speculative Decoding for Tool Calls**   | 1.7x speedup for code/JSON/tool calls with KV cache; 6% slowdown without cache.                            |
| **DFly2 Acceptance Rate**                 | 10.0–31.5% higher acceptance on long-context/agentic workloads vs. DSpark.                                |

---

### Efficient Small Models: Qwen3.5-9B Beating Giant GPT-120B on GPQA Diamond

The AI community has long operated under the assumption that bigger models yield better performance—a paradigm Alibaba’s **Qwen3.5-9B** is now challenging. This 9-billion-parameter model, compressed to a mere **6GB** using 4-bit quantization, not only fits comfortably on a MacBook but also **outperforms OpenAI’s GPT-120B** on the **GPQA Diamond** benchmark, a graduate-level reasoning test. With a score of **81.7** (vs. GPT-120B’s 71.5), Qwen3.5-9B demonstrates that **efficiency and performance are not mutually exclusive**.

#### **How Does It Work?**
Qwen3.5-9B leverages **4-bit compressed weights**, reducing its disk footprint to ~6GB while requiring **16GB of RAM** for smooth operation. Its **262,144-token context window** enables handling of exceptionally long inputs, though practical usability depends on available memory. The model supports **multimodal inputs** (text, images, video) and is released under the **Apache 2.0 license**, making it commercially viable. Under the hood, Qwen3.5-9B likely employs **advanced quantization techniques** and **optimized attention mechanisms** to maintain accuracy despite its compact size.

#### **Why It Matters**
For researchers and developers, Qwen3.5-9B is a game-changer. It proves that **smaller models can punch above their weight** in reasoning tasks, reducing the need for massive computational resources. This is particularly significant for **edge deployment**, where memory and power constraints are critical. The model’s compatibility with **OpenAI’s API format** (via `mlx-lm` on Apple Silicon) means existing workflows can integrate it seamlessly.

```python
# Example: Running Qwen3.5-9B with mlx-lm on Apple Silicon
from mlx_lm import load, generate

model, tokenizer = load("Qwen3.5-9B-4bit")
response = generate(model, tokenizer, prompt="Explain quantum computing in simple terms.

Written with [Argos](https://github.com/Neilstid/argos)
