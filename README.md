# Akshat Valse

Undergraduate researcher in the Honors Program at Iowa State University (B.S. expected May 2028; Statistics, Mathematics, Computer Science, and Data Science).

My research sits at the intersection of applied probability and the systems that run machine learning, spanning LLM serving dynamics, stochastic sampling, and numerical stability of learned PDE solvers. I focus on connecting mathematical guarantees to reproducible implementations checked against exact references.

I also run research and engineering workflows with coordinated AI agents (parallel specialization paired with automated verification and reproducible pipelines, from problem formulation through implementation and testing).

**[akshatvalse.com](https://akshatvalse.com)** is the home for detailed project write-ups, interactive simulations, and my **[CV](https://akshatvalse.com/cv)**; this GitHub holds the code, experiment artifacts, and public overviews. Joint manuscripts stay private until submission.

### Current research

**[Inside the Trap: A Renewal Law for Prefix-Cache Collapse in LLM Agent Serving](https://akshatvalse.com/research/inside-the-trap)** ([arXiv:2611.08902](https://arxiv.org/abs/2611.08902) | [code & data](https://github.com/AkshatValse/surviving-llm-stampede))
Agentic workloads re-send growing prefixes on every turn, relying on GPU KV-cache hits to stay fast. While sessions wait on tools, a burst of new traffic can evict the shared prefix and push the serving engine into a metastable trap where every turn misses and the backlog stops draining at loads it previously handled. In paired tests across two engines (SGLang and vLLM), two GPUs (A100 and H200), and two models, a 200-session burst left the engine at zero cache hits through the end of all 30 burst runs, every matched no-burst run stayed healthy, and a session cap prevented the trap in all 30 capped runs. We prove a renewal law for the trapped server, validate it against 57 stuck runs and blind tests, and show a session cap rescues 9 of 9 established traps without shedding a session. Preprint with Ali Jannesari (SwAPP Lab), November 2026; extended paper in preparation; awarded the Spring 2027 LAS Dean's High Impact Award for Undergraduate Research.

**[Langevin Sampling: Discretization Bias and Transport Coefficients](https://akshatvalse.com/research/langevin)** ([code](https://github.com/AkshatValse/langevin-samplers))
MALA and projected Euler-Maruyama samplers for overdamped Langevin dynamics, staged from 1D periodic potentials up to a solvated ion in a 3D Lennard-Jones bath. The Lifson-Jackson diffusivity (`D = 1/I_0(1)^2 = 0.62386`) is exact, giving a closed-form check before scaling up; the public benchmark recovers `0.6218 +/- 0.0098`. Manuscript in preparation (*Langevin Dynamics and Transport-Coefficient Estimation for Molecular Systems*, with David Herzog, O. Smith, and D. Wu).

**[Learned PDE Solvers: Von Neumann Stability Analysis for Cell-Average Neural Networks](https://akshatvalse.com/research/neural-pde-stability)**
Conservation in a cell-average neural network (CANN) solver is architectural, while long-rollout stability is not, and training loss alone does not separate networks that stay stable from ones that blow up. Adapting von Neumann analysis to build computable stability certificates from trained flux networks. Manuscript in preparation (*Stability Certificates for Cell-Average-Based Neural Network Solvers*, with Jue Yan and Mengyuan Yang).

### Completed research & course projects

**[Rare Events in Mean-Field Queues](https://akshatvalse.com/research/large-deviations)** (Nov. 2024 - 2026, with Ruoyu Wu; Spring 2026 LAS Dean's High Impact Award)
Large-deviation-guided importance sampling for join-the-shortest-queue `JSQ(d)` load-balancing systems, verified where tractable against exact linear-algebra ground truth from uniformizing the killed chain.

**[Agent Reliability: Restarting Stalled Agents and Estimating Rare Failures](https://akshatvalse.com/research/agent-reliability)** (Fall 2026, COMS 6720 with Yang Li)
Proved that success curves pooled across tasks cannot identify whether an agent stalls. Measured within tasks, continuing a run outperformed restarting by 55.5 points on Claude Haiku 5.5 and 32.1 points on Claude Sonnet 5.5, with no overall difference across two local models.

**[Early-Feedback Calibration of Neural Volatility Forecasts](https://akshatvalse.com/research/online-calibration)** (Fall 2026, COMS 6730 with Hongyang Gao; [overview](https://github.com/AkshatValse/neural-forecasting-research-overview))
Online conformal calibration layer for cumulative non-negative forecasts that credits certain early one-sided misses before the horizon ends. In simulation it removed 0.48 excess misses per upward volatility shift at 6 hours and 1.66 at 24 hours for roughly 3% wider bounds; on 2023 Bitcoin and Ether data no effect passed multiple-test correction.

### Public code

- **[surviving-llm-stampede](https://github.com/AkshatValse/surviving-llm-stampede):** Simulator, load generator, real-engine logs, and analysis behind *Inside the Trap*, with every paper number traced to code and job outputs.
- **[langevin-samplers](https://github.com/AkshatValse/langevin-samplers):** Unadjusted vs Metropolis-adjusted Langevin discretization bias measured against exact stationary laws (`v(h) = s^2 / (1 - h / 2s^2)`), first-order Wasserstein rates, and metastable mixtures.
- **[akshatvalse-site](https://github.com/AkshatValse/akshatvalse-site):** Personal research site built with Astro and JavaScript, featuring hand-written canvas simulations validated against closed-form expressions.
- **[neural-forecasting-research-overview](https://github.com/AkshatValse/neural-forecasting-research-overview)** and **[research](https://github.com/AkshatValse/research):** Public write-ups and method overviews.

### Tools

Python (NumPy, SciPy, pandas, PyTorch, matplotlib), C, R, LaTeX, git, Slurm. Simulations run as staged pipelines with tracked seeds and parameter sidecars so every figure regenerates cleanly from saved outputs.

### Elsewhere

- [akshatvalse.com](https://akshatvalse.com) and [CV](https://akshatvalse.com/cv)
- avalse@iastate.edu
- [LinkedIn](https://linkedin.com/in/akshat-sachin-valse)

Licensed private pilot, certificated at seventeen, the earliest age the FAA allows.
