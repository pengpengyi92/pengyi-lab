# Super Notebook — P Computing Lab / Project 001
**Timestamp:** 2026-12-13T04:27:00+08:00  
**Status:** proposed, not run. Virtual showcase v0.1.

![Architecture](architecture.svg)

## 1. Research direction
AI Systems on Heterogeneous Computing Infrastructure; optimize useful computational output through hardware-aware model routing, inference/LoRA co-serving, actor/verifier sharing, scheduling, placement and heterogeneous distributed inference. A public virtual hardware exhibition is a learning surface, not an actual cluster.

## 2. Evidence registry
| Hardware | Memory | Architecture / runtime | Evidence status | Experiment source |
|---|---|---|---|---|
| RTX 5090 | 32 GDDR7 | Blackwell / CUDA | Vendor verified; experimental setup secondary source only | [ref](https://www.chapterpal.com/s/i6t2h14v/deltaserve-host-agnostic-co-serving-of-inference-and-fine-tuning-for-llms) |
| A100 40GB | 40 HBM2 | Ampere / CUDA | Vendor verified; experimental setup secondary source only; form factor unspecified | [ref](https://www.chapterpal.com/s/i6t2h14v/deltaserve-host-agnostic-co-serving-of-inference-and-fine-tuning-for-llms) |
| AMD MI300X | 192 HBM3 | CDNA 3 / ROCm | Primary paper §V-A/Table III and vendor verified | [ref](https://arxiv.org/html/2603.12646v1) |
| RTX 3070 (README label) | 8 GiB available | Ampere / CUDA | Project README Table 1; memory available, not necessarily nominal capacity | [ref](https://github.com/OpenCPIL/prima.cpp) |
| RTX 2080 Ti | 11 GiB available | Turing / CUDA | Project README Table 1 | [ref](https://github.com/OpenCPIL/prima.cpp) |
| GTX 1080 Ti | 11 GB nominal (variant to verify) | Pascal / CUDA | Earlier-discussion candidate; paper testbed membership not reverified | [ref](https://github.com/OpenCPIL/prima.cpp) |
| RTX 3060 Laptop | 6 GB nominal (variant to verify) | Ampere / CUDA | Earlier-discussion candidate; paper testbed membership not reverified | [ref](https://github.com/OpenCPIL/prima.cpp) |
| RTX 4060 Ti (8GB) | 8 GB nominal (variant to verify) | Ada Lovelace / CUDA | Earlier-discussion candidate; paper testbed membership not reverified | [ref](https://github.com/OpenCPIL/prima.cpp) |
| RTX 3090 | 24 GB nominal (variant to verify) | Ampere / CUDA | Earlier-discussion candidate; paper testbed membership not reverified | [ref](https://github.com/OpenCPIL/prima.cpp) |
| RTX 4090 Laptop | 16 GB nominal (variant to verify) | Ada Lovelace / CUDA | Earlier-discussion candidate; paper testbed membership not reverified | [ref](https://github.com/OpenCPIL/prima.cpp) |

Manufacturer links: [5090](https://www.nvidia.com/en-us/geforce/graphics-cards/50-series/rtx-5090/), [A100](https://developer.nvidia.com/blog/nvidia-ampere-architecture-in-depth/), [MI300X](https://www.amd.com/en/products/accelerators/instinct/mi300/mi300x.html). DeltaServe exact testbed secondary only; MI300X original Table III confirmed; Prima.cpp README differs from version-specific research tables. Unknown fields stay unknown.

## 3. Hypotheses and experimental design
H1: SLO-aware admission of LoRA work can improve tuning goodput under bursty inference. H2: co-locating router and vLLM can avoid a dedicated accelerator if memory/quality/latency permit. H3: profiled device placement can beat equal layer allocation; communication may erase gains. H4: actor/verifier co-location can increase compute reuse at the expense of interference.

E001: inference-only vs naive sharing vs SLO-aware co-serving on one proposed RTX 5090; matched model/precision and identical request trace. Add separate vs shared actor/verifier. E002: 2→4→8 consumer devices, compare layer placement and PCIe/network overhead. E003: A100 scaling and MIG where supported. E004: ROCm MI300X router sharing and independent quality testing. E005: heterogeneous fleet placement, fault isolation, energy and cost. No hardware access assumed.

## 4. Experiment record template
```yaml
experiment_id: E001
status: proposed_not_run
gpu: {model: RTX_5090, count: 1, vram_gb: 32, form_factor: null}
host: {cpu: null, ram: null, storage: null, interconnect: null}
software: {driver: null, engine: null, commit: null}
workload: {model_revision: null, precision: null, trace: null, seed: null, concurrency: null}
slo: {ttft_ms: null, tpot_ms: null, allowed_violation_rate: null}
metrics: [ttft_p95, tpot_p95, e2e_p99, inference_goodput, tuning_tokens_s, slo_compliance, peak_vram, energy_j, quality]
artifacts: {logs: null, analysis: null, figure: null}
```

## 5. Mathematical framing and executable sanity check
Let x(w,g,t) be the allocation of workload w to device g at time t. Maximize weighted useful completed work less amortized cost and energy, subject to compute, VRAM, RAM, bandwidth, latency and quality constraints. Profile preemption, transfer overhead and memory separately.
```python
# Ideal weight-only capacity arithmetic; NOT a GPU benchmark.
for bits in (16, 8, 4):
    print(bits, 8_000_000_000 * bits / 8 / 1e9, "GB")
# Expected: 16, 8, 4; real use also includes KV cache, activations,
# optimizer/quantization metadata, allocator overhead, workspace.
```

## 6. Paper-reading protocol
Record title/version, source section, accelerator count/variant, CPU/RAM, interconnect, storage, model/precision, framework/driver versions, trace and seeds, warmup/repeats, baseline, metrics, uncertainty, failed runs, reproduction artifacts. Label source status: primary measured, project README, secondary, simulation, nominal vendor spec, proposed, unknown. Never infer hardware ownership from a paper author list.

## 7. Deliverables
[Article](article.md) · [Interactive geometry](index.html) · [Hardware JSON](hardware.json) · [SVG](architecture.svg). Next: verify DeltaServe primary setup, audit Prima.cpp version table, implement E001 when compute becomes available. No browser QA or physical benchmark performed.
