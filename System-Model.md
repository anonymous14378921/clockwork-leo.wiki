# System Model

This page provides a standalone reference for the Clockwork system model. A reader can understand and reimplement the full model from this document without requiring the paper.

> **Note:** This page is under active development. Sections marked with *[TBD]* will be expanded.

## 1. Orbital Substrate

### 1.1 Walker Constellations

Clockwork models two Walker constellation topologies at repeat-ground-track altitudes.

- **Star** (Walker Star, Type I): 12 planes x 16 satellites, 561 km altitude, 87 degree inclination. Cylinder topology with a counter-rotating seam between the first and last plane.
- **Delta** (Walker Delta, Type II): 12 planes x 16 satellites, 888 km altitude, 53 degree inclination. Torus topology with no seam, coverage capped at the inclination latitude.

Both altitudes are chosen so the constellation returns to the same ground-track geometry after one sidereal day, making the provisioning problem periodic. Code: `src/substrate/walker.py`.

*[TBD: Walker position equations, ISL graph construction, repeat-ground-track justification]*

### 1.2 Planning Cycle

The planning cycle is one sidereal day (86,164 s). At repeat-ground-track altitudes, the constellation returns to the same geometry after this period. Star completes 15 revolutions and Delta completes 14 revolutions per sidereal day. The cycle is discretized into snapshots at a configurable temporal resolution. Code: `src/lab/cycle.py`.

*[TBD: epoch grid, snapshot sequence, temporal resolution]*

### 1.3 ISL Graph

At each snapshot, the constellation forms an inter-satellite link (ISL) graph. Each satellite connects to its four neighbors (two intra-plane, two inter-plane). Propagation latency is computed from the Euclidean distance between satellite positions. Code: `src/substrate/graph.py`.

*[TBD: graph construction, shortest paths, seam handling]*

### 1.4 Area of Interest and Visibility

An area of interest (AoI) is a latitude-longitude bounding box on Earth's surface. Satellites are visible from the AoI when they are above a minimum elevation angle. The set of visible satellites and their access latencies change with orbital motion. Code: `src/substrate/visibility.py`, `src/substrate/slices.py`.

*[TBD: elevation mask, access latency, slice extraction]*

## 2. Service Model

### 2.1 Compound AI Workflows

A workflow is a directed acyclic graph (DAG) of components. The reference workflow is a wildfire monitoring pipeline with three components: a detector (YOLOv8), a classifier (ResNet-50), and a language model (Qwen2.5). Each component has a variant ladder trading accuracy for compute. Code: `src/lab/workflow.py`, `src/lab/profiles.py`.

*[TBD: DAG definition, variant ladder structure, execution profiles]*

### 2.2 Source and Capture Modes

A satellite-captured image originates at a visible satellite. The result must return to the ground via a visible egress satellite. Ingress and egress are selected as part of the provisioning decision.

*[TBD: ground-originated mode, ingress/egress selection]*

## 3. Provisioning State

A provisioning state specifies the shell (Star or Delta), the set of active planes, and the placement of each workflow component on a satellite within those planes. Code: `src/lab/provider.py`.

*[TBD: formal definition, feasibility conditions, latency computation, cost model]*

## 4. Cyclic Schedule Formulation

The Clockwork optimization problem is to find a sequence of provisioning states over the planning cycle that minimizes total provisioning and reprovisioning cost while meeting the latency SLO at every snapshot where service is feasible. Code: `src/lab/calendar.py`.

*[TBD: objective function, switching cost, permitted transitions, cyclic boundary condition]*

## 5. Constants and Parameters

All physical and model constants are defined in `constants/constants.yaml` with provenance tags:

| Tag | Meaning |
|-----|---------|
| `paper` | Taken from a cited publication |
| `spec` | From a hardware or system specification |
| `estimate` | Engineering estimate with documented rationale |
| `derived` | Computed from other tagged values |

No constant is hardcoded elsewhere in the codebase.
