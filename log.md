# Research Reading Log

> Tracks every paper and resource shared with the user.
> Mark a paper as read by changing `- [ ]` to `- [x]`.
> Papers are organized into durable topical groups (no dates in headings); within each group, newest first.

---

## Agent Memory Systems

- [ ] **[Memory for Autonomous LLM Agents: Mechanisms, Evaluation, and Emerging Frontiers](https://arxiv.org/abs/2603.07670)**
  *Pengfei Du — arXiv preprint, March 2026*
  A comprehensive survey that formalizes agent memory as a write–manage–read loop with a 3-dimensional taxonomy (temporal scope × representational substrate × control policy), covering 5 mechanism families and mapping open problems.

- [ ] **[AgeMem: Agentic Memory — Learning Unified Long-Term and Short-Term Memory Management for LLM Agents](https://arxiv.org/abs/2601.01885)**
  *Yu et al. — arXiv preprint, January 2026*
  Trains agents via progressive reinforcement learning to own their memory policy — autonomously deciding what to store, retrieve, update, or discard — unifying LTM and STM into the agent's decision loop.

- [ ] **[MAGMA: A Multi-Graph based Agentic Memory Architecture for AI Agents](https://arxiv.org/abs/2601.03236)**
  *Jiang et al. — arXiv preprint, January 2026*
  Represents each memory item across four orthogonal graphs (semantic, temporal, causal, entity) so retrieval is graph traversal rather than flat vector similarity, improving performance on reasoning-heavy benchmarks.

- [ ] **[A-MEM: Agentic Memory for LLM Agents](https://arxiv.org/abs/2502.12110)**
  *Xu et al. — NeurIPS 2025*
  Organizes memories as an interconnected Zettelkasten-style knowledge network where each new memory generates structured notes and automatically links to related existing memories, which evolve as new information arrives.

- [ ] **[Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory](https://arxiv.org/abs/2504.19413)**
  *Chhikara et al. — arXiv preprint, April 2025*
  A production-oriented memory framework achieving +26% over OpenAI's memory system on LOCOMO while using 90%+ fewer tokens and 91% lower p95 latency through efficient extraction, organization, and graph-based retrieval.

---

## Token-Weighted Loss & Selective Supervision

- [ ] **[Fine-Tuning LLMs with Fine-Grained Human Feedback on Text Spans](https://arxiv.org/abs/2512.23693)**
  *arXiv preprint, December 2025*
  Collects like/dislike highlights at the span level and constructs preference pairs from adjacent revision steps, demonstrating span-granular supervision as an alternative to response-level RLHF.

- [ ] **[Enhancing Faithfulness in Abstractive Summarization via Span-Level Fine-Tuning](https://arxiv.org/abs/2510.09915)**
  *arXiv preprint, October 2025*
  Applies the SFT loss at span granularity rather than token granularity to improve factuality in abstractive summarization — closest published instantiation of "section-level loss weighting."

- [ ] **[Rethinking Supervised Fine-Tuning: Emphasizing Key Answer Tokens for Improved LLM Accuracy](https://arxiv.org/abs/2512.21017)**
  *arXiv preprint, December 2025*
  Argues that SFT cross-entropy should weight the answer-bearing tokens of the assistant turn higher than scaffolding tokens; the "Key-Tag" variant zeros loss outside the answer span entirely, yielding +5% accuracy over standard SFT.

- [ ] **[Power-Law Decay Loss for Large Language Model Finetuning: A Theory Perspective](https://arxiv.org/abs/2505.16900)**
  *arXiv preprint, May 2025*
  Down-weights frequent tokens and up-weights rare information-bearing ones via a power-law schedule, re-shaping the loss toward specificity-carrying tokens during fine-tuning.

- [ ] **[Token Weighting for Long-Range Language Modeling](https://arxiv.org/abs/2503.09202)**
  *arXiv preprint, March 2025*
  Generalizes non-uniform token weighting beyond pretraining and gives a clean framework for designing per-token loss multipliers in long-context settings.

- [ ] **[Beyond Accuracy Optimization: Computer Vision Losses for Large Language Model Fine-Tuning](https://arxiv.org/abs/2409.13641)**
  *arXiv preprint, September 2024*
  Imports focal loss and other CV objectives into LLM SFT, showing that emphasizing hard-to-predict tokens improves over vanilla cross-entropy on instruction-following benchmarks.

- [ ] **[Rho-1: Not All Tokens Are What You Need](https://arxiv.org/abs/2404.07965)**
  *Lin et al. — NeurIPS 2024*
  Introduces Selective Language Modeling: score tokens with a reference model and train only on high-utility ones, achieving SOTA on MATH with 3% of the pretraining tokens and crystallizing the "not all tokens are equal" framing now standard in the area.

- [ ] **[Instruction Fine-Tuning: Does Prompt Loss Matter?](https://arxiv.org/abs/2401.13586)**
  *Huerta-Enochian & Ko — EMNLP 2024*
  Treats prompt-vs-completion loss weight (PLW) as a tunable hyperparameter and finds a non-trivial quadratic effect: small non-zero PLW helps short-completion tasks while PLW=1 helps long-generation, settling the prompt-masking debate empirically.

---

## Attention Steering & Prompt Highlighting

- [ ] **[Tell Your Model Where to Attend: Post-hoc Attention Steering for LLMs (PASTA)](https://openreview.net/forum?id=xZDWO0oejD)**
  *Zhang, Singh, Liu, Liu, Yu, Gao, Zhao — ICLR 2024 (poster) — also [arXiv 2311.02262](https://arxiv.org/abs/2311.02262) (v1: Nov 3, 2023), [Papers with Code](https://paperswithcode.com/paper/tell-your-model-where-to-attend-post-hoc)*
  Identifies a small subset of attention heads and reweights their scores on user-highlighted input spans at inference time, yielding up to 53% gains on instruction-following tasks without any parameter updates.

- [ ] **[Squeezed Attention: Accelerating Long Context Length LLM Inference](https://aclanthology.org/2025.acl-long.1568/)**
  *Hooper et al. — ACL 2025*
  Identifies "important" tokens in a fixed context and drops attention compute for the rest, producing a forced-focus effect on user-marked regions with the bonus of inference speedup.

- [ ] **[Spectral Attention Steering for Prompt Highlighting (SEKA / AdaSEKA)](https://openreview.net/pdf/61b1d6aa10b647458c65499b860d5a264e38c178.pdf)**
  *OpenReview submission, 2026 — also [arXiv 2603.01281](https://arxiv.org/abs/2603.01281)*
  Operates on the spectrum of attention matrices to highlight a prompt segment instead of editing attention scores directly, sidestepping the head-selection problem PASTA leaves open.

- [ ] **[Selective Prompt Anchoring (SPA) for Code Generation](https://icml.cc/virtual/2025/poster/44812)**
  *Tian & Zhang — ICML 2025 — [code](https://github.com/magic-YuanTian/Selective-Prompt-Anchoring), [OpenReview](https://openreview.net/forum?id=aEnkBIhYvO), [arXiv 2408.09121](https://arxiv.org/abs/2408.09121)*
  Instead of editing attention, computes logits with and without anchored prompt text and linearly combines the difference back in — a contrastive-decoding form of prompt highlighting. +12.9% Pass@1 on code generation; small 6.7B DeepSeek-Coder + SPA beats 33B vanilla.

- [ ] **[ZeroTuning: Unlocking the Initial Token's Power to Enhance Large Language Models Without Training](https://arxiv.org/abs/2505.11739)**
  *arXiv preprint, May 2025*
  Shows that adding a lightweight bias to the attention logits at the initial (BOS) token systematically reshapes the entire downstream attention pattern at inference time — no span highlighting and no training required.

- [ ] **[Spotlight Your Instructions: Instruction-following with Dynamic Attention Steering](https://arxiv.org/abs/2505.12025)**
  *arXiv preprint, May 2025*
  Dynamically steers attention toward instruction tokens at each generation step, improving instruction-following without retraining or static head selection.

- [ ] **[LLMSteer: Improving Long-Context LLM Inference by Steering Attention on Reused Contexts](https://arxiv.org/abs/2411.13009)**
  *arXiv preprint, November 2024*
  Computes an attention steering vector once on a reused long context and applies it across many subsequent queries, amortizing steering cost in RAG/agent workloads where the same context is hit repeatedly.


---

## Train-Time Attention Biasing on Input Spans

- [ ] **[MSLoRA: Multi-Scale Low-Rank Adaptation via Attention Reweighting](https://arxiv.org/abs/2511.12400)**
  *arXiv preprint, November 2025*
  Augments LoRA with an attention-reweighting branch so the adapter modifies attention scores in addition to projection weights — train-time attention biasing under a LoRA-compatible parameter budget.

- [ ] **[Instruction Following by Principled Boosting Attention of Large Language Models](https://arxiv.org/abs/2506.13734)**
  *arXiv preprint, June 2025*
  Trains LLMs with a principled objective that boosts attention scores on instruction tokens, effectively baking PASTA-style attention steering into the weights instead of applying it post-hoc.

- [ ] **[Pause-Tuning for Long-Context Comprehension: A Lightweight Approach to LLM Attention Recalibration](https://arxiv.org/abs/2502.20405)**
  *arXiv preprint, February 2025*
  Inserts learnable pause tokens as section delimiters during fine-tuning, training the model to use them as attention anchors that recalibrate attention across the segmented input.

- [ ] **[Instructional Segment Embedding (ISE): Improving LLM Safety with Instruction Hierarchy](https://arxiv.org/abs/2410.09102)**
  *Wu et al. — arXiv preprint, October 2024*
  Assigns each input region (system / user / tool / data) a segment ID and adds a learnable segment-embedding vector to every token in that region, so self-attention learns to treat sections differently — the cleanest direct mechanism for section-aware attention during fine-tuning.

- [ ] **[Found in the Middle: Calibrating Positional Attention Bias Improves Long Context Utilization](https://arxiv.org/abs/2406.16008)**
  *Hsieh et al. — arXiv preprint, June 2024*
  Adds a calibration mechanism that subtracts the U-shaped positional attention bias during training so the model attends to context faithfully by relevance instead of position.

- [ ] **[Position-Aware Parameter Efficient Fine-Tuning for Reducing Positional Bias in LLMs](https://arxiv.org/abs/2404.01430)**
  *arXiv preprint, April 2024*
  PEFT/LoRA-compatible approach that retrains the model to reduce positional attention bias, enabling section-position-aware fine-tuning under a small parameter budget.

- [ ] **[Model Tells Itself Where to Attend: Faithfulness Meets Automatic Attention Steering](https://arxiv.org/abs/2409.10790)**
  *arXiv preprint, September 2024*
  Auto-PASTA: removes PASTA's need for user-specified highlight spans by having the model propose its own salient spans, improving faithfulness on long-context QA.



---
