# P Computing Lab: AI Systems on Heterogeneous Computing Infrastructure
**Timestamp:** 2026-12-13T04:27:00+08:00  
**Status:** Project 001 / v0.1 — public educational virtual lab and research proposal; no physical assets or experiments claimed.

![Figure 1 — Workload Router Pool](architecture.svg)

A paper is not only a proposed algorithm: its experimental setup is a record of how compute, memory, storage, and network resources were converted into scientific results. P Computing Lab turns this evidence into a virtual hardware exhibition and reproducibility registry. Visitors can inspect schematic 3D objects but cannot submit jobs or use real machines.

## Research evidence
- **DeltaServe** ([arXiv](https://arxiv.org/abs/2607.28848)): co-schedules inference and LoRA tuning within latency requirements; reports 2.9× tuning throughput vs LLMStation at full inference SLO compliance and 39% higher tuning throughput vs its vLLM+torchtune baseline on an evaluated production trace. [Secondary full-text rendering](https://www.chapterpal.com/s/i6t2h14v/deltaserve-host-agnostic-co-serving-of-inference-and-fine-tuning-for-llms) lists 4× A100 40GB for the main experiments and 1× RTX 5090 32GB for portability and ablation. Original experimental section could not be reopened in this audit, so those hardware details remain secondary-source supported. A100 physical variant is unknown.
- **98× Faster LLM Routing Without a Dedicated GPU** ([original §V-A/Table III](https://arxiv.org/html/2603.12646v1)): single AMD MI300X 192GB, CDNA 3, ROCm 7.0, ONNX Runtime 1.22.1, mmBERT-32K (270M FP16); two vLLM instances and the router share the GPU. At 8K tokens, reported end-to-end routing latency changes from 4918 to 127 to 62 to 50 ms through GPU Flash Attention, compression, and near-streaming. This is cumulative system speedup, not general GPU speedup. Table XI also reports lower jailbreak-detection recall after compression (70.8% to 56.6%); quality must be tested.
- **Prima.cpp** ([project](https://github.com/OpenCPIL/prima.cpp), [ICLR 2026](https://iclr.cc/virtual/2026/poster/10008093)): distributed inference with profiled layer allocation and overlapping disk I/O. README Table 1 lists Mac M1, laptop GPU labeled 3070 with 8 GiB available, desktop 2080 Ti with 11 GiB available, and Mate40Pro. Earlier-discussion candidates are kept separate until version-specific paper tables are checked.

## Scientific agenda
Workload–Router–Pool (WRP): co-serving, actor/verifier placement, topology-aware resource allocation, KV cache, preemption, heterogeneous CUDA/ROCm inference and distributed storage. Optimize useful goodput and tuning progress per joule or dollar subject to memory, P95/P99 latency, SLO and task quality. High device utilization alone is not useful output. Aggregate VRAM is not automatically a shared address space.

Proposed sequence: single 5090 E001 → 2–8 consumer GPUs E002 → A100 E003 → MI300X E004 → mixed fleet E005, conditional on actual hardware access. Compare matched-budget baselines; keep failure and OOM runs. All reported research outcomes above belong to their authors, not this project.

## Project artifacts
[Rotatable hardware gallery](index.html) · [Registry](hardware.json) · [Super Notebook](super-notebook.md) · [Architecture SVG](architecture.svg). Open index.html locally; GitHub source view alone does not deploy a site. All 3D geometry is original schematic geometry, not a CAD model or vendor image. No affiliation, ownership or remote hardware access implied.
