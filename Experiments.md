# Experiments

All experiments are run via `just run <name>`. Each experiment has a `config.yaml` specifying its parameters and a `run.py` entry point. Results are written to `results/<name>/<timestamp>/` with full provenance (configuration copy, git commit, hardware manifest).

## Experimental Setup

### Simulation Methodology

Clockwork is implemented in Python and evaluated through trace-driven simulation. Castor and Pollux execute directly in the prototype. We do not deploy the workflow on a physical satellite constellation. Instead, we generate orbital traces that provide satellite positions, visibility, and ISL propagation latency at each snapshot. Component execution latencies are measured on representative hardware and used as execution profiles. The plan evaluator combines these profiles with payload transmission time and orbital propagation to determine SLO attainment.

### Orbital Substrate

We construct synthetic Walker Star and Delta shells and generate orbital traces using circular two-body motion with Earth rotation (drag and J2 perturbations omitted).

The Clockwork framework operates on any planning cycle $T$. In the default configuration, we select repeat-ground-track altitudes where the constellation geometry repeats after one sidereal day. This isolates the effects of Castor and Pollux from orbital drift: a schedule computed for one cycle remains valid on subsequent days. We separately evaluate non-repeat altitudes to measure how much orbital drift degrades a replayed schedule (see [Orbital Repeatability](#orbital-repeatability)).

| Parameter | Star | Delta |
|-----------|------|-------|
| Configuration | $12 \times 16$ | $12 \times 16$ |
| Altitude | 561 km | 888 km |
| Inclination | $87°$ | $53°$ |
| Revolutions per cycle | 15 | 14 |
| Repeat cycle | 86,164 s (one sidereal day) | 86,164 s |

**Network:** +Grid ISLs at 100 Gbps. Downlink at 1 Gbps. Minimum elevation $25°$.

### Provider Infrastructure

Accelerators are concentrated in selected planes, so serving the AoI can require combining access and compute resources across planes.

| | Star | Delta |
|---|---|---|
| CPU satellites | 168 | 179 |
| Small accelerator satellites | 20 | 12 |
| Large accelerator satellites | 4 | 1 |
| **Total** | **192** | **192** |

**Star distribution:** 3 planes each carry 4 small accelerators; 2 planes each carry 4 small + 2 large accelerators. CPUs occupy all remaining positions.

**Delta distribution:** 3 planes each carry 3 small accelerators; 1 plane carries 3 small + 1 large accelerator. CPUs occupy all remaining positions.

**Seeded hardware assignments:** Each seed randomly permutes plane configurations within a shell and hardware locations within each plane, preserving each shell's total hardware counts and per-plane structure.

**Provisioning cost rates:** CPU / small / large satellites at 1 / 4 / 10 normalized units per hour. Active plane at 5 units per hour. Normalized rates are used because commercial prices for orbital compute are unavailable.

### Workload and Execution Profiles

The reference workflow is a wildfire monitoring pipeline: detect a potential wildfire, classify the detected region, and generate a short report.

| Component | Model | Capacity share | Output (MB) | CPU (ms) | Small acc. (ms) | Large acc. (ms) |
|-----------|-------|---------------|------------|---------|----------------|----------------|
| Detector | YOLOv8m | 0.50 | 2.80 | 90.1 | 96.6 | 9.0 |
| Classifier | ResNet-50 | 0.25 | 0.04 | 18.7 | 24.6 | 2.1 |
| LLM | Qwen2.5-0.5B | 0.75 | 0.01 | n/a | 900 | 117 |

- **Input:** 8 MB image
- **Capacity:** Each satellite has normalized capacity 1. The detector and classifier can share a satellite, as can the classifier and LLM, but the detector and LLM cannot.
- **Measurement:** Median wall-clock latency at batch size one. Detector and classifier include preprocessing, inference, and postprocessing. LLM receives an 85-token prompt and generates up to 32 tokens. Small accelerator LLM latency is derived from measured decoding throughput. CPU does not support the LLM.
- **Platforms:** CPU profiles from AMD Ryzen 9 7950X; small accelerator from NVIDIA Jetson Orin Nano Super; large accelerator from NVIDIA RTX 4090.

### Planning Parameters

| Parameter | Value |
|-----------|-------|
| Reference AoI | $48°$N, $16°$E |
| Default SLO | 300 ms |
| Castor: nearest CPU satellites $K$ | 2 per shell and per plane |
| Castor: cost-rate margin $\eta$ | 5 units/hr |
| Pollux: reprovisioning cost $\lambda$ | 5 units |
| Pollux: release cost | 0 |
| Castor sampling | 8 snapshots × 10 seeded hardware assignments |
| Pollux sampling | 1,440 snapshots × 3 seeded hardware assignments |

---

## Paper Experiments

### Per-Snapshot Provisioning under Latency SLOs

**Experiment:** `pA_slo_sweep` | **Paper:** Section VI-B

We vary the latency SLO from 200 to 2,000 ms using the default fleet and reference AoI. For each SLO, we evaluate eight evenly spaced planning snapshots for each of ten seeded hardware assignments (80 instances). We compare Castor with Best Single Plane (BSP), Greedy Composition (GC), and Latency First (LF).

**Key findings:**
- No method finds a feasible state below 200 ms.
- At 300 ms, Castor serves 81% of instances vs 65% for GC and 28% for BSP. The gap over BSP shows that tight SLOs often require resources from multiple planes. The gap over GC shows that joint placement finds feasible states that sequential placement misses.
- At 500 ms, GC matches Castor's feasibility (100%), but BSP still serves only 40%.
- Latency First matches Castor's feasibility but costs 1.2 to 2.0 times as much.

### Cycle-Wide Scheduling

**Experiment:** `pK_calendar` | **Paper:** Section VI-C

We compare Pollux with the scheduling baselines over one repeat cycle across three seeded hardware assignments. All methods use the same Castor candidate pool and reprovisioning cost $\lambda = 5$.

**Key findings:**
- Pollux reduces total scheduling cost by 49% relative to Reactive and 63% relative to Per-Snapshot Minimum, while preserving the same SLO attainment (84%).
- Pollux makes 62 reprovisionings compared with 244 (Reactive) and 374 (Per-Snapshot Minimum).
- Rolling Horizon with 60-minute lookahead approaches Pollux's cost, but replans at every snapshot rather than computing one schedule.
- The cumulative cost trace shows that Reactive and Per-Snapshot Minimum repeatedly release resources during short service gaps and incur reprovisioning costs when service resumes. Pollux retains resources through these gaps.

### Hardware Availability

**Experiment:** `pD_heterogeneity` | **Paper:** Section VI-D

We compare Castor with the provisioning baselines under four hardware configurations, varying from an accelerator-rich fleet (86 small, 29 large) to a scarce fleet (10 small, 2 large).

**Key findings:**
- Castor's advantage increases as accelerators become scarcer and more concentrated.
- In the scarce fleet, Castor serves 71% of instances vs 38% for GC and 6% for BSP.
- Latency First matches Castor's feasibility but costs 1.2 to 2.0 times as much across all configurations.

### Orbital Repeatability

**Experiment:** `pP_temporal_validation` | **Paper:** Section VI-D

We test whether schedule reuse depends on repeat-ground-track orbits by moving the shells to non-repeat altitudes (550/800 km and 600/1,000 km).

**Key findings:**
- On repeat-track shells, replaying the first-day schedule achieves 84.3% SLO attainment on the second day (equal to the maximum achievable).
- On non-repeat shells, replay drops to 51.4% and 47.1% because visibility intervals shift.
- Recomputing from the predicted second-day geometry restores SLO attainment to the respective maxima (83.7% and 85.8%).
- Repeat-track shells permit schedule reuse; other shells require recomputation.

---

## Supplementary Experiments

### Sensitivity Analysis

#### Reprovisioning Cost Sensitivity

**Experiment:** `pK_calendar` (switching cost sweep) and `pF_cost_sensitivity`

We sweep the reprovisioning cost $\lambda$ from 0 to 10+ to measure how it controls schedule stability.

*[Results to be added]*

#### Snapshot Granularity Sensitivity

**Experiment:** `pM_calendar_sensitivity` and `pP_temporal_validation`

We vary the number of planning snapshots and replay the computed schedule on finer time grids to test whether the temporal discretization affects the results.

*[Results to be added]*

### AoI and Shell Selection

**Experiment:** `pBC_aoi_portfolio` and `pN_aoi_day`

We vary the AoI latitude and evaluate the contribution of each shell to coverage and feasibility.

*[Results to be added]*

### Scalability

*[To be determined — may require a new experiment varying constellation size or workflow complexity]*

---

## Validation Experiments

| Experiment | Description |
|------------|-------------|
| `p0_sanity_gate` | Quick correctness gate for the provisioning model |
| `toy` | Harness smoke test |

## Other Supplementary Experiments

| Experiment | Description |
|------------|-------------|
| `pE_time` | Planning time characterization over one full cycle |
| `pG_pooling_ablation` | Plane-pooled vs satellite-level resource accounting |
| `pH_profile_sensitivity` | Execution profile perturbation (+/- 20% noise, 20 draws) |
| `pI_candidate_ablation` | Candidate set restriction: verification of lossless pruning |
| `pJ_plan_export` | Multi-plane plan inspection and diagnostics |
| `pL_scarcity` | Resource scarcity: Star hub planes swept from 0 to 12 |
| `pO_pollux_timeline` | Two-hour illustrative trace of Pollux scheduling decisions |
| `pQ_hyperdrive_adapter` | HyperDrive baseline: bounded comparison with adapted placement policy |

## Running an Experiment

```bash
just run <experiment>     # e.g., just run pK_calendar
```

Each run creates `results/<experiment>/<timestamp>/` containing:

| File | Contents |
|------|----------|
| `config.yaml` | Experiment configuration (frozen copy) |
| `commit.txt` | Git commit hash at run time |
| `dirty.txt` | Whether the working tree had uncommitted changes |
| `hardware.json` | CPU model, core count, memory |
| `*.csv` / `*.json` | Experiment-specific raw results |
