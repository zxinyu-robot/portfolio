# Portfolio

**Live site: <https://zxinyu-robot.github.io/portfolio/>**

Public entry point for my work in robot navigation / spatial systems and in
ML / reinforcement learning. It hosts two things:

- **[index.html](./index.html)** — the site (English / 中文), deployable as a static page.
- **This README** — a repository index, so each project has exactly one canonical location
  and no duplicate copies are maintained here.

---

## Navigation & Localization Runtimes

| Repository | What it is | Lang |
| :--- | :--- | :--- |
| [autonomous-robot-task-navigation](https://github.com/zxinyu-robot/autonomous-robot-task-navigation) | Runtime system for autonomous robot task navigation in offline and weak-network scenarios: Super-LIO, global guidance, SCAN local planning, behavior-tree orchestration, safe execution. | C++ |
| [legged-navigation-runtime](https://github.com/zxinyu-robot/legged-navigation-runtime) | Fault-tolerant localization and multi-floor navigation runtime for legged robots. Now also carries `python/sensor_guard_nav/` and `terrain/`. | Python |
| [SensorGuardNav-Runtime](https://github.com/zxinyu-robot/SensorGuardNav-Runtime) | Auditable localization self-rescue middleware for LiDAR contamination: fault injection, anomaly detection, credibility isolation, safe degradation, recovery gating. Standalone snapshot; merged copy lives in the runtime above. | Python |
| [SlamDoctor-Runtime](https://github.com/zxinyu-robot/SlamDoctor-Runtime) | Evidence-driven SLAM / navigation diagnostics CLI: contract checks, fault graphs, ranked hypotheses, reports. | Python |

## Spatial State & Mapping

| Repository | What it is | Lang |
| :--- | :--- | :--- |
| [spatial-map-foundation](https://github.com/zxinyu-robot/spatial-map-foundation) | Hash-tiled map foundation plus spatial-state runtime: local SLAM incremental state embedded into city-scale coordinates with versioned state transactions. | C++ |
| [legged-terrain-state](https://github.com/zxinyu-robot/legged-terrain-state) | Typed terrain-state contracts and a fail-safe degradation core for legged robots. Standalone snapshot; merged copy lives in `legged-navigation-runtime/terrain/`. | C++ |

## Learning & Policies

| Repository | What it is | Lang |
| :--- | :--- | :--- |
| [interactive-nav-learning](https://github.com/zxinyu-robot/interactive-nav-learning) | Interruptible interactive navigation learning: behavior cloning from teacher demonstrations, then DAgger-style aggregation of teacher labels on policy-visited states; planner-free evaluation. | Python |
| [terrain-carry-rl](https://github.com/zxinyu-robot/terrain-carry-rl) | Whole-body RL scaffold for Unitree Go2 + AgileX Piper: a 19-dimensional action interface (12 leg + 6 arm + 1 gripper), checkpoint transfer, privileged teacher / deployable student distillation, disturbance modeling. | Python |
| [CleanRobot-Sim2Real-skill](https://github.com/zxinyu-robot/CleanRobot-Sim2Real-skill) | Simulation-first manipulation skill learning and evaluation for a composite cleaning robot (mobile base + xArm + RealSense): pick-place and wiping tasks, scripted experts, bounded residual policies, action shield. | Python |

## Edge & Coordination Infrastructure

| Repository | What it is | Lang |
| :--- | :--- | :--- |
| [edge-semantic-gateway](https://github.com/zxinyu-robot/edge-semantic-gateway) | Edge-side semantic scheduling gateway: dual uplink (RGB stream + submap stream), returns `SemanticDirective`; emits frontier-level task suggestions only. | Python |
| [swarm-adapter-foundation](https://github.com/zxinyu-robot/swarm-adapter-foundation) | Multi-robot state, map and directive contracts for weak-network coordination and submap fusion. | C++ |
| [KMZ-editor](https://github.com/zxinyu-robot/KMZ-editor) | DJI-standard KMZ route export and geometry toolkit. | Python |
| [uav](https://github.com/zxinyu-robot/uav) | UAV autonomous navigation case: GPS-denied, weak-network and industrial-inspection scenarios. | — |

---

## Scope notes

- Every entry above is a real, public repository as of this commit; links are checked, not assumed.
- Some repositories are **standalone snapshots** of work that was later merged into a larger runtime.
  Where the merge target is not public, the snapshot is the citable copy and this is stated in the table.
- Research prototypes are labelled as such. No repository here claims results that were not measured.

## Local preview

```bash
python3 -m http.server 8000
# open http://localhost:8000/
```

## Deployment

Static files only — no build step. GitHub Pages serves this repository from `main` / root:
`index.html`, `favicon.svg`, `.nojekyll`.
