# Research Reading Log

> Tracks every paper and resource shared in this session.
> Mark a paper as read by changing `- [ ]` to `- [x]`.
> Papers are grouped by topic, newest session first.

---

## Agentic Memory — 2026-06-01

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
