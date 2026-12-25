<div align="center">
  <h1>Organizational AGI: From Autonomous Agents to Self-Evolving Organizations</h1>

  <p>
    <a href="https://arxiv.org/abs/2612.31967"><img src="https://img.shields.io/badge/arXiv-2612.31967-b31b1b.svg" alt="arXiv"></a>
    <a href="https://huggingface.co/papers/2612.31967"><img src="https://img.shields.io/badge/Hugging%20Face-Papers-FFD21E?logo=huggingface&logoColor=000" alt="Hugging Face Papers"></a>
    <a href="https://noetixai.github.io/awesome-org-agi/assets/Organizational_AGI_HF_Daily_Intro.mp4"><img src="https://img.shields.io/badge/Video-Overview%20(2%3A41)-1f6feb" alt="Video Overview"></a>
    <a href="https://aix.wish2real.com/"><img src="https://img.shields.io/badge/AIX-Community-0F5C4E" alt="AIX Community"></a>
    <a href="PAPERS.md"><img src="https://img.shields.io/badge/Index-210%20Papers-13294B" alt="210 Papers"></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="MIT License"></a>
  </p>

  <p>
    <a href="https://arxiv.org/abs/2612.31967">arXiv</a> ·
    <a href="https://arxiv.org/pdf/2612.31967">PDF</a> ·
    <a href="https://huggingface.co/papers/2612.31967">Hugging Face</a> ·
    <a href="https://noetixai.github.io/awesome-org-agi/assets/Organizational_AGI_HF_Daily_Intro.mp4">Video (2:41)</a> ·
    <a href="PAPERS.md">Paper Index (210)</a> ·
    <a href="https://aix.wish2real.com/">AIX Community</a> ·
    <a href="#citation">BibTeX</a>
  </p>

  <p>
    Cheng Yang<sup>1,*</sup>, Youjin Wang<sup>1,*</sup>, Kun Liu<sup>1,*</sup>, Haiyuan Wan<sup>1,2</sup>, Xiang Liu<sup>1,3</sup>, Yufei Lu<sup>1</sup>,<br>
    Taiheng Pan<sup>1</sup>, Jieheng Zhang<sup>1</sup>, Xingguo Xu<sup>1,4</sup>, Xiao Sun<sup>5,†</sup>, Xiaoying Tang<sup>6,†</sup>, Jiaxuan Lu<sup>1,†</sup>
  </p>
  <p>
    <sup>1</sup><a href="https://github.com/NoetixAI">NoetixAI Research</a>, <a href="https://aix.wish2real.com/">AIX Community</a> &nbsp;
    <sup>2</sup>Tsinghua University &nbsp;
    <sup>3</sup>Sudo AI &nbsp;
    <sup>4</sup>Dalian University of Technology<br>
    <sup>5</sup>Shanghai Artificial Intelligence Laboratory &nbsp;
    <sup>6</sup>The Chinese University of Hong Kong, Shenzhen
  </p>
</div>

Official literature index and reading guide for **Organizational AGI: From Autonomous Agents to Self-Evolving Organizations** ([arXiv:2612.31967](https://arxiv.org/abs/2612.31967) · [Hugging Face Papers](https://huggingface.co/papers/2612.31967)).

Most current multi-agent frameworks wire prompted language models into fixed chat pipelines. These static pipelines work on short demonstrations, but break down over long-running projects: context drifts or disappears across sessions, unchecked edits to shared files or databases corrupt downstream steps, and replacing even one agent erases unwritten team habits. This survey studies **Organizational AGI**, shifting the unit of general capability from a standalone model to a persistent, self-evolving agent organization with explicit role contracts, versioned shared state, reusable collaboration rules, and permission gates.

<div align="center">
  <a href="https://noetixai.github.io/awesome-org-agi/assets/Organizational_AGI_HF_Daily_Intro.mp4">
    <img src="assets/video_poster.png" width="88%" alt="Watch the Organizational AGI video overview (2:41)">
  </a>
  <p>
    <sub>2:41 video overview · <a href="https://noetixai.github.io/awesome-org-agi/assets/Organizational_AGI_HF_Daily_Intro.mp4">Play in browser</a> · <a href="assets/Organizational_AGI_HF_Daily_Intro.mp4">MP4 in repository</a></sub>
  </p>
</div>

<p align="center">
  <img src="assets/overview.png" width="96%" alt="Transition from static multi-agent pipelines to self-evolving agent organizations">
</p>

## Core Framework

- **Five organizational work levels (`§3.1`)**: Separates static outputs (`U1`), self-contained tasks (`U2`), multi-step workflows (`U3`), temporary project teams (`U4`), and persistent agent organizations (`U5`). Unlike a temporary team that dissolves after one project, an organization at `U5` retains role authorities, shared operational state, and executable team rules across project cycles and member turnover.
- **Two-axis maturity model (`§3.2`)**: Evaluates organizational autonomy (`A0` to `A4`) separately from operational assurance (`R0` to `R4`), preventing unverified self-modification from being conflated with production reliability.
- **Cost-benefit self-evolution (`§3.3`)**: Structural edits to roles, communication graphs, or runtime rules are retained only when task gains outweigh added communication overhead and human review time.
- **Seven-dimensional evaluation (`§6.1`)**: Tracks functional coverage (`C`), organizational independence (`I`), turnover continuity (`T`), multi-run reliability (`Q`), policy security (`S`), net economics (`E`), and human oversight (`H`) without collapsing safety gates into scalar averages.

### Maturity Coordinates (`§3.2`)

| Organizational Autonomy (`A`) | Operational Assurance (`R`) |
| --- | --- |
| **A0 · Advisory assistance**: Humans execute all state-changing actions. | **R0 · Prototype trace**: Illustrative demos or selected run logs. |
| **A1 · Single-task execution**: One agent finishes a task with predefined stopping rules. | **R1 · Repeatable benchmark**: Versioned environments, tasks, and automated grading. |
| **A2 · Team coordination**: Multiple agents coordinate across one shared workflow. | **R2 · Realistic sandbox**: Permission boundaries and fault injection in controlled trials. |
| **A3 · Cross-workflow coordination**: Shared state and explicit handoffs link dependent workflows. | **R3 · Monitored deployment**: Live operation with incident logs and human intervention tracking. |
| **A4 · Structural self-evolution**: The organization revises roles, routing, or rules from past runs. | **R4 · Longitudinal resilience**: Sustained operation across domain shifts, updates, and member turnover. |

### Four Runtime Modules (`§4`)

| Module | Scope | Representative Works |
| --- | --- | --- |
| [Collective Cognition](PAPERS.md#2-collective-cognition) (`§4.1`) | Dependency-graph planning, three-tier shared memory, and multi-agent error recovery. | [ReAct](https://openreview.net/pdf?id=WE_vluYUL-X) · [MemGPT](https://arxiv.org/abs/2310.08560) · [G-Memory](https://papers.neurips.cc/paper_files/paper/2025/hash/136a45cd9b841bf785625709a19c6508-Abstract-Conference.html) · [COLLABMEM](https://aclanthology.org/2026.emnlp-main.1194/) |
| [Environment Execution](PAPERS.md#3-environment-execution) (`§4.2`) | Code repositories, terminals, MCP tool gateways, web browsers, desktop OS, and enterprise apps. | [SWE-agent](https://papers.nips.cc/paper_files/paper/2024/hash/5a7c947568c1b1328ccc5230172e1e7c-Abstract-Conference.html) · [OpenHands](https://proceedings.iclr.cc/paper_files/paper/2025/hash/a4b6ad6b48850c0c331d1259fc66a69c-Abstract-Conference.html) · [OSWorld](https://arxiv.org/abs/2404.07972) · [ToolSandbox](https://arxiv.org/abs/2408.04682) |
| [Organization Coordination](PAPERS.md#4-self-evolving-institutions) (`§4.3`) | Dynamic role assignment, adaptive communication graphs, schema-checked handoffs, and reusable rules. | [MetaGPT](https://arxiv.org/pdf/2308.00352) · [OpenDGO](https://arxiv.org/abs/2610.17143) · [PatchBoard](https://arxiv.org/abs/2605.29313) · [Relic](https://arxiv.org/abs/2609.32965) |
| [Safety Governance](PAPERS.md#5-safety-governance) (`§4.4`) | Role-scoped permissions, stateful call gates, sandbox checkpoint rollbacks, and human escalation. | [AgentDojo](https://doi.org/10.52202/079017-2636) · [DeltaBox](https://arxiv.org/abs/2605.22781) · [Sapien](https://arxiv.org/abs/2610.00797) · [AgentLeak](https://doi.org/10.1109/ACCESS.2026.3704541) |

## Benchmark Snapshot

### Within-Study Gains from Structural Adaptation (`§5.2`, Table 3)

| System | Adapted Component | Workload | Static Baseline | Adapted |
| --- | --- | --- | --- | --- |
| [DGM](https://arxiv.org/abs/2505.22954) | Codebase archive | SWE-bench Verified / Polyglot | 20.0% / 14.2% | 50.0% / 30.7% |
| [OpenDGO (GoAgent)](https://arxiv.org/abs/2610.17143) | Role communication graph | Six-domain parallel tasks | 54.5% | 69.3% |
| [EAT](https://arxiv.org/abs/2610.36848) | Team roles and shared workspace | FlashInfer (47 GPU kernels) | 1.00x | 1.20x (76.6%) |
| [Code as Orchestration](https://arxiv.org/abs/2612.03504) | Executable coordination script | FrontierScience-Research | 31.66% | 53.33% |
| [Roles with Rails (SERO)](https://aclanthology.org/2026.findings-emnlp.290/) | Contract-screened specialist roles | Unseen task role reuse (64 roles) | Fixed pool | 65.6% (42/64) |
| [Relic](https://arxiv.org/abs/2609.32965) | Runtime collaboration rules | Post-replacement transfer / 360 runs | 25.4% / 14.06% | 41.2% / 19.76% |
| [Sapien](https://arxiv.org/abs/2610.00797) | Stateful tool-call policy | AgentDojo hijack blocking | Static allowlist | 93%–95% |

### Enterprise and Long-Horizon Bottlenecks (`§5.1`, Table 2)

| Benchmark | Domain | Primary Result | Failure Mode |
| --- | --- | --- | --- |
| [PaperBench](https://proceedings.mlr.press/v267/starace25a.html) | ML research replication | 21.0% | End-to-end code and experiment reproduction breaks over long dependency chains. |
| [TheAgentCompany](https://arxiv.org/abs/2412.14161) | Simulated software company | 30.0% | Cross-application tool handoffs and colleague coordination stall mid-task. |
| [Spider 2.0](https://openreview.net/forum?id=XmProj9cPs) | Enterprise SQL workflows | 21.3% | Drops sharply from 91.2% on Spider 1.0 under multi-file project schemas. |
| [CRMArena-Pro](https://arxiv.org/abs/2505.18878) | Enterprise CRM operations | 35.0% (multi-turn) | Falls from 58.0% single-turn accuracy when state spans multi-turn dialogues. |
| [τ-bench](https://arxiv.org/abs/2406.12045) | Retail customer service | < 25.0% (8-run) | Single-trial pass rate (< 50.0%) drops by more than half under repeated trials. |
| [EnterpriseArena](https://arxiv.org/abs/2603.23638v2) | 132-month firm simulation | 16.0% survival | Compounding resource allocation errors collapse long-horizon firm operation. |

## Paper Index (210 References)

[`PAPERS.md`](PAPERS.md) indexes all **210 references** (`[1]` to `[210]`) from the survey across six mutually exclusive categories matching Table 11 (`24 + 36 + 56 + 39 + 29 + 26 = 210`).

| Category | Papers | Survey Section | Topics Covered |
| --- | ---: | --- | --- |
| [1. Institutional Foundations](PAPERS.md#1-institutional-foundations) | 24 | `§§1–3` | Classical multi-agent organizations, organizational memory, routines, turnover, capability levels |
| [2. Collective Cognition](PAPERS.md#2-collective-cognition) | 36 | `§4.1` | Search and adaptive planning, hierarchical and shared memory, reflection, skill transfer |
| [3. Environment Execution](PAPERS.md#3-environment-execution) | 56 | `§4.2` | Code and terminal harnesses, typed APIs, MCP servers, web browsers, desktop GUIs, enterprise apps |
| [4. Self-Evolving Institutions](PAPERS.md#4-self-evolving-institutions) | 39 | `§§3.3, 4.3, 5.2` | Role pipelines, shared handoff boards, routing and graph optimization, team and rule evolution |
| [5. Safety Governance](PAPERS.md#5-safety-governance) | 29 | `§4.4` | Zero-trust access, stateful policy engines, prompt injection, memory poisoning, sandbox rollback |
| [6. Organizational Evaluation](PAPERS.md#6-organizational-evaluation) | 26 | `§§5.1, 6` | Research and software suites, enterprise sandboxes, CRM, multi-month simulators, finance and law |

## Citation

If this survey or paper index is useful for your research, please cite:

```bibtex
@article{yang2026organizational,
  title={Organizational AGI: From Autonomous Agents to Self-Evolving Organizations},
  author={Yang, Cheng and Wang, Youjin and Liu, Kun and Wan, Haiyuan and Liu, Xiang and Lu, Yufei and Pan, Taiheng and Zhang, Jieheng and Xu, Xingguo and Sun, Xiao and Tang, Xiaoying and Lu, Jiaxuan},
  journal={arXiv preprint arXiv:2612.31967},
  year={2026},
  url={https://arxiv.org/abs/2612.31967}
}
```

## Community & Contributing

This repository is maintained by [NoetixAI Research](https://github.com/NoetixAI) and [AIX Community](https://aix.wish2real.com/).

- **Paper discussion**: Leave comments or questions on [Hugging Face Papers](https://huggingface.co/papers/2612.31967).
- **Research collaboration**: Visit [AIX Community](https://aix.wish2real.com/) for open research groups, engineering labs, and frontier agent projects.
- **Adding papers or code links**: See [CONTRIBUTING.md](CONTRIBUTING.md) to open an issue or pull request. Released under the [MIT License](LICENSE).
