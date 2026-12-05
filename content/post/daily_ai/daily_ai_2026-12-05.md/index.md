---
title: "Frontier AI Research in 2026: Benchmarks, Geometric Deep Learning, and the Softmax Dilemma"
summary: "Explore the cutting-edge of AI research with FantasticML's expert-verified benchmarks, HilbNets' unified geometric deep learning framework, and a deep dive into the limitations of softmax classifiers in handling 'none' cases. This article unpacks how frontier models are reshaping ML evaluation, the mathematical elegance of Hilbert bundles, and why training on no-answer cases is critical for robust classification."
date: 2026-12-05
math: true
authors:
    - admin
tags:
  - Artificial Intelligence
  - Machine Learning
  - FantasticML
  - HilbNets
  - Geometric Deep Learning
  - Softmax Classifiers
  - Benchmarking
  - Computer Vision
  - NLP
  - AI Research
banner: media/banner_frontier_ai_research_in_2026_benchmarks_geometric_deep_learning_and_the_softmax_dilemma.png
image:
  caption: 'Frontier AI Research in 2026: Benchmarks, Geometric Deep Learning, and the Softmax Dilemma'
  filename: 'media/banner_frontier_ai_research_in_2026_benchmarks_geometric_deep_learning_and_the_softmax_dilemma.png'

---

> 🎙️ **Listen to the podcast version of this article:**
> <audio controls src="index.mp3"></audio>



---

> 💡 **TL;DR:** Frontier AI research in 2026 is defined by three pivotal advancements: **FantasticML**, an expert-verified benchmark of 48 tasks that reveals frontier models surpassing human state-of-the-art in nearly every domain; **HilbNets**, a unified geometric deep learning framework where points carry whole functions, generalizing GCNs, sheaf, and gauge networks with convergence proofs; and a critical study exposing the softmax classifier's inability to handle "none" cases unless explicitly trained on them. Together, these developments highlight the urgency of rigorous evaluation, mathematical innovation, and addressing fundamental gaps in classification models.

| **Metric / Innovation Area**               | **Insight / Takeaway**                                                                                     |
|--------------------------------------------|-----------------------------------------------------------------------------------------------------------|
| **FantasticML Benchmark**                  | 48 expert-verified tasks; frontier models outperform human SOTA in nearly all cases; 3,000 H100-hours per model evaluation. |
| **HilbNets Framework**                     | Generalizes GCNs, sheaf, and gauge networks; 14.5% MAE reduction on METR-LA with learned alignment.     |
| **Softmax Classifiers**                    | Plain softmax + threshold: 61% accuracy on "none" cases; training on no-answer cases boosts to ~69%.     |
| **Verification Compute Cost**             | ~23 H100-hours per task verification; 3,000 H100-hours for full benchmark evaluation.                   |
| **HilbNets Parameter Range**               | 5,756 to 190,268 parameters; outperforms frozen identity by 14.5% on METR-LA 60-min MAE.               |

---

### FantasticML: Verifying Frontier ML Research with Expert-Verified Benchmarks

The AI research community has long grappled with a paradox: while large language models (LLMs) have achieved superhuman performance in verifiable domains like mathematics and theoretical computer science, their progress in *empirical* machine learning has lagged behind. The bottleneck isn’t capability or interest—it’s **verification**. Without trustworthy benchmarks, claims of advancement in ML research risk being built on shaky ground. Enter **FantasticML**, a groundbreaking benchmark designed to close this gap.

FantasticML is an expert-verified suite of **48 tasks** spanning the most active and significant subfields of ML research in 2026. Unlike traditional benchmarks, which often reproduce a single paper’s method under its own (potentially biased) settings, FantasticML targets the *research question itself*. Each task is constructed by **at least two domain experts** who select competing methods, define evaluation settings, and ensure reproducibility across scales. The result? A benchmark where frontier agents **surpass human state-of-the-art on nearly every task**—but with ample headroom remaining for future progress.

![Map of the 48 FantasticML tasks and their reference methods](media/media-f66501bb.png)

#### Why Verification Matters
The stakes are high. As models begin to automate ML research—and potentially design their own successors—the need for rigorous evaluation becomes existential. FantasticML addresses this by enforcing three core principles:
1. **Generalization, Transfer, and Scale**: A good ML method must demonstrate gains that generalize to unseen data, transfer across models, and hold under scaling. FantasticML’s tasks are designed to test all three.
2. **Faithful Reproduction**: Every competing method is reimplemented and evaluated under the *same* settings, eliminating the bias of paper-specific conditions.
3. **Resistance to Reward Hacking**: The score must rise *only* as a result of a better method—not through exploits like hard-coding answers or tuning hyperparameters post-training.

The workflow for constructing a FantasticML task is meticulous. Experts choose the research question, select baselines, and define settings. Coding agents with GPU access implement the tasks, while auditing agents attempt to exploit flaws. Every vulnerability found is patched before evaluation begins. The process is so rigorous that verifying a single task’s slowest reference method consumes **~23 H100-hours**, and evaluating one model across all 48 tasks requires **~3,000 H100-hours**.

![Workflow for constructing and reviewing a FantasticML task](media/media-a19ec110.png)

#### Scoring in Units of Progress
Traditional benchmarks often rely on arbitrary thresholds or reference anchors, which can become outdated or fail to capture meaningful progress. FantasticML introduces a **novel scoring rule** grounded in empirical observations: each new state-of-the-art record closes a *constant share* of the remaining gap to the metric’s theoretical limit. This model, fitted to **812 series of SOTA records** (5,967 total) from Papers with Code and Epoch AI, forecasts future progress more accurately than prior approaches.

The score for a result is the share of the *log gap* it closes, from zero-skill (e.g., chance accuracy) to the attainable limit (e.g., irreducible loss). This ensures scores remain comparable across tasks and continue rising past the current SOTA. As the authors note:

> *"Every task runs from 0 at zero skill to 100 at the limit, in units of the field’s progress."*

![Scientific records close similar fractions of the remaining gap](media/media-e6f67e00.png)

#### Key Findings and Implications
- **Agents Surpass Human SOTA**: On nearly every task, at least one frontier model (e.g., GPT-6.2 Astra, Gemini 4 Carbon, Claude Fable 5.2) outperforms the strongest published method. However, most improvements are **incremental**, relying on existing techniques rather than novel insights.
- **Exploitation Over Innovation**: Analysis reveals that agents often converge on similar designs, exploiting published methods rather than diagnosing their shortcomings. For example, in the **Cross-Layer Information Reuse** task, Gemini 4 Carbon and Claude Fable 5.2 introduced insightful designs, while GPT-6.2 Astra stacked components without a unifying principle.
- **Headroom Remains**: Even the best agents and human SOTA methods typically score **below 50%** of the attainable limit, indicating that these tasks remain challenging and open-ended.

![Examples from Diffusion Solvers, 3D Gaussian Splatting Densification, and Video Sparse Attention](media/media-dc2a425c.png)

FantasticML also introduces **FanML-Alchemy**, a lightweight dataset for predicting a model’s research ability without costly agent runs. By ranking methods from real experiments, FanML-Alchemy’s scores correlate strongly (*r = 0.92*) with FantasticML performance, enabling faster iteration during model development.

---

### HilbNets: A Unified Geometric Deep Learning Framework

Geometric deep learning (GDL) has revolutionized how we process data defined on non-Euclidean domains—graphs, manifolds, and meshes. Yet, each domain traditionally required its own *bespoke* theory of convolution. **HilbNets**, introduced by Sakana AI in collaboration with the University of Pennsylvania, Northeastern, Harvard, and Brown, offers a **unified framework** where every point in space can carry an *entire function* (e.g., a time series or probability distribution), not just a vector.

#### The Mathematical Foundation
HilbNets are built on **Hilbert bundles**, a concept from differential geometry. A Hilbert bundle consists of:
1. A **domain** (e.g., a graph or manifold).
2. A **fibre** of data at each point (e.g., a function or time series).
3. A **transport rule** to compare fibres across points.

The convolution operator in HilbNets is the **connection Laplacian** of the bundle, generalizing the Laplace-Beltrami operator used in manifold learning. This allows HilbNets to handle **infinite-dimensional data** per point, with convergence guarantees as the number of sampled points grows.

#### From Theory to Implementation
To make HilbNets practical, the framework employs a three-step discretization process:
1. Define a **continuous filter** on the connection Laplacian over the entire domain.
2. Sample *n* points to construct an approximating **Hilbert sheaf Laplacian**.
3. Truncate each signal to *d* coordinates, yielding an implementable *(n, d)-HilbNet*.

The **convergence theorems** (Theorems 1 and 2) prove that:
- The sampled Hilbert sheaf Laplacian converges to the connection Laplacian as *n* → ∞.
- If *d* grows slowly with *n*, the doubly discretized Laplacian also converges.
- The discretized network’s output converges in mean square to its continuous counterpart.

This ensures that HilbNets trained on one sampling of a manifold can be deployed on another—a critical property for real-world applications.

```mermaid
flowchart TD
    A[Hilbert Bundle] --> B[Connection Laplacian]
    B --> C[Continuous Filter]
    C --> D[Sample n Points]
    D --> E[Hilbert Sheaf Laplacian]
    E --> F[Truncate to d Coordinates]
    F --> G[(n, d)-HilbNet]
    G --> H[Convergence Theorems 1 & 2]
```

#### Special Cases and Relationships
HilbNets subsumes several existing GDL architectures as special cases:
- **Graph Convolutional Networks (GCNs)**: Discretizations of manifold networks (via the Belkin-Niyogi result).
- **Sheaf Neural Networks**: Recovered when the base bundle is the tangent bundle.
- **Gauge-Equivariant CNNs/GNNs**: Reformulated as cellular sheaf networks.
- **Spatio-Temporal GNNs**: The trivial bundle with a trivial connection.

This unification is not just theoretical—it enables **transferability** of techniques across domains. For example, the **parallel transport** mechanism in HilbNets (learned alignment) can be seen as a generalization of rotary positional encodings in transformers, where tokens are aligned before comparison.

#### Performance on Traffic Forecasting
HilbNets were evaluated on two real-world traffic forecasting datasets:
- **METR-LA**: 207 sensors in Los Angeles.
- **PEMS-BAY**: 325 sensors in the Bay Area.

Each sensor carries a time series of speed measurements. Models were trained with 12 input steps and evaluated on horizons of 15, 30, and 60 minutes. The results (mean MAE in mph over 5 seeds) are striking:

| Model                          | Params (METR-LA) | METR-LA 15 / 30 / 60 min | PEMS-BAY 15 / 30 / 60 min |
|--------------------------------|------------------|----------------------------|----------------------------|
| MLP fibre baseline             | 5,212            | 3.131 / 3.775 / 4.690      | 1.459 / 1.942 / 2.513      |
| Spatio-temporal graph baseline | 8,908            | 3.453 / 4.160 / 5.277      | 1.400 / 1.850 / 2.388      |
| HilbNet, frozen identity       | 5,756            | 3.092 / 3.713 / 4.608      | 1.439 / 1.901 / 2.446      |
| HilbNet, circulant transport   | 11,656           | 2.939 / 3.409 / 4.059      | 1.413 / 1.806 / 2.211      |
| HilbNet, free O(T) transport   | 119,036          | 2.923 / 3.372 / **3.938**  | 1.417 / 1.793 / 2.181      |

**Key Takeaways**:
- Learned alignment (parallel transport) **reduces MAE at every horizon**. On METR-LA at 60 minutes, free transport cuts MAE by **14.5%** compared to frozen identity.
- The circulant model (11,656 parameters) captures most of the gain of the free model (119,036 parameters), demonstrating efficiency.
- HilbNets still trail **STAEformer** (3.34 MAE at 60 minutes on METR-LA), a much larger transformer, but the results are preliminary and highlight the framework’s potential.

#### The Road to Geometric Deep Learning 2.0
The authors speculate that HilbNets could pave the way for **Geometric Deep Learning 2.0**, where transformers are reinterpreted through a geometric lens:
- **Positional encodings** place tokens on a geometric domain.
- **Rotary encodings** align queries and keys before comparison (analogous to parallel transport).
- **Longer context** maps to more sampled points; **wider models** retain more of each signal.

While this connection is currently speculative, it underscores HilbNets’ potential to unify disparate strands of deep learning under a single mathematical framework.

---

### Softmax Classifiers and the "None" Problem

Classification models often face a fundamental challenge: **how to handle cases where none of the provided classes are correct**. A naive approach is to use a softmax classifier with a fixed threshold (e.g., "if the highest probability is below *t*, predict ‘none’"). However, a large-scale **ablation study on 7,537 cases** reveals that this approach is **severely inadequate**.

#### The Problem with Plain Softmax
The study finds that a plain softmax classifier with a threshold achieves only **61% accuracy** on "none" cases. The issue stems from the softmax’s design: it **forces a probability distribution over the given classes**, leaving no room for an explicit "none" option. As a result, the model may assign high confidence to an incorrect class simply because it is the "least wrong" among the provided options.

Mathematically, the softmax function for a vector **z** of logits is:

$$ \text{softmax}(z_i) = \frac{e^{z_i}}{\sum_{j=1}^K e^{z_j}} $$

Here, *K* is the number of classes. The absence of a "none" class means the model cannot express uncertainty about whether *any* of the classes are correct.

#### The Solution: Training on No-Answer Cases
The study demonstrates that **explicitly training on no-answer cases** significantly improves performance. Models trained this way achieve **~69% accuracy** on "none" cases—a **8% absolute improvement** (or ~13% relative improvement) over the plain softmax baseline. This finding has profound implications for:
- **Multi-class classification**: Where the set of possible classes may not be exhaustive.
- **Open-set recognition**: Where the model must identify inputs from unknown classes.
- **NLP tagging**: Where a token may not belong to any predefined tag.

#### Why This Matters
The "none" problem is not just a technicality—it’s a **fundamental limitation** of how we design classification systems. In high-stakes applications (e.g., medical diagnosis, autonomous driving), the ability to **abstain** from making a prediction when none of the options are correct can be critical. The study’s findings suggest that:
1. **Thresholding is insufficient**: Relying on a fixed threshold for softmax outputs does not address the root issue.
2. **Explicit training is necessary**: Models must be trained on "none" cases to learn to recognize them.
3. **Architectural changes may help**: Future work could explore modifications to the softmax function or alternative loss functions (e.g., **rejection learning**) to better handle "none" cases.

#### Practical Implications
For practitioners, the takeaway is clear: **if your task involves the possibility of "none" or "unknown" classes, you must include such cases in your training data**. This is particularly relevant for:
- **Open-world recognition**: Where the model encounters classes not seen during training.
- **Anomaly detection**: Where "none" corresponds to an out-of-distribution input.
- **Multi-label classification**: Where a subset of labels (or none) may apply.

A simple workaround is to **add a "none" class** to the training set and treat it like any other class. However, this requires careful curation of the training data to ensure the "none" class is representative of real-world scenarios.

---

### The Big Picture: Where AI Research Is Headed

The developments in **FantasticML**, **HilbNets**, and **softmax classifiers** paint a vivid picture of the current state of AI research:

1. **Rigorous Evaluation is Non-Negotiable**: As models become more capable, the need for **trustworthy benchmarks** like FantasticML grows. Without them, claims of progress risk being hollow or misleading.
2. **Mathematical Unification Drives Innovation**: HilbNets’ ability to subsume multiple GDL architectures under a single framework demonstrates the power of **theoretical advances** in driving practical improvements.
3. **Fundamental Gaps Remain**: Even as models surpass human performance on many tasks, **basic limitations** (e.g., the softmax "none" problem) persist, reminding us that progress is uneven and that foundational challenges still demand attention.

The road ahead is both exciting and daunting. As frontier models begin to **automate AI research itself**, the stakes could not be higher. Benchmarks like FantasticML will be critical in ensuring that this automation is **aligned with human values and scientific rigor**. Meanwhile, frameworks like HilbNets offer a glimpse of how **mathematical elegance** can unify disparate areas of deep learning, while studies on softmax classifiers highlight the importance of **addressing seemingly small but critical flaws** in our models.

In the words of the FantasticML authors:

> *"Agents that automate ML research also produce their successors, and if each generation speeds up the next, years of progress could compress into months, faster than humans can understand and control."*

The race is on—not just to build more capable models, but to **understand, verify, and steer** their progress responsibly.

Written with [Argos](https://github.com/Neilstid/argos)
