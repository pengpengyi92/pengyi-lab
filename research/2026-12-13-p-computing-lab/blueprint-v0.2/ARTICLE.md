# P Computing Lab — From Papers to an Explorable 3D Research World
Timestamp: 2026-12-13T06:10:14+08:00
Version: 0.2 · Project proposal, not a completed game.

![Figure 01 — Research world architecture](FIGURE_01_RESEARCH_WORLD.svg)

P Computing Lab extends the existing virtual hardware gallery into an educational scientific world. The orange tabby smallG cat explores a fictional Shenzhen-inspired research tower, a GPU gallery, research offices, data center and embedded AI robots. The project is not a real supercomputer, nor is it affiliated with Ping An. 

The core contribution is a data-driven connection between academic papers and their experimental configurations. Every reviewed paper can become a new exhibit with an original paper link, authors, version, software, workload, hardware inventory, architecture, results and limitations. Visitors can inspect a paper-specific virtual setup without claiming that the project possesses the underlying equipment. Unknown values remain unknown; manufacturer specifications, paper-reported experiments, simulation and original reproduction are separate evidence classes.

The research organization follows Workload → Router → Resource Pool → Physical Infrastructure → Scientific Research Output. Candidate directions include resource sharing between inference and tuning, heterogeneous device placement, actor/verifier co-location and useful computation per joule or dollar. The initial RTX 5090, A100 40GB and MI300X exhibits are educational; exact paper configurations and manufacturer details must be checked before promotion to verified status.

The first deliverable is a playable browser MVP with a cat, three distinct inspectable accelerator models, a data center, an AI robot, paper gallery, accessible navigation and audio. Subsequent development expands the research simulator and daily paper ingestion. No physical experiments, browser implementation or new site deployment are claimed by this blueprint.

## Development specification
[Full CODEX.md](CODEX.md) · [Super Notebook](SUPER_NOTEBOOK.md) · [Editable architecture SVG](FIGURE_01_RESEARCH_WORLD.svg).

The proposal builds on the [existing v0.1 project](https://github.com/pengpengyi92/pengyi-lab/tree/main/research/2026-12-13-p-computing-lab). The next implementation should preserve existing artifacts and test a playable MVP before expanding the world.
