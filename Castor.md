# Castor: Per-Snapshot Provisioning

Castor is the per-snapshot provisioning algorithm. Given a constellation snapshot, a compound AI workflow, and a latency SLO, Castor finds the minimum-cost provisioning state that satisfies the SLO.

> **Note:** This page is under active development. Sections marked with *[TBD]* will be expanded.

## Algorithm Overview

Castor searches a layered placement graph whose paths jointly determine ingress, component placement, egress, and the planes that must be activated. It uses:

- **Candidate reduction**: topology-aware filtering of satellites based on visibility and hardware compatibility
- **Pareto label dominance**: pruning dominated partial plans during the layered search
- **Latency lower bound**: early termination of paths that cannot meet the SLO
- **Cost lower bound**: early termination of paths that cannot improve the current best

The search returns one minimum-cost feasible state and, optionally, alternatives within a specified cost-rate margin for use by Pollux.

## Implementation

| Module | Role |
|--------|------|
| `src/lab/provision_label.py` | Primary: layered Pareto label search |
| `src/lab/provision_milp.py` | Oracle: exact MILP formulation for validation |
| `src/lab/provision_baselines.py` | Baselines: single-plane, greedy, latency-first, HyperDrive adapter |
| `src/lab/screening.py` | Shell screening bound |

## Complexity Analysis

*[TBD: time complexity, space complexity, empirical scaling]*

## Baselines

| Baseline | Description |
|----------|-------------|
| `single_plane` | Restricts placement to one orbital plane |
| `greedy_compose` | Greedy component-by-component placement |
| `latency_first` | Minimizes latency without cost consideration |
| `hyperdrive` | Adapted HyperDrive placement policy (see [HyperDrive Baseline](HyperDrive-Baseline)) |

*[TBD: detailed baseline descriptions]*
