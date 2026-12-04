---
title: "The Next Frontier: How Alibaba, Google, Ai2, and Multiverse Computing Are Redefining AI with MoE, Medical Tool-Calling, 3D Vision, and Edge Robotics"
summary: "This article explores groundbreaking advancements in AI: Alibaba’s Qwen4-35B-A3B (open-weight MoE with 1M-token context and multimodal inputs), Google’s MedGemma 2 (open medical AI with tool-calling for edge devices), Ai2’s Molmo 3 (open-weight VLM with 3D understanding and depth estimation), and Multiverse Computing’s Ash (compact VLA for real-time edge robot control). Each innovation pushes boundaries in scalability, specialization, and real-world deployment, shaping the future of AI research and applications."
date: 2026-12-04
math: true
authors:
    - admin
tags:
  - Artificial Intelligence
  - Mixture-of-Experts
  - Multimodal AI
  - Medical AI
  - Computer Vision
  - Edge AI
  - Robotics
  - Vision-Language Models
  - 3D Understanding
  - Open-Weight Models
  - Alibaba Qwen
  - Google Gemma
  - Molmo 3
  - Ash VLA
banner: media/banner_the_next_frontier_how_alibaba_google_ai2_and_multiverse_computing_are_redefining_ai_with_moe_medical_tool-calling_3d_vision_and_edge_robotics.png
image:
  caption: 'The Next Frontier: How Alibaba, Google, Ai2, and Multiverse Computing Are Redefining AI with MoE, Medical Tool-Calling, 3D Vision, and Edge Robotics'
  filename: 'media/banner_the_next_frontier_how_alibaba_google_ai2_and_multiverse_computing_are_redefining_ai_with_moe_medical_tool-calling_3d_vision_and_edge_robotics.png'

---

> 🎙️ **Listen to the podcast version of this article:**
> <audio controls src="index.mp3"></audio>



---

> 💡 **TL;DR:** This week marks a watershed moment for AI innovation: Alibaba’s *Qwen4-35B-A3B* introduces a 1M-token, multimodal Mixture-of-Experts model under Apache 2.0; Google’s *MedGemma 2* brings tool-calling medical AI to edge devices; Ai2’s *Molmo 3* adds 3D depth estimation and grounded language to open VLMs; and Multiverse Computing’s *Ash* compresses a leading robotics model to run real-time on edge hardware. Together, these advances redefine scalability, specialization, and deployment in AI.

| **Metric / Innovation Area** | **Insight / Takeaway** |
|-----------------------------|------------------------|
| **Qwen4-35B-A3B (Alibaba)** | 35B total params, 3B active, 1M native context, Apache 2.0, beats Qwen3.8-27B on all 8 benchmarks. |
| **MedGemma 2 (Google)** | 26B MoE (3.8B active) and E4B edge variant; 86.3% on MedAgentBench; FHIR queries, score code, and citations. |
| **Molmo 3 (Ai2)** | 4B/8B open-weight VLMs with 3D depth, surface normals, and multi-view pointing; outperforms closed models like Gemini 4 Argon. |
| **Ash (Multiverse Computing)** | 60% smaller than π0.5, runs on Jetson Orin Nano; 30.8% success on MolmoSpaces vs. 20.5% for original. |

---

### Introduction: Overview of today’s most exciting AI and data science advances

The AI landscape is evolving at a breakneck pace, with each new release pushing the boundaries of what’s possible in scalability, specialization, and real-world deployment. This week, four major innovations—*Qwen4-35B-A3B*, *MedGemma 2*, *Molmo 3*, and *Ash*—highlight the diversity of approaches driving the field forward. From Alibaba’s open-weight Mixture-of-Experts (MoE) model with a 1-million-token context window to Google’s edge-friendly medical AI, these advancements are not just incremental improvements but paradigm shifts.

What ties these innovations together is their focus on **practicality**. Whether it’s enabling multimodal reasoning at scale, bringing medical expertise to resource-constrained devices, or compressing robotics models for real-time edge deployment, the common thread is *democratizing access* to cutting-edge AI. The era of monolithic, cloud-dependent models is giving way to a new wave of efficient, adaptable, and open systems.

---

### Qwen4-35B-A3B: Alibaba’s open-weight Mixture-of-Experts model with 1-million-token context and multimodal inputs

Alibaba’s Qwen team has unleashed *Qwen4-35B-A3B*, the first open-weight model in the Qwen4 family, under the permissive **Apache 2.0 license**. This Mixture-of-Experts (MoE) model activates **3 billion parameters per token** while supporting **text, image, and video inputs** with a **native context window of 1,048,576 tokens**—a first for open models. The weights are available on Hugging Face and ModelScope, making it accessible for researchers and developers worldwide.

#### **Architectural Innovations**
Qwen4-35B-A3B’s architecture is a masterclass in efficiency and performance. The model features **40 layers** with a **2,048 hidden size**, combining several novel components:
- **Gated DeltaNet (GDN)**: A linear attention mechanism with fixed-size memory, enabling cost-effective long-context processing.
- **Qwen Sparse Attention (QSA)**: Groups tokens into fours, averaging their keys so each query attends to at most 512 groups (2,048 tokens).
- **MoE Layer**: 256 experts, with each token routed to **8 experts + 1 shared expert**.
- **N-gram Embeddings**: A 20.5B-parameter table at layer 2 stores bigram and trigram patterns, adding memory without increasing per-token compute.
- **Multi-Token Prediction (MTP)**: A single layer for speculative decoding, improving inference speed.

The model’s **reasoning modes** (xhigh, high, low, off) allow users to balance performance and resource usage, with recommendations for up to **262,144 reasoning tokens**.

```mermaid
flowchart TD
    A[Input: Text/Image/Video] --> B[Gated DeltaNet Layers]
    B --> C[Qwen Sparse Attention]
    C --> D[MoE Layer: 256 Experts]
    D --> E[N-gram Embeddings]
    E --> F[Multi-Token Prediction]
    F --> G[Output: Text]
    style A fill:#f9f,stroke:#333
    style G fill:#bbf,stroke:#333
```

#### **Performance and Benchmarks**
Qwen4-35B-A3B outperforms its dense predecessor, **Qwen3.8-27B**, across all 8 self-reported benchmarks, including:
- **DeepSWE v1.1**: 61.8 (vs. 42.2 for Qwen3.8-27B)
- **Terminal Bench 4.1**: 21.2 (vs. 5.6)
- **FrontierCode-AA 2.0**: 16.1 (vs. 14.9)

However, it trails **Qwen3.8-Flash-Next** (125B total params, 6B active) on 5 of 8 benchmarks, highlighting the trade-offs between size and performance. Notably, Qwen4-35B-A3B excels in **agentic tasks**, such as long-document analysis and enterprise knowledge bases, while maintaining a **4-bit quantization footprint of 20.5–24.7 GB**, fitting on a **24 GB GPU or Mac**.

| **Benchmark**               | **Qwen4-35B-A3B** | **Qwen3.8-Flash-Next** | **Qwen3.8-27B** |
|-----------------------------|--------------------|-------------------------|-----------------|
| DeepSWE v1.1                | 61.8               | 58.7                    | 42.2            |
| Terminal Bench 4.1          | 21.2               | 24.2                    | 5.6             |
| FrontierCode-AA 2.0         | 16.1               | 27.1                    | 14.9            |

#### **Why It Matters**
Qwen4-35B-A3B demonstrates that **open-weight MoE models** can rival dense counterparts while offering **unprecedented context lengths** and **multimodal capabilities**. Its Apache 2.0 license and edge-friendly quantization make it a game-changer for developers seeking **scalable, deployable AI** without sacrificing performance.

---

### MedGemma 2: Google’s open medical AI model built on Gemma, featuring tool-calling capabilities and edge-friendly sizes

Google’s *MedGemma 2* is a **specialized medical AI model** built on the **Gemma 4** architecture, designed to bridge the gap between general-purpose LLMs and clinical applications. Available in two sizes—a **26B MoE (3.8B active parameters)** and a compact **E4B variant**—MedGemma 2 introduces **native tool-calling capabilities**, enabling it to interact with **FHIR records, clinical score calculators, and PubMed citations**.

#### **Architectural Breakdown**
The **26B MoE** model reuses Gemma 4’s architecture, featuring:
- **30 layers** and **128 routed experts** (8 active + 1 shared per token).
- A **~550M vision encoder** for processing **radiology, histopathology, dermatology, and ophthalmology images**, as well as 3D volumes and video.
- The **E4B variant** is a dense model with **~8B parameters** (4.5B effective) and includes a **~300M audio encoder** for medical dictation (16 kHz, up to 30 seconds).

Both models output **text only**, but their ability to **query structured medical data** and **generate citable responses** sets them apart from general-purpose LLMs.

#### **Agentic Capabilities**
MedGemma 2’s tool-calling features are tailored for clinical workflows:
1. **FHIR Record Queries**: Retrieves and reasons over **Electronic Health Records (EHRs)** using the FHIR standard.
2. **Clinical Score Code**: Generates executable code for **guideline-based scores** (e.g., sepsis risk calculators).
3. **Citations**: Searches **PubMed or hospital protocols** and cites source passages for clinician verification.

#### **Performance Highlights**
MedGemma 2 outperforms its **Gemma 4 base** on agentic, EHR, and grounding tasks:
- **MedAgentBench**: 86.3% (26B) vs. 81.3% (Gemma 4 26B)
- **MedCalc-Bench Verified**: 72.8 (26B) vs. 66.2 (Gemma 4 26B)
- **MIMIC-CXR Macro F1**: 89.8 (26B) vs. 84.9 (Gemma 4 26B)

The **E4B variant** shines on edge devices, with **LiteRT-LM builds consuming just 4–5 GB of memory**, making it viable for **phones, tablets, and laptops**. However, it struggles with **hard-case reasoning** (e.g., 23.2 on MedCaseReasoning) and some **4B imaging regressions**.

| **Feature**               | **MedGemma 2 26B** | **MedGemma 2 E4B** | **Gemma 4 26B** |
|---------------------------|--------------------|--------------------|-----------------|
| **Total Params**          | 25.2B              | ~8B                | 25.2B           |
| **Active/Effective**      | 3.8B               | 4.5B               | 3.8B            |
| **Context Length**         | 128K (256K arch.)  | 128K               | 256K            |
| **Memory (BF16)**          | ~58 GB             | ~18 GB             | N/A             |
| **MedAgentBench**          | 86.3%              | 53.3%              | 81.3%           |

#### **Why It Matters**
MedGemma 2 is a **paradigm shift** for medical AI, moving beyond **Q&A systems** to **agentic workflows** that integrate seamlessly with clinical tools. Its **edge-friendly E4B variant** and **HAI-DEF license** (non-commercial use) make it accessible for developers in **low-resource settings**, while its **tool-calling capabilities** ensure **transparency and accountability**—critical for healthcare applications.

---

### Molmo 3: Open-weight vision-language model that adds 3D understanding, depth estimation, and grounded language interaction

Ai2’s *Molmo 3* is a **vision-language model (VLM)** that introduces **3D understanding, depth estimation, and grounded language interaction**—capabilities previously limited to closed models like **Gemini 4 Argon** and **GPT-6 Astra**. Available in **4B and 8B variants**, Molmo 3 is fully open-weight, with **training code, datasets, and evaluation benchmarks** released for community use.

#### **Architectural Innovations**
Molmo 3 builds on **MolmoPoint’s attention-based pointing architecture**, which uses **special tokens** to identify image locations instead of generating coordinates as text. Key components include:
1. **Native Segmentation**: A **mask token** shares components with the pointing head, enabling **object/region identification** without a separate segmentation model.
2. **Depth Map Inputs**: Accepts **depth maps** as additional input, enhancing spatial reasoning.
3. **Confidence Estimation**: Predicts the likelihood that a described object/location exists, allowing **adjustable confidence thresholds** for grounding.

The model was trained in **two stages** on **22.32 million unique examples**, including **11 newly built datasets** covering:
- **Depth and surface orientation** (DepthPoints, NormPoints)
- **Multi-view pointing** (MultiViewPoints)
- **Spatial Q&A** (Molmo3-SR)
- **Grounded instructions** (DoPoints)

```mermaid
flowchart TD
    A[Input: Image + Depth Map] --> B[Attention-Based Pointing]
    B --> C[Mask Token for Segmentation]
    C --> D[Confidence Estimation]
    D --> E[Output: 3D Grounding, Depth, Normals]
    style A fill:#f9f,stroke:#333
    style E fill:#bbf,stroke:#333
```

#### **Performance Benchmarks**
Molmo 3 **outperforms closed models** on spatial perception tasks:
- **Depth-Eval**: 83.0 (8B) vs. 62.0 (Gemini 4 Argon)
- **Normal-Eval**: 75.4% (8B) vs. 70.6% (Metric3D v2)
- **Distance-Eval**: 76.0% (8B) vs. 58.3% (Gemini 4 Argon)
- **2D MVP-Eval**: 83.0 (8B) vs. 68.2 (GPT-6 Astra)

On **robotics tasks**, Molmo 3 4B achieves:
- **RoboTwin 2.0 Hard**: 28.7% vs. 16.3% (Qwen3.5-4B)
- **RoboSPA-Spatial**: 62.8% vs. 58.0% (Qwen3.5-4B)

#### **Why It Matters**
Molmo 3 **democratizes 3D vision** by providing **open weights, data, and code** for tasks like **depth estimation, surface normal prediction, and multi-view pointing**. Its ability to **outperform closed models** on spatial benchmarks while maintaining **general visual understanding** makes it a **cornerstone for embodied AI, robotics, and AR/VR applications**.

---

### Ash: Compact Vision-Language-Action model optimized for edge devices, enabling real-time robot control

Multiverse Computing’s *Ash* is a **compact Vision-Language-Action (VLA) model** derived from **Physical Intelligence’s π0.5**, compressed using **CompactifAI technology**. Available in **Ash-Droid (generalist)** and **Ash-Libero (specialist)** variants, Ash is **~60% smaller** than π0.5 while delivering **higher benchmark scores, lower latency, and reduced memory usage**—enabling **real-time robot control on edge devices** like the **NVIDIA Jetson Orin Nano Super**.

#### **Compression and Fine-Tuning**
Ash’s development involved **four key steps**:
1. **Analyze**: Tensor-network analysis identified **reducible components** in π0.5.
2. **Compress**: Applied **CompactifAI** (a mix of quantization, pruning, and distillation).
3. **Heal**: Retrained the compressed model with **π0.5 as a teacher** to preserve behavior.
4. **Fine-Tune**: Optimized performance on **weakness-specific datasets**.

The result? **Ash-Droid (1.51B params, 58.3% smaller)** and **Ash-Libero (1.46B params, 59.7% smaller)** outperform their larger counterparts:
- **MolmoSpaces**: 30.8% (Ash-Droid) vs. 20.5% (π0.5 DROID)
- **RoboLab**: 41.8% (Ash-Droid) vs. 30.6% (π0.5 DROID)
- **LIBERO-PRO**: 58.1% (Ash-Libero) vs. 53.7% (π0.5 LIBERO)

#### **Edge Deployment**
Ash’s **real-world impact** is most evident in its **edge deployment capabilities**:
- **Jetson Orin Nano Super (8 GB)**: π0.5 **does not fit**; Ash-Droid runs in **230 ms/decision** at **~2.9 GB memory**.
- **RTX 5080**: Ash-Droid is **52% faster** (25.7 ms vs. 53.6 ms) with **half the memory** (3.3 GB vs. 7.0 GB).
- **Raspberry Pi 5 (INT8)**: Ash-Droid is **2.4× faster** (7.1 s vs. 16.9 s) with **lower memory usage** (3.8 GB vs. 5.3 GB).

| **Hardware**               | **Model**       | **Latency (TensorRT)** | **Peak Memory** |
|----------------------------|-----------------|------------------------|-----------------|
| NVIDIA H200                | Ash-Droid       | 17.1 ms                | 3.6 GB          |
| NVIDIA RTX 5080            | Ash-Droid       | 25.7 ms                | 3.3 GB          |
| Jetson Orin Nano Super     | Ash-Droid       | 230 ms                 | ~2.9 GB         |
| Raspberry Pi 5 (INT8)      | Ash-Droid       | 7.1 s                  | 3.8 GB          |

#### **Why It Matters**
Ash proves that **robotics models can be both compact and high-performing**, enabling **real-time, on-device inference** without cloud dependency. Its **open-source availability** and **commercial-friendly license** (for orgs under $20M revenue) make it a **game-changer for edge robotics**, from **industrial automation** to **consumer robots**.

---

### Conclusion: How these innovations shape the future of AI research and applications for our readers

The advancements in *Qwen4-35B-A3B*, *MedGemma 2*, *Molmo 3*, and *Ash* represent **four distinct but interconnected trends** in AI:

1. **Scalability Without Compromise**: Alibaba’s Qwen4-35B-A3B shows that **MoE architectures** can deliver **long-context, multimodal reasoning** in open-weight form, making **enterprise-grade AI** accessible to all.

2. **Specialization for Impact**: Google’s MedGemma 2 **bridges the gap between general LLMs and clinical needs**, with **tool-calling, FHIR integration, and edge deployment**—proving that **domain-specific models** can outperform generalists in critical applications.

3. **3D and Embodied Understanding**: Ai2’s Molmo 3 **brings 3D vision to open models**, enabling **depth estimation, surface normals, and multi-view reasoning**—key for **robotics, AR/VR, and spatial AI**.

4. **Edge AI for Real-Time Action**: Multiverse Computing’s Ash **compresses robotics models** to run on **edge devices**, unlocking **real-time, low-latency control** for robots in **industrial, medical, and consumer** settings.

Together, these innovations **redefine what’s possible** in AI—**smarter, faster, more accessible, and more deployable** than ever before. The future of AI isn’t just in the cloud; it’s **on your device, in your hospital, and inside your robot**.

---

*Featured Images:*
- ![Alibaba Releases Qwen4-35B-A3B: Open-Weight MoE Model With 1M Context](media/media-8c549507.png)
- ![Google AI Releases MedGemma 2: Open Medical AI Model With Tool Calling](media/media-7ffe2c44.webp)
- ![Molmo 3 featured artwork](media/media-cf08476a.png)
- ![Model size against MolmoSpaces score for Ash-Droid](media/media-19d0278a.png)

Written with [Argos](https://github.com/Neilstid/argos)
