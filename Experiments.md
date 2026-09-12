# Experiments

## Experimental Setup

### Simulation Methodology

Clockwork is evaluated through trace-driven simulation. Castor and Pollux execute directly in the prototype. We do not deploy the workflow on a physical satellite constellation. Instead, orbital traces provide satellite positions, visibility, and ISL propagation latency at each snapshot. Component execution latencies are measured on representative hardware and used as execution profiles. The plan evaluator combines these profiles with payload transmission time to determine SLO attainment.

### What a Single Snapshot Looks Like

At each snapshot time $t_j$, the simulation computes a complete view of the constellation relative to the AoI. The following example shows what this view contains for one snapshot at $t = 5{,}400$ s (90 minutes into the cycle) using the Star shell:

```
Snapshot at t = 5400.0 s
  Shell: Star (12×16, 561 km, 87°)
  AoI:   48°N, 16°E

  Satellite positions:  192 ECI vectors computed from Walker equations
  ISL graph:            352 edges (+Grid, seam dropped between P0 and P11)
  Visible satellites:   14 above 25° elevation (planes P2, P3, P4, P5)
  Access latencies:     1.9–3.8 ms (slant range / c)

  Castor candidates:    14 visible + 4 accelerator-equipped
                        + 2×K nearest CPU per candidate → 38 unique satellites
  Castor output:        3 nondominated states within η = 5 of minimum cost
    State 1: cost 16, latency 247 ms, planes {P3, P4}
    State 2: cost 21, latency 198 ms, planes {P2, P3, P4}
    State 3: cost 11, latency 289 ms, planes {P3}
```

Each state specifies a shell, component placements, and active planes. Ingress and egress satellites are selected from the visible set within the active planes. As the constellation moves, the visible set changes and states that were feasible may become infeasible, which is why Pollux evaluates every candidate state at every snapshot to build the latency table.

### Orbital Substrate

The framework operates on any planning cycle $T$. In the default configuration, we select repeat-ground-track altitudes where the constellation geometry repeats after one sidereal day. This choice isolates the scheduling performance of Castor and Pollux from orbital drift: a schedule computed for one cycle remains valid on subsequent days. We separately evaluate non-repeat altitudes to measure how drift degrades a replayed schedule (see [Orbital Repeatability](#orbital-repeatability)).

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

**Star:** 3 planes each carry 4 small accelerators; 2 planes each carry 4 small + 2 large accelerators. CPUs occupy all remaining positions.

**Delta:** 3 planes each carry 3 small accelerators; 1 plane carries 3 small + 1 large accelerator. CPUs occupy all remaining positions.

**Seeded hardware assignments** randomly permute plane configurations within each shell and hardware locations within each plane, preserving each shell's total hardware counts and per-plane structure.

**Cost rates:** CPU / small / large satellites at 1 / 4 / 10 normalized units per hour. Active plane at 5 units per hour.

### Workload and Execution Profiles

The reference workflow is a wildfire monitoring pipeline: detect a potential wildfire, classify the detected region, generate a short report.

| Component | Model | Capacity share | Output (MB) | CPU (ms) | Small acc. (ms) | Large acc. (ms) |
|-----------|-------|---------------|------------|---------|----------------|----------------|
| Detector | YOLOv8m | 0.50 | 2.80 | 90.1 | 96.6 | 9.0 |
| Classifier | ResNet-50 | 0.25 | 0.04 | 18.7 | 24.6 | 2.1 |
| LLM | Qwen2.5-0.5B | 0.75 | 0.01 | n/a | 900 | 117 |

Input: 8 MB image. Each satellite has normalized capacity 1. Median wall-clock latency at batch size one. CPU profiles from AMD Ryzen 9 7950X; small accelerator from NVIDIA Jetson Orin Nano Super; large accelerator from NVIDIA RTX 4090.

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

We vary the latency SLO from 200 to 2,000 ms using the default fleet and reference AoI. For each SLO, we evaluate eight evenly spaced snapshots across ten seeded hardware assignments (80 instances). We compare Castor with Best Single Plane (BSP), Greedy Composition (GC), and Latency First (LF).

![SLO sweep](images/slo-sweep.png)

**(a) Feasible rate vs SLO.**
- No method finds a feasible state below 200 ms.
- At 200 ms, Castor serves 18% of instances vs 8% for GC and 1% for BSP.
- At 300 ms (default SLO), Castor serves 81% vs 65% for GC and 28% for BSP.
- The gap over BSP shows that tight SLOs often require resources from multiple planes.
- The gap over GC shows that joint placement finds feasible states that sequential placement misses.
- At 500 ms, GC matches Castor (100%), but BSP still serves only 40%.

**(b–c) Provisioning cost distribution at 300 ms and 1,500 ms.**
- At 300 ms, Castor serves 75% of instances within 21 units vs 65% for GC, 25% for BSP, and 16% for LF.
- LF requires 40 units to reach Castor's feasibility of 81%.
- At 1,500 ms, Castor, GC, and LF all serve 100%, but Castor reaches this within 16 units while LF requires 40.
- Joint composition improves feasibility under a tight SLO; cost-aware selection avoids unnecessary accelerator cost once the SLO becomes loose.

`just run pA_slo_sweep`

### Cycle-Wide Scheduling

We compare Pollux with the scheduling baselines over one repeat cycle across three seeded hardware assignments. All methods use the same Castor candidate pool and reprovisioning cost $\lambda = 5$.

![Calendar scheduling](images/calendar-scheduling.png)

**(a) Total scheduling cost.**
- Pollux reduces total cost by 49% relative to Reactive and 63% relative to Per-Snapshot Minimum (PSM), while preserving the same SLO attainment (84%).
- Mean cost: Pollux 837, Reactive 1,630, PSM 2,269.
- Reprovisionings: Pollux 62, Reactive 244, PSM 374.
- Rolling Horizon with 60-minute lookahead (RH60) approaches Pollux's cost (838, 63 reprovisionings), but replans at every snapshot rather than computing one schedule.

**(b) Cumulative cost over the first two hours.**
- Provisioning costs accumulate between state changes; charged reprovisionings produce upward jumps.
- Reactive and PSM repeatedly release resources during short service gaps (gray bands) and incur reprovisioning costs when service resumes.
- Pollux retains resources through these gaps, making 4 charged reprovisionings in this interval compared with 26 (Reactive) and 32 (PSM).
- Continuing to pay for resources during a short service gap costs less than releasing and reprovisioning them.

`just run pK_calendar`

### Scheduling Trace

The Pollux timeline below shows two hours of provisioning decisions for one hardware assignment.

![Pollux timeline](images/pollux-timeline.png)

**(a) Provisioning states over time.**
- Each row shows one scheduling method. Colored blocks represent provisioning states ($q_i$ labels identify specific component placements and active planes). White gaps indicate released resources. Gray bands mark periods with no feasible candidate.
- PSM changes state at nearly every snapshot. Reactive retains states longer but still releases during gaps. Pollux holds through gaps and uses only 6 distinct states in this interval.

**(b) Cumulative scheduling cost.**
- The staircase shape reflects provisioning cost accumulation (slopes) and reprovisioning charges (jumps).
- Pollux accumulates cost at roughly the same provisioning rate but avoids the frequent jumps that drive PSM and Reactive costs higher.

`just run pO_pollux_timeline`

### Hardware Availability

We compare Castor with provisioning baselines under four hardware configurations, varying from an accelerator-rich fleet (86 small, 29 large across all 24 planes) to a scarce fleet (10 small, 2 large concentrated in 5 planes).

![Hardware availability](images/hardware-availability.png)

**(a) SLO feasibility across hardware configurations.**
- Castor's advantage increases as accelerators become scarcer and more concentrated.
- All methods serve at least 93% of instances in the accelerator-rich fleet.
- In the scarce fleet, Castor serves 71% vs 38% for GC and 6% for BSP.

**(b) Provisioning cost relative to Castor.**
- LF matches Castor's feasibility but costs 1.2 to 2.0 times as much across all configurations.
- Castor is never more expensive than any baseline at jointly served instances.
- Plane composition and joint search become increasingly important as accelerator access becomes more limited.

`just run pD_heterogeneity`

### Orbital Repeatability

We test whether schedule reuse depends on repeat-ground-track orbits by moving the shells to non-repeat altitudes (550/800 km and 600/1,000 km).

| Shell altitudes (km) | Day-two ceiling (%) | Day-two replay (%) | Day-two replan (%) | Reprovisionings |
|----------------------|--------------------|--------------------|-------------------|----------------|
| Repeat, 561/888 | 84.3 | 84.3 | 84.3 | 62 |
| Non-repeat, 550/800 | 83.7 | 51.4 | 83.7 | 61 |
| Non-repeat, 600/1000 | 85.8 | 47.1 | 85.8 | 59 |

- On repeat-track shells, replaying the first-day schedule achieves full SLO attainment on day two.
- On non-repeat shells, replay drops to 47–51% because visibility intervals shift between days.
- Recomputing from the predicted second-day geometry restores SLO attainment to the ceiling.
- Repeat-track shells permit schedule reuse; other shells require Pollux to recompute the schedule as their geometry changes.

`just run pP_temporal_validation`

---

## Supplementary Experiments

### Sensitivity Analysis

#### Reprovisioning Cost Sensitivity

We sweep the reprovisioning cost $\lambda$ to measure how it controls the trade-off between schedule stability and provisioning cost.

*[Results and figures to be added]*

`just run pK_calendar` (switching cost sweep configuration)

#### Snapshot Granularity Sensitivity

We vary the number of planning snapshots and replay computed schedules on finer time grids to test whether temporal discretization affects scheduling quality.

*[Results and figures to be added]*

`just run pM_calendar_sensitivity`

### AoI and Shell Selection

We vary the AoI latitude and evaluate the contribution of each shell to coverage and feasibility, showing how Star and Delta provide complementary geographic availability.

*[Results and figures to be added]*

`just run pBC_aoi_portfolio` and `just run pN_aoi_day`

### Scalability

*[To be determined — may require a new experiment varying constellation size or workflow complexity]*

---

## Validation and Other Experiments

| Experiment | Description |
|------------|-------------|
| `p0_sanity_gate` | Quick correctness gate for the provisioning model |
| `toy` | Harness smoke test |
| `pE_time` | Planning time characterization over one full cycle |
| `pG_pooling_ablation` | Plane-pooled vs satellite-level resource accounting |
| `pH_profile_sensitivity` | Execution profile perturbation (+/- 20% noise, 20 draws) |
| `pI_candidate_ablation` | Candidate set restriction: verification of lossless pruning |
| `pJ_plan_export` | Multi-plane plan inspection and diagnostics |
| `pL_scarcity` | Resource scarcity: Star hub planes swept from 0 to 12 |
| `pQ_hyperdrive_adapter` | HyperDrive adapted baseline comparison |

## Running an Experiment

```bash
just run <experiment>     # e.g., just run pK_calendar
```

Each run creates `results/<experiment>/<timestamp>/` containing the frozen configuration, git commit, hardware manifest, and experiment-specific outputs (CSV/JSON).
