# Clockwork

**Scheduling Compound AI Workflows in Space Data Centers**

Clockwork is a planning framework for provisioning compound AI workflows on LEO satellite constellations under end-to-end latency SLOs. It uses predicted orbital geometry to plan provisioning decisions across constellation snapshots, jointly optimizing plane activation, component placement, and reprovisioning cost over time.

## Algorithms

- **[Castor](Castor)** — per-snapshot provisioning via layered Pareto label search. Given a constellation snapshot, a compound AI workflow, and a latency SLO, Castor finds the minimum-cost feasible provisioning state.
- **[Pollux](Pollux)** — cyclic schedule construction via dynamic programming. Pollux connects Castor's candidate states across time, exploiting the repeating orbital cycle to minimize total scheduling cost.

## Documentation

| Page | Contents |
|------|----------|
| [System Model](System-Model) | Full standalone reference: orbital substrate, service model, provisioning state, feasibility, cost, cyclic schedule |
| [Castor](Castor) | Per-snapshot provisioning algorithm, label search, complexity analysis |
| [Pollux](Pollux) | Cyclic scheduling algorithm, DP formulation, complexity analysis |
| [Experiments](Experiments) | All experiments with descriptions, configurations, and paper references |
| [Reproducibility](Reproducibility) | Installation, running experiments, understanding outputs |
| [HyperDrive Baseline](HyperDrive-Baseline) | Step-by-step adaptation of the HyperDrive placement policy and fidelity checks |
