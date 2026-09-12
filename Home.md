# Clockwork

**Scheduling Compound AI Workflows in Space Data Centers**

Clockwork is a planning framework for provisioning compound AI workflows on LEO satellite constellations under end-to-end latency SLOs. It uses predicted orbital geometry to plan provisioning decisions across constellation snapshots, jointly optimizing plane activation, component placement, and reprovisioning cost over time.

## Algorithms

- **[Castor](Castor)** — per-snapshot provisioning. Castor jointly selects component placements and active planes for a constellation snapshot, searching a layered provisioning graph with dominance and bound pruning to find the minimum-cost feasible state.
- **[Pollux](Pollux)** — cyclic schedule construction. Pollux connects Castor's candidate states across constellation snapshots into a cyclic provisioning schedule using dynamic programming, accounting for both provisioning and reprovisioning costs.

## Documentation

| Page | Contents |
|------|----------|
| [System Model](System-Model) | Full standalone reference: orbital substrate, service model, provisioning state, feasibility, cost, cyclic schedule |
| [Castor](Castor) | Per-snapshot provisioning algorithm, dominance and bound pruning, complexity analysis |
| [Pollux](Pollux) | Cyclic scheduling algorithm, DP formulation, complexity analysis |
| [Experiments](Experiments) | All experiments with descriptions, configurations, and paper references |
| [Reproducibility](Reproducibility) | Installation, running experiments, understanding outputs |
| [HyperDrive Baseline](HyperDrive-Baseline) | Adapted HyperDrive placement policy, fidelity checks, and interpretation |
