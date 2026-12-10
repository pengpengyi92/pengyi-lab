# Reliable and Efficient Multi-Agent AI Systems on Heterogeneous Computing Infrastructure

**Research Statement — V10 Working Draft**

Pengyi Peng  
MBZUAI — Fall 2027

## 1. Problem Definition

**AI systems landscape.** I am interested in the AI research and engineering stack, from foundation-model pre-training, post-training and weight adaptation to agent systems and harnesses, inference serving and computing infrastructure. Agent harnesses organise planning, memory, tool use and verification around model capabilities. Serving engines such as vLLM and SGLang manage inference through scheduling, batching and KV-cache management, while CPUs, GPUs, memory and interconnects provide the underlying resources. My initial research focuses on the interaction between multi-agent systems and AI infrastructure.

**Research problem.** Coding agents such as Codex and Claude Code illustrate how foundation models and task-specific harnesses can support software engineering; agents also have applications across scientific and industrial domains. Multi-agent collaboration offers a further direction for complex tasks. The open question is how to construct more reliable and efficient multi-agent AI systems. Reliability concerns correct, evidence-grounded and robust task completion; efficiency concerns latency, useful throughput and resource cost. Benchmarks should evaluate both at the end-to-end task level. However, these performance metrics do not always improve together. For example, additional verification may reduce errors but increase latency and resource contention; correlated errors may limit its value. Effective routing and deterministic checks may improve both. It is therefore important to formulate a general performance function that captures reliability and efficiency and supports scenario-specific optimisation.

**Multi-agent research directions.** Guo et al. \[22\] classify LLM-based multi-agent systems by their environment interface, agent profiling, communication and capability acquisition. These dimensions motivate studies of task interaction, role assignment, collaboration structures and feedback-driven adaptation, including memory, tool learning and verification. The proposed research investigates how these design choices interact with execution resources rather than assuming collaboration alone improves performance.

**Heterogeneous computing and WRP.** Chen et al. \[1\] distinguish Workload (task and request characteristics), Router (request dispatch and model selection) and Pool (serving resources and their organisation). A pool may include different GPU types, CPU support, memory and cache topologies. For a fixed workload and routing decision rule, how should pool placement and role eligibility be designed to improve reliability and efficiency under matched resource constraints? The initial actor–verifier study compares shared and role-isolated replicas with fixed models, workflow, tools and mandatory checks. Subsequent controlled studies examine verification and collaboration policies and their interaction with serving. The specific empirical gap is the conditions under which these coupled choices improve task-level performance; the literature review will refine its novelty.

My mathematics training at the University of Reading (First Class Honours), MSc in Complex Systems Modelling at King’s College London, Python/SQL experience and banking work motivate an evidence-grounded research setting. Public financial disclosures provide auditable numerical claims constrained by reporting period, currency, unit and source. Financial reasoning and financial statement verification serve as initial evaluation environments rather than limits on the programme’s scientific scope.

**Proposed supervision.** My proposed co-supervisors are Professor Steve Liu, Professor Xiuying Chen and Professor Min Xu, subject to their agreement, supervisory eligibility and university approval. Professor Liu’s work on intelligent computing and resource allocation \[13\], Professor Chen’s on reasoning, faithfulness and tool learning \[14\], and Professor Xu’s on AI for Science \[19\] offer complementary perspectives for investigating algorithmic reliability and system-level efficiency.

## 2. Literature Review

**Application-aware serving.** The Workload–Router–Pool architecture \[1\] organises inference around workload characteristics, routing and serving resources. Parrot \[2\] exposes semantic dependencies; Preble \[3\] balances KV-cache reuse and computational load; DistServe \[4\] motivates latency-constrained goodput through prefill/decode disaggregation. Agentix \[5\] exploits agent program structure. These works motivate dependency-aware serving but do not establish the outcome of the proposed matched actor–verifier comparison.

**Heterogeneous execution.** Prima.cpp \[6\] studies memory-aware inference across heterogeneous devices, while CASS \[11\] motivates kernel portability across architectures. Neither establishes cross-vendor tensor-parallel compatibility for the proposed workload. Within-vendor comparisons and independent CUDA/ROCm replications will therefore precede any mixed-endpoint extension, with explicit accounting for network and orchestration costs. Device access remains subject to MBZUAI’s resource allocation policies \[12\].

**Trustworthy agent systems.** DyFlow \[7\] studies adaptive reasoning workflows; chain-of-thought compression \[8\] and SciTrace \[9\] motivate controlled reasoning and trajectory-level assessment. InfoQA \[15\] connects single-pass reasoning limits to task decomposition; CopyGen \[16\] addresses exact evidence reproduction; the tool-learning stability study \[17\] motivates robustness tests under changing tasks and conditions. EnterpriseArena \[18\] motivates evaluation of downstream resource-constrained decisions. The proposed work links these algorithmic concerns to serving policies, while distinguishing operational verification from independent outcome evaluation.

## 3. Proposed Research and Methods

**End-to-end performance framework.** Let $D$ denote a workload and $\boldsymbol{c}$ the experimental context (including offered load, document complexity and hardware topology). Define model, agent/harness, tool, serving and verification configurations as $x,y,z,w,v$, respectively. The system response is a multidimensional mapping, not an assumed universal performance law:

$$\boldsymbol{P}_{D}=\mathcal{F}_{D}(x,y,z,w,v;\boldsymbol{c})
=\bigl(A,F,R,K,E,L_{95},G,C,M\bigr).$$

Here $A$ is task accuracy, $F$ evidence fidelity, $R$ robustness under specified perturbations, $K$ answer coverage, $E$ severe-error rate, $L_{95}$ all-terminal 95th-percentile latency, $G$ deadline-constrained correct goodput, $C$ allocated GPU-hours per correct task, and $M$ peak per-device memory. Task correctness and evidence fidelity are assessed independently of the tested verifier. Let $T_i$ be task latency, $I_i$ indicate correctness, and $N$ be the number of offered tasks. For deadline $\tau$, observation time $T_{\mathrm{obs}}$ and total allocated GPU-hours $H_{\mathrm{GPU}}$,

$$A=\frac{1}{N}\sum_{i=1}^{N} I_i,\qquad
 G=\frac{\sum_{i=1}^{N} I_i\,\mathbf{1}\{T_i\leq\tau\}}{T_{\mathrm{obs}}},\qquad
 C=\frac{H_{\mathrm{GPU}}}{\sum_{i=1}^{N} I_i}.$$

Abstentions are excluded from the correct-task numerator; $C$ is infinite if no task is correct. Coverage and severe-error rates are reported separately to avoid rewarding indiscriminate abstention.

**Study 1: Resource placement.** Fix a 7–8B BF16 checkpoint, task graph, prompts, tools, mandatory checks and offered traces. Compare two identical H100 replicas with shared role eligibility against one actor-only and one verifier-only replica; repeat independently on two MI300X devices if approved. Begin with CPU validation and a four GPU-hour calibration. Eighteen paired-policy trials per vendor reserve 18 GPU-hours, including six measured GPU-hours; the wider two-platform exploration has a provisional 80 allocated GPU-hour ceiling. Planning latency estimates of $8$, $24$ and $87$ s for light, base and stress workloads are not observations. Record time to first token, time per output token, queueing, KV-cache utilisation, batching and memory. A mixed-vendor endpoint study requires separate calibration and approval.

**Studies 2–3: Verification and joint optimisation.** With infrastructure fixed, compare mandatory fixed checks against risk-adaptive verification calibrated only on development data. Subsequently estimate infrastructure–verification interactions and evaluate joint scheduling. For a feasible configuration $\boldsymbol{u}=(x,y,z,w,v)$ in configuration space $\mathcal{U}$, consider

$$\begin{aligned}
\min_{\boldsymbol{u}\in\mathcal{U}}\quad & C(\boldsymbol{u}) \\
\text{subject to}\quad & A(\boldsymbol{u})\geq a_0,\quad F(\boldsymbol{u})\geq f_0,\quad R(\boldsymbol{u})\geq r_0,\quad K(\boldsymbol{u})\geq k_0,\\
& E(\boldsymbol{u})\leq e_0,\quad L_{95}(\boldsymbol{u})\leq \ell_0,\quad M(\boldsymbol{u})\leq m_0.
\end{aligned}$$

The thresholds are predeclared for each workload and hardware setting. Pareto analysis will compare non-dominated reliability–efficiency configurations rather than presume a monotonic trade-off. Later controlled studies may vary planning, memory, tool learning or model selection.

**Financial reasoning and verified output.** Financial analysis requires accurate reproduction of reported figures and supporting evidence, yet copying itself can fail even when the source span is available, as shown by Professor Chen’s co-authored CopyGen study \[16\]. Complementary work co-authored by Professor Liu, including FinReporting \[10\], FinAuditing \[20\] and NumTrace \[21\], highlights the need for constrained verification, accounting-taxonomy alignment and numerical provenance. Public filings therefore provide a structured testbed for model capability, agent reliability and computational efficiency. The initial workload covers filing acquisition, exact evidence extraction, canonical field mapping, period/currency/unit normalisation and deterministic revenue-growth checks. Exact copying alone does not guarantee correct semantic selection: a figure may be copied faithfully from the wrong reporting period, account or entity. Outputs retain original evidence and provenance, or abstain when support is insufficient. Independently adjudicated gold records and held-out filings support separate evaluation of exact copying, semantic binding, numerical reasoning and evidence fidelity. After the fixed-model studies, these materials could also support controlled model adaptation or supervised fine-tuning, compared with decoding-time constraints and harness-level verification under matched evaluation. Paired traces, randomised run order and uncertainty estimates distinguish fixed-call replay from live closed-loop execution. Expected contributions are a reproducible workload and harness, a characterisation of placement and verification trade-offs, and improved policies only where supported by evidence.

## 4. Study Timeline

**Overall research and publication plan.** Throughout all four years, I aim to sustain a pipeline of distinct manuscripts: in preparation; completed and ready for submission (including arXiv preprints where permitted); and submitted or under review. I aim to write, submit, revise and pursue publication every year, subject to research quality and peer-review outcomes.

**Year 1: Literature foundations and initial research.** Alongside coursework and qualifying requirements, conduct extensive reviews of multi-agent systems, guided by Guo et al. [22] (environment interaction, profiling, communication and capability acquisition), and AI infrastructure, guided by the Workload–Router–Pool framework [1]. Map open problems and formulate testable questions; reproduce baselines, undertake the initial placement experiments subject to resource access, and write and submit original research.

**Year 2: Deepening and exploratory expansion.** Extend both research tracks and the adaptive-verification study in response to earlier experimental findings, submission feedback and academic developments. Broaden literature reviews to inference, pre-training, post-training, model training and model-weight adaptation and editing. Identify feasible extensions, complete candidacy requirements and continue manuscript preparation, submission and revision.

**Year 3: Research consolidation and collaborative synthesis.** Build on the first two years to publish new work in established research directions, including infrastructure–verification interactions and joint optimisation. Seek collaboration on a survey synthesising accumulated literature, tracing research traditions, comparing methods and identifying emerging directions and open questions.

**Year 4: Continued research and career development.** Advance research informed by the survey and earlier publications, while continuing manuscript writing, submission, revision and publication. Consolidate findings and limitations, complete the dissertation and defence, and prepare for industry research or further academic research. Maintain reproducible artefacts and responsible compute accounting throughout.

## 5. References

[1] Chen, H., et al. (2026). The Workload-Router-Pool Architecture for LLM Inference Optimization: A Vision Paper from the vLLM Semantic Router Project. [arXiv:2603.21354](https://arxiv.org/abs/2603.21354).

[2] Lin, C., et al. (2024). Parrot: Efficient Serving of LLM-based Applications with Semantic Variable. *OSDI*, 929–945.

[3] Srivatsa, V., et al. (2025). Preble: Efficient Distributed Prompt Scheduling for LLM Serving. *ICLR*; [arXiv:2407.00023](https://arxiv.org/abs/2407.00023).

[4] Zhong, Y., et al. (2024). DistServe: Disaggregating Prefill and Decoding for Goodput-optimized Large Language Model Serving. *OSDI*.

[5] Luo, M., et al. (2026). Agentix: An Efficient Serving Engine for LLM Agents as General Programs. *NSDI*, 2443–2459.

[6] Li, Z., et al. (2026). Prima.cpp: Fast 30–70B LLM Inference on Heterogeneous and Low-Resource Home Clusters. *ICLR*.

[7] Wang, Y., et al. (2025). DyFlow: Dynamic Workflow Framework for Agentic Reasoning. *NeurIPS*; [arXiv:2509.26062](https://arxiv.org/abs/2509.26062).

[8] Zeng, L., et al. (2026). Shorter, but Still Trustworthy? An Empirical Study of Chain-of-Thought Compression. *COLM*; [arXiv:2604.04120](https://arxiv.org/abs/2604.04120).

[9] Swaminathan, T., et al. (2026). SciTrace: Trajectory-Aware Safety Reasoning for Scientific Discovery Agents. *Findings of EMNLP*, 31988–32010.

[10] Zhang, F., et al. (2026). FinReporting: An Agentic Workflow for Localized Reporting of Cross-Jurisdiction Financial Disclosures. *ACL System Demonstrations*, 728–735. [ACL Anthology](https://aclanthology.org/2026.acl-demo.71/).

[11] Heakl, A., et al. (2026). CASS. <https://ahmedheakl.github.io/CASS/>.

[12] MBZUAI. Research Computing. <https://mbzuai.ac.ae/research/research-computing> (accessed 10 December 2026).

[13] MBZUAI. Steve Liu, faculty profile. [MBZUAI Faculty Directory](https://mbzuai.ac.ae/academics/faculty-directory/steve-liu).

[14] MBZUAI. Xiuying Chen, faculty profile. [MBZUAI Faculty Directory](https://mbzuai.ac.ae/academics/faculty-directory/xiuying-chen).

[15] Wan, K., et al. (2025). A Fano-Style Accuracy Upper Bound for LLM Single-Pass Reasoning in Multi-Hop QA. [arXiv:2509.21199](https://arxiv.org/abs/2509.21199).

[16] Zhang, J., et al. (2026). When Copying Is Hard: Copy-Constrained Decoding for Exact Span Reproduction. *NeurIPS*; [arXiv:2610.28393](https://arxiv.org/abs/2610.28393).

[17] Huang, C., et al. (2026). What Affects the Stability of Tool Learning? An Empirical Study on the Robustness of Tool Learning Frameworks. *IJCAI*, 136–144. [doi:10.24963/ijcai.2026/16](https://doi.org/10.24963/ijcai.2026/16).

[18] Han, Y., et al. (2026). Can LLM Agents Be CFOs? Benchmarking Long-Horizon Resource Allocation in an Uncertain Enterprise Environment. [arXiv:2603.23638v2](https://arxiv.org/abs/2603.23638v2).


[19] MBZUAI. Min Xu, faculty profile. [MBZUAI Faculty Directory](https://mbzuai.ac.ae/academics/faculty-directory/min-xu).

[20] Wang, Y., et al. (2026). FinAuditing: A Financial Taxonomy-Structured Multi-Document Benchmark for Evaluating LLMs. *SIGIR Resource Track*; [arXiv:2510.08886v3](https://arxiv.org/abs/2510.08886v3).

[21] Zhu, T., White, M., Liu, X., and Liu, X.-Y. (2026). NumTrace: Auditing the Number Provenance of Financial Analyst Agents. [arXiv:2610.34887](https://arxiv.org/abs/2610.34887).

[22] Guo, T., Chen, X., et al. (2024). Large Language Model Based Multi-agents: A Survey of Progress and Challenges. *IJCAI*, 8048–8057. [doi:10.24963/ijcai.2024/890](https://doi.org/10.24963/ijcai.2024/890).