---
title: "The New Frontier of AI Efficiency: Ant Group’s LingSante-3.1-flash, Qwen3.5-9B’s Benchmark Domination, and StateBench for LLM State Tracking"
summary: "This article explores three groundbreaking developments in AI: Ant Group’s open-weight Mixture-of-Experts (MoE) medical model LingSante-3.1-flash with 560B parameters, Alibaba’s Qwen3.5-9B outpacing GPT-120B on GPQA Diamond while fitting in 6GB, and a StateBench-style deployment log for testing LLM state tracking in production. These innovations highlight the rapid advancements in model efficiency, specialization, and practical deployment strategies."
date: 2026-11-28
math: true
authors:
    - admin
tags:
  - Artificial Intelligence
  - Mixture-of-Experts
  - Medical AI
  - LingSante-3.1-flash
  - Qwen3.5-9B
  - GPQA Diamond
  - LLM State Tracking
  - StateBench
  - Open-Source AI
  - Model Efficiency
  - Ant Group
  - Alibaba
  - Hugging Face
  - NLP
  - Computer Vision
banner: media/banner_the_new_frontier_of_ai_efficiency_ant_group_s_lingsante-3_1-flash_qwen3_5-9b_s_benchmark_domination_and_statebench_for_llm_state_tracking.png
image:
  caption: 'The New Frontier of AI Efficiency: Ant Group’s LingSante-3.1-flash, Qwen3.5-9B’s Benchmark Domination, and StateBench for LLM State Tracking'
  filename: 'media/banner_the_new_frontier_of_ai_efficiency_ant_group_s_lingsante-3_1-flash_qwen3_5-9b_s_benchmark_domination_and_statebench_for_llm_state_tracking.png'

---

> 🎙️ **Listen to the podcast version of this article:**
> <audio controls src="index.mp3"></audio>



---

> 💡 **TL;DR:** Ant Group’s LingSante-3.1-flash, a 560B-parameter open-weight MoE medical model, leads open-source models on InclusionMed with a 1M-token context. Alibaba’s Qwen3.5-9B, a 9B-parameter powerhouse, outperforms GPT-120B on GPQA Diamond while running in just 6GB of RAM. Meanwhile, a StateBench-style deployment log offers a practical framework for testing LLM state tracking in production, ensuring assistants don’t just read the last line but truly understand context.

| **Metric / Innovation Area**               | **Insight / Takeaway**                                                                                     |
|--------------------------------------------|-----------------------------------------------------------------------------------------------------------|
| **LingSante-3.1-flash (Ant Group)**       | 560B total parameters, 25B active per token, 1M-token context, MIT license, top open model on InclusionMed. |
| **Qwen3.5-9B (Alibaba)**                  | 9B parameters, 81.7 on GPQA Diamond (beats GPT-120B), 6GB RAM (4-bit), 262K context, Apache 2.0 license.     |
| **StateBench-Style Deployment Log**        | Tests LLM state tracking with 9 promotion histories, Python replay, and 4-variant prompts with UNKNOWN.   |

---

### 1. Ant Group’s LingSante-3.1-flash: A Medical MoE Model Redefining Open-Source Healthcare AI

Ant Group’s Afu team has open-sourced **LingSante-3.1-flash**, a groundbreaking Mixture-of-Experts (MoE) model tailored for medical and health applications. With **560 billion total parameters** and **25 billion active parameters per token**, this model is a behemoth designed for clinical reasoning, medical search, and tool-using agents. It operates under an **MIT license**, making it one of the most accessible high-performance medical AI models available today. The model’s **1 million-token context window** enables it to handle extensive medical records, research papers, or patient histories without losing track of critical details.

#### Architecture and Training
LingSante-3.1-flash employs a **hybrid-linear MoE design**, combining 63 KDA (linear attention) layers and 9 gated MLA layers in a 7:1 ratio. This architecture includes **512 routed experts plus 1 shared expert**, with **8 routed experts active per token**. The hidden size is 4096, with 64 attention heads and a vocabulary of 157,184 tokens. The linear-heavy attention stack is what makes the 1M-token window practical at this scale, balancing computational efficiency with performance.

The model was trained using a mix of **medical and general data** through pretraining, mid-training, and supervised fine-tuning (SFT). Post-training involved **reinforcement learning (RL)** for medical reasoning, tool use, search, and professional behavior. A notable innovation is the **Contribution-aware Joint RL**, which rewards agents based on their contributions, reducing search steps by over 20% compared to accuracy-only multi-agent RL. Physicians annotated reward data with a reported **99.62% agreement rate**, ensuring the model aligns with professional medical standards.

```mermaid
flowchart TD
    A[Input Tokens] --> B[MoE Router: 8/512 Experts Active]
    B --> C[63 KDA Layers]
    B --> D[9 Gated MLA Layers]
    C --> E[Linear Attention]
    D --> E
    E --> F[Output: Clinical Reasoning/Tool Use]
    F --> G[Reinforcement Learning: Contribution-aware Joint RL]
    G --> H[Physician-Annotated Rewards: 99.62% Agreement]
```

#### Performance Benchmarks
LingSante-3.1-flash leads in several key medical benchmarks:
- **HealthBench Professional**: 65.72 (vs. GPT-6 Astra’s 64.18 and Claude Opus 5.5’s 61.19)
- **EHR-Complex**: 74.40 (vs. GPT-6 Astra’s 74.20)
- **BrowseComp with Context**: 94.10 (vs. Kimi-K3.1-Pro’s 92.10)
- **HLE Text-Only with Tools**: 72.22 (single-agent), 74.87 (multi-agent)

However, it trails in **MedQA-USMLE (94.50 vs. GPT-6 Astra’s 97.33)** and **InclusionMed-DxFiles (56.09 vs. Gemini 4 Argon’s 73.40)**. On the **InclusionMed Index**, it scores **45.064**, placing it **5th overall** but **1st among open models**, surpassing closed models like Gemini 4 Argon (49.1) and Claude Opus 5.5 (48.9).

![LingSante-3.1-flash Architecture](media/media-0d2729f8.webp)

#### Deployment and Accessibility
The model is available on **Hugging Face** and **ModelScope**, with an **MXFP4 quantized checkpoint** to reduce memory requirements. Deployment options include:
- **SGLang** (recommended): Uses 8x H200 or 4x GB300 GPUs with MTP speculative decoding.
- **vLLM**: Supports tensor parallelism, expert parallelism, and prefix caching.

For hosted API access, users can turn to **Computrix**. The model’s **MIT license** ensures it can be freely used, modified, and distributed, making it a game-changer for open-source medical AI.

#### Why It Matters
LingSante-3.1-flash demonstrates that **specialized, open-weight MoE models** can rival closed-source giants in niche domains like healthcare. Its ability to handle **long-context medical reasoning** and **tool-using agents** sets a new standard for what open-source models can achieve. For developers and researchers, this model offers a **self-hostable, high-performance alternative** to proprietary solutions, accelerating innovation in medical AI.

---

### 2. Qwen3.5-9B: The 9B-Parameter Model That Outperforms GPT-120B on GPQA Diamond

Alibaba’s **Qwen3.5-9B** is a testament to the **efficiency trend** in large language models. Despite its modest **9 billion parameters**, it achieves a **score of 81.7 on GPQA Diamond**, a graduate-level science benchmark, **outperforming OpenAI’s gpt-oss-120b (71.5)**. This remarkable feat is a clear indicator that **bigger isn’t always better**—smart architecture and training can deliver superior performance with fewer resources.

#### Key Specifications
- **Parameters**: 9B (4-bit compressed weights, ~6GB on disk)
- **Context Window**: 262,144 tokens
- **Modality Support**: Text, images, and video inputs
- **License**: Apache 2.0 (commercial use permitted)
- **Hardware Requirements**: Minimum **16GB RAM** for comfortable usage

#### Deployment and Compatibility
Qwen3.5-9B is optimized for **Apple Silicon** via **LM Studio**, making it accessible to MacBook users. For Windows or Linux, a **GGUF build** is available. The model exposes an **OpenAI-compatible API** at `localhost`, allowing seamless integration with existing codebases. Users can disable reasoning mode with `enable_thinking=False` for faster, shorter responses in tasks like classification.

```python
# Example: Running Qwen3.5-9B with mlx-lm on Apple Silicon
from mlx_lm import load, generate

model, tokenizer = load("Qwen3.5-9B")
response = generate(model, tokenizer, prompt="Explain quantum computing in simple terms.", enable_thinking=True)
print(response)
```

#### Performance Deep Dive
Qwen3.5-9B’s **81.7 score on GPQA Diamond** is particularly impressive because GPQA Diamond is designed to test **graduate-level reasoning** in physics, chemistry, biology, and computer science. Beating a **120B-parameter model** with just **9B parameters** underscores the importance of **architecture optimizations, training data quality, and fine-tuning techniques**.

The model’s **262K-token context window** ensures it can handle long documents, codebases, or multi-turn conversations without losing coherence. Its **Apache 2.0 license** makes it a viable option for commercial applications, further lowering the barrier to entry for businesses and researchers.

#### Why It Matters
Qwen3.5-9B exemplifies the **democratization of high-performance AI**. By fitting into **6GB of storage** and running on **consumer-grade hardware**, it enables developers, startups, and researchers to experiment with cutting-edge models without requiring expensive infrastructure. This shift toward **efficiency and accessibility** could accelerate innovation across industries, from education to healthcare to software development.

---

### 3. Testing LLM State Tracking with a StateBench-Style Deployment Log

Building **production-grade LLM assistants** requires more than just accurate responses—it demands **state awareness**. A new **StateBench-style deployment log** provides a practical framework for evaluating whether an LLM assistant **tracks state** or merely **reads the last line** of a conversation.

#### The Challenge: State vs. Statelessness
Many LLM assistants today operate in a **stateless manner**, treating each user input as an isolated query. This approach fails in **multi-turn conversations**, where context from previous interactions is critical. For example, a release assistant might need to recall **nine promotion histories** to determine the next action, rather than just reacting to the latest message.

#### The StateBench-Style Solution
The deployment log includes:
- **Nine promotion histories**: Simulated scenarios with varying levels of complexity.
- **Python replay script**: Allows developers to replay conversations and test assistant behavior.
- **Four-variant prompts with UNKNOWN option**: Ensures the assistant can handle ambiguity and missing information gracefully.

This setup evaluates whether the assistant **actively tracks state** (e.g., remembering past decisions, user preferences, or system constraints) or **passively processes inputs** without retaining context.

```mermaid
sequenceDiagram
    participant User
    participant Assistant
    participant StateTracker

    User->>Assistant: Query 1 (e.g., "Promote version 1.2")
    Assistant->>StateTracker: Log action (version 1.2 promoted)
    StateTracker->>Assistant: Update state
    User->>Assistant: Query 2 (e.g., "What was the last promotion?")
    Assistant->>StateTracker: Retrieve state
    StateTracker->>Assistant: Return "version 1.2"
    Assistant->>User: "The last promotion was version 1.2."
```

#### Practical Guide for Developers
1. **Dataset Setup**: Use the **Hugging Face dataset** (Apache 2.0 license) to access the deployment log and test cases.
2. **Replay Scripts**: Run the provided Python scripts to simulate conversations and log assistant responses.
3. **Evaluation Metrics**: Measure the assistant’s ability to:
   - Recall past actions (e.g., promotions, decisions).
   - Handle ambiguous or incomplete inputs (e.g., UNKNOWN options).
   - Maintain consistency across multi-turn interactions.

#### Why It Matters
State tracking is **critical for production-grade LLM assistants**, particularly in domains like **DevOps, customer support, or project management**, where context is king. The StateBench-style deployment log offers a **reproducible, open-source method** for testing and improving state awareness in LLMs, ensuring they can handle real-world complexity.

---

### The Big Picture: Efficiency, Specialization, and Practicality

The developments highlighted in this article—**LingSante-3.1-flash, Qwen3.5-9B, and StateBench-style state tracking**—paint a clear picture of where AI is headed:

1. **Specialization Wins**: Models like LingSante-3.1-flash prove that **domain-specific training** (e.g., medical AI) can outperform general-purpose models in niche applications.
2. **Efficiency is the New Frontier**: Qwen3.5-9B’s ability to **outperform a 120B-parameter model** with just 9B parameters shows that **bigger isn’t always better**. Smart architecture, training techniques, and quantization can deliver **high performance with lower resource requirements**.
3. **Production-Ready AI Requires State Tracking**: The StateBench-style deployment log addresses a **critical gap** in LLM evaluation, ensuring assistants can handle **real-world, multi-turn conversations** with context awareness.

Together, these innovations are **lowering the barriers to entry** for AI adoption, enabling developers, researchers, and businesses to build **high-performance, specialized, and context-aware** applications without relying on proprietary black boxes. The future of AI is **open, efficient, and practical**—and it’s arriving faster than ever.

Written with [Argos](https://github.com/Neilstid/argos)
