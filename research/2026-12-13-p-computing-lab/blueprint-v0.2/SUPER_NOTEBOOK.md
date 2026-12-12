# Super Notebook — P Computing Lab: 3D Scientific Research World V0.2
Timestamp: 2026-12-13T06:10:14+08:00
Research direction: AI Systems on Heterogeneous Computing Infrastructure
Status: design and developer handoff; no new gameplay or experiments claimed.

![Figure 01 — Data-driven research world](FIGURE_01_RESEARCH_WORLD.svg)

## 1. Design decision
Treat the lab as an evolving research world, not a decorative museum. smallG cat navigates a fictional tower, rooms and racks. An inspectable exhibit references hardware IDs and academic evidence. A paper entry automatically generates its gallery card and setup entry. The public project must not disclose private research or imply real ownership, affiliation, or remote access.

## 2. Research asset graph
Paper → experiment(s) → hardware IDs → 3D exhibits; experiment → software, workload, metrics, evidence; paper → notebooks, article, figure, code. A stable ID and versioned schema permit daily growth. Missing primary evidence is explicitly marked; do not convert a paper-reported result into our own result.

## 3. Experimental method
Hypothesis: hardware-aware allocation can increase useful work per unit of compute, subject to latency, quality, energy and cost constraints. Define x(w,g,t) as placement/allocation; optimize weighted useful inference goodput and fine-tuning progress minus energy/cost under compute, memory, network and SLO constraints. Compare inference-only, naive co-serving and adaptive co-serving with identical traces and matched resource budgets. Log TTFT, TPOT, P95/P99, goodput, fine-tuning throughput, SLO violations, VRAM and quality. No GPU experiment run.

## 4. Proposed ingestion contract
paper.json identifies the source, version, paper links, experiments and research artifacts; experiment_config.json identifies hardware, host, interconnect, drivers, software, workload, baselines, metrics and evidence. Keep one or multiple configs per paper. Use an explicit unknown placeholder when unavailable. A daily ingestion command validates IDs, URLs, evidence labels and duplicates; tests verify automatic gallery update.

## 5. Example capacity arithmetic (not a benchmark)
8B parameters × 16 bits / 8 = 16 GB ideal weight-only storage; at 8 bits = 8 GB; at 4 bits = 4 GB. Runtime memory includes KV cache, activations, allocator and workspace. Multi-GPU aggregate memory is not automatically one address space. No throughput inferred.

## 6. Milestones
P1 playable lobby, GPU/data-center/paper gallery, smallG cat, distinct 5090/A100/MI300X models, inspection, map, robot, audio and a paper-specific setup. P2 infrastructure galleries and offices. P3 research simulations and data import. P4 embedded AI and research missions. P5 contribution and publication workflows. Browser tests and source audit before calling P1 complete.

## 7. Related artifacts
[Article](ARTICLE.md) · [Figure/SVG](FIGURE_01_RESEARCH_WORLD.svg) · [Standalone Codex handoff](CODEX.md).

## Appendix — Complete CODEX.md
# P Computing Lab — CODEX.md
Version: 0.2 | Timestamp: 2026-12-13T06:10:14+08:00
Research: AI Systems on Heterogeneous Computing Infrastructure
Repository: https://github.com/pengpengyi92/pengyi-lab
Existing project: research/2026-12-13-p-computing-lab/

## 1. Mission
Build a playable, browser-based, open-source 3D scientific research world, not a static mockup. The player is smallG cat, a friendly orange tabby. Explore computing hardware, virtual data centers, embedded AI robots, research offices and paper-specific experimental setups. The world is data-driven: adding a paper or hardware record should create or update its exhibit without modifying scene code. Keep prior research artifacts intact.

The tower is fictional and inspired by the silhouette of Shenzhen's Ping An Finance Centre. Do not imply ownership of real hardware, real access to a supercomputer, or affiliation with Ping An or any research institution. All public content must be suitable for publication.

## 2. World and building
Create a glass-and-metal skyscraper with a Shenzhen-inspired city scene, entrance, day/night lighting, research lobby, elevators and observation deck. Use modular rooms and lazy-loaded floors.
- B2: power and cooling
- B1: storage and network
- F01: lobby and reception
- F02: GPU hardware gallery
- F03: CPU and memory gallery
- F04: server hardware gallery
- F05: data center
- F06: physical infrastructure lab
- F07: resource pool lab
- F08: router and scheduling lab
- F09: workload lab
- F10: agent collaboration lab
- F11: heterogeneous computing research lab
- F12: paper and scientific output gallery
- F13: research offices and meeting rooms
- Roof: observation deck
MVP: lobby, GPU gallery, data center and a compact paper gallery with at least one paper-specific setup.

## 3. smallG cat and navigation
Implement a small orange tabby with idle, walking, running, jumping, sitting, tail animation, inspection and computer interaction. Third-person follow camera, orbit inspection, collision detection and accessible interaction prompts. Desktop: WASD, mouse, Shift, Space, E to interact, F to inspect, M for map, Esc to exit. Mobile: joystick, camera drag, interaction and jump buttons. Provide floor map, minimap, current location, searchable exhibit markers, elevator and optional fast travel. No mandatory quests. Add local research passport: discoveries, visited rooms, papers and optional missions.

## 4. Hardware gallery
Initial GPU exhibits: RTX 5090, A100 40GB, AMD MI300X. Expand to GTX 1080 Ti, RTX 2080 Ti, 3060, 3070, 3090, 4060 Ti, 4090; V100, A100 80GB, H100, H200, B200; Radeon RX 7900 XTX, MI250X, MI325X; TPU, Gaudi, Ascend, Apple Silicon and FPGA later.
Distinguish desktop cards, laptop modules, PCIe, SXM, OAM and SoC. Build original or properly licensed GLB/GLTF models from manufacturer references. Include PCB, package, memory, heatsink, fans and connectors where applicable; never use a generic fan card for an SXM/OAM module. Provide rotate, zoom, front/back inspection, cooler toggle, schematic exploded view and labeled components. Record exact variant and model accuracy; label approximations. Do not claim CAD accuracy without measurements.

Add CPU gallery (Xeon, Core, EPYC, Ryzen, ARM, Apple Silicon), memory gallery (DDR4/5, GDDR6/7, HBM2/3/3E), storage gallery (HDD, SATA/NVMe SSD, NAS, distributed/object storage), network gallery (Ethernet, InfiniBand, PCIe, NVLink/NVSwitch, Infinity Fabric). Explain compute, bandwidth, latency, capacity, power and actual use cases.

## 5. Hardware data
Use hardware.json or one JSON per hardware ID. Validate schema. Required fields:
    id, manufacturer, product_name, category, exact_variant,
    release_date, architecture, form_factor, gpu_count_if_module,
    memory_capacity_gb, memory_type, memory_bandwidth,
    cores_or_compute_units, precision_support, peak_compute_by_precision,
    power_rating_w, interconnect, software_ecosystem, frameworks,
    use_cases, manufacturer_source_url, source_checked_at,
    model_asset, model_accuracy_status, asset_license, evidence_status
Unknown fields must be null. Verify specifications against manufacturer sources, with units and variant; distinguish nominal specs, measured results, simulation and proposed configurations.
Seed examples: RTX 5090 32GB GDDR7/Blackwell/CUDA; A100 40GB HBM2/Ampere/CUDA (form factor separately verified); MI300X 192GB HBM3/CDNA 3/ROCm. Recheck before labeling verified.

## 6. Virtual data center
Create hot/cold aisles, rack-mounted GPU/CPU/storage servers, switches, cables, PDUs, fans, cooling, indicator lights, monitoring panels and maintenance robots. Inspect racks, individual server units, internal components, topology, attached workloads and power/cooling. Provide proposed virtual configurations: single 5090; 2/4/8 consumer GPUs; 4 A100 40GB; 8 H100; MI300X; mixed NVIDIA/AMD; GPU/CPU/Apple/edge cluster. These are illustrative unless a paper explicitly verifies a configuration. Aggregate VRAM is not automatically unified memory; verify link compatibility, power, cooling and host constraints.

## 7. Embedded AI robots and research offices
Create GPU, infrastructure, workload, router, resource-pool, research and maintenance robots. Each has a role, location, movement, dialogue, context-aware explanation and relevant source links. MVP uses a local curated knowledge base and scripted dialogue; no API key needed. Advanced optional RAG/LLM dialogue must use a secure backend, explicit configuration, citations and clear fallback. Never expose API keys or send private research data to external services without permission.
Offices contain desks, multiple computers, GPU workstations, notebooks, whiteboards, equations, meeting rooms, terminals, charts, topology and research dashboards. Let the cat sit beside and interact with a computer. Use local educational sample data; label simulated screens.

## 8. Research architecture
Workload → Router → Resource Pool → Physical Infrastructure → Scientific Research Output. Implement each as a physical room and an interactive visualization.
Workloads: inference, training, LoRA, actor/verifier, agents, embeddings/RAG, RL, scientific computing, optimization, quant research and backtesting. Record model, parameters, precision, token lengths, batch, concurrency, resource requirements, quality and latency requirements.
Router: model/semantic routing, admission, queue, load balancing, batching, priorities, preemption, topology-aware placement, SLO-aware scheduling and offline RL research. Visualize requests flowing from workload to device.
Pool: GPU, CPU, RAM/VRAM, storage, network, edge devices. Label all telemetry as simulated or measured; record utilization, queue, bandwidth, temperature, power and cost assumptions.

## 9. Research demonstrations
Build a deterministic educational scheduler simulation with seed and adjustable arrivals, token lengths, device memory, workload priority and SLO. Compare inference-only, naive co-serving and adaptive co-serving. Add or preempt low-priority LoRA when appropriate. Show inference TTFT/TPOT, P95/P99, useful goodput, fine-tuning throughput, VRAM, SLO violations and quality constraints. Idle GPU compute alone does not establish safe co-location; account for memory, interference and overhead. Clearly label simulation, not benchmark.
Proposed experiments:
- E001: single RTX 5090 inference + LoRA
- E002: 2–8 consumer GPUs, placement and communication
- E003: multi-A100 distributed inference
- E004: MI300X router co-location and ROCm
- E005: mixed NVIDIA/AMD resource pool
- E006: actor/verifier shared vs separate
- E007: low-resource heterogeneous distributed inference
All start PROPOSED_NOT_RUN. Actual results require raw logs, environment, code revision, repeatable methodology and evidence.

## 10. Daily Paper Gallery and Experimental Setup Rooms
This is a core feature, not an optional static page. Add a paper through data files; automatically generate a searchable gallery card, source link, associated hardware exhibits and an enterable setup room or explicit unknown-configuration placeholder. The visitor can read the paper, click its DOI/arXiv/publisher URL, open code, inspect hardware, view architecture, workload, software stack, methods, results, limitations and our notes. Link to original sources instead of redistributing restricted PDFs.
Use papers/<id>/paper.json and papers/<id>/experiment_config.json, with stable IDs and references to the hardware registry. Support several experiments per paper, multiple GPU types and distinct paper versions.
Paper fields:
    id, title, authors, institutions, publication_date, added_at,
    venue, version, paper_url, doi, code_url, abstract_summary,
    tags, experiment_ids, notebook_url, article_url, figure_url,
    source_section, evidence_status, reproduction_status
Experiment fields:
    id, paper_id, version, source_section, evidence_status,
    status, gpu_devices[{hardware_id,count,variant,vram_per_gpu}],
    cpu, ram, storage, interconnect, network_topology,
    os, driver, cuda, rocm, pytorch, vllm, sglang, code_revision,
    model, model_revision, parameters, precision, dataset,
    batch_size, concurrency, request_trace, seeds, warmup, repetitions,
    baselines, metrics, quality, limitations, raw_logs_url
Metrics include throughput, goodput, TTFT, TPOT, P50/P95/P99, peak VRAM, SLO compliance, power, energy and cost with units and conditions.
Seed references: DeltaServe, 98× Faster LLM Routing Without a Dedicated GPU, Prima.cpp. Re-audit primary paper sections and version-specific tables; preserve uncertainty from existing registry. Never infer equipment ownership or make up missing configs. Separate paper-reported, vendor-nominal, secondary, simulated, proposed and reproduced evidence.
Daily ingestion: provide a documented CLI or import workflow with validation, duplicate detection, date/version indexing and a gallery refresh. Adding a valid record must not require rebuilding individual scenes. No fabricated daily papers; no external automation unless configured. Include calendar/timeline, tags, search and research passport.

## 11. Scientific output gallery
Link our Super Notebooks, articles, SVG figures, code, proposals, benchmarks and papers. Provide hypothesis, method, setup, results, limitations and reproduction instructions. Distinguish external published results from our proposals, simulation and completed reproductions. Connect P Computing Lab, P-Compute, PINF, PAI, P-Quant, P-University and existing research repositories via links, not copied private content. Research direction: heterogeneous systems, distributed inference/training, KV cache, CPU/GPU cooperation, CUDA/ROCm, actor/verifier, scheduling, computational capital utilization, energy and cost.

## 12. Audio and visual direction
Premium modern scientific institute; glass, brushed metal, industrial racks, warm offices, cool data center lighting, readable UI. Audio: room-specific fan hum, cooling, city/wind, elevator, footsteps, meows, landing, keyboard, robot greeting and inspection cues. Spatial attenuation, separate master/ambient/SFX/music volume, mute and reduced-motion option. Audio starts only after user gesture. Original/procedural/licensed assets only. Avoid excessive sound or visual clutter.

## 13. Technical implementation
Inspect repository first; preserve current v0.1 HTML gallery and research files. Suggested stack: TypeScript, React, Vite, Three.js, React Three Fiber, Drei, Zustand, optional Rapier. Use static frontend by default; optional backend only for live AI. Modular structure: src/world, rooms, characters, hardware, research, simulation, interactions, navigation, audio, ui, data; public/models, textures, sounds, figures; research/papers, experiments, notebooks, articles; docs, tests.
Use instancing for racks, compressed assets, lazy-loading, LOD, configurable graphics, mobile support and lightweight 2D fallback. Keep hardware/paper IDs stable, schema versioned, test fixtures deterministic. Support static hosting and correct base paths. No secrets, trackers, compulsory accounts or payments. Do not modify unrelated repositories or relicense existing content.

## 14. Delivery phases
P1 playable MVP: lobby, GPU gallery, data center, paper gallery, smallG cat controls and collision, three distinct GPU models, inspect mode, one robot, sound controls, map, mobile input, paper links and at least one evidence-linked setup room.
P2 infrastructure: CPU/RAM/storage/network/server galleries, elevators, offices and more models.
P3 research: WRP rooms, interactive simulation, paper-to-setup mapping and multi-experiment data import.
P4 embedded AI: more robots, optional secure RAG, missions and output gallery.
P5 public platform: contribution schemas, documentation, licensing register, public deployment instructions and scalable daily ingestion. Deliver P1 first and build incrementally.

## 15. Acceptance and GitHub delivery
Run install, lint, typecheck, unit tests, production build and actual browser smoke tests if available. Test keyboard/touch movement, collisions, navigation, inspection/zoom, manufacturer and paper links, audio mute, fallback, and adding a valid paper JSON without scene edits. Verify three models are distinct, unknown configs visible, all simulated values labeled, and no secrets or broken assets. Measure performance instead of inventing FPS. Preserve prior files.
Deliver README, CODEX.md, CHANGELOG, CONTRIBUTING, schemas, seed data, asset/source/license ledger, architecture SVG, Super Notebook, article, source code, tests and build report. Document commands, browser-tested features, limitations, remaining work and commit IDs. Use a license for new original code only with owner approval. Do not publish or deploy automatically outside the requested scope.
Start by inspecting the existing repository; implement and test P1. Do not report a feature as complete merely because code was written.

