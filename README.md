<div align="center">

# Micro-Navigator

> **Potential field path planning for rectangular robots in grid environments**

[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=flat&logo=python&logoColor=white)]()
[![License](https://img.shields.io/badge/License-MIT-blue)]()
[![Algorithms](https://img.shields.io/badge/Algorithms-Potential%20Field-success)]()
[![PRs](https://img.shields.io/badge/PRs-welcome-brightgreen)]()

</div>

An autonomous path planning system that generates collision-free trajectories using potential field theory, accounting for robot geometry and obstacle constraints.

<p align="center">
  <img src="docs/media/maze_navigation.gif" alt="Robot following the planned path through the complex maze scenario" width="620">
</p>

**Example result (complex maze, 32 × 40 grid, 448 obstacle cells):** a collision-free 59-step path, planned in about 60 ms after exploring 394 nodes.

---

## Features

- **Potential field algorithm:** Smooth, collision-free path generation
- **Configurable robot dimensions:** Variable sizes with automatic obstacle inflation
- **Performance analytics:** Path length, computation time, success metrics
- **Visualization suite:**
  - Static path visualizations with scenario details
  - Animated GIF of robot movement
  - Benchmark & comparison charts
- **Flexible runner:** Single or batched scenario execution
- **CSV export:** Compatible with robot control systems

---

## Quick Start

```bash
conda create -n micronavigator python=3.11
conda activate micronavigator
pip install -r requirements.txt

# List scenarios
python run_scenarios.py --list

# Run a single scenario
python run_scenarios.py 1

# Run multiple
python run_scenarios.py 1 3 5
```

---

## Structure

```
├── planner/         # Core path planning algorithms
├── map/             # Grid maps & scenario definitions
├── robot/           # Robot geometry & path export
├── visualization/   # Rendering & plotting
├── evaluation/      # Benchmarking & metrics
├── config/          # Parameters & constants
├── run_scenarios.py # Entry point
└── requirements.txt
```

---

## Scenarios

| # | Scenario | Description |
|---|----------|-------------|
| 1 | Open Space Navigation | Obstacle-free pathfinding |
| 2 | Corridor Traversal | Constrained passage navigation |
| 3 | Complex Maze | Multi-turn maze solving |
| 4 | Dense Obstacle Field | High-density obstacle avoidance |
| 5 | Narrow Gap Challenge | Precision maneuvering |
| 6 | Large-Scale Environment | Extended-range planning |

Scenarios 7–12 are faster, low-resolution versions of 1–6.

<p align="center">
  <img src="docs/media/narrow_gap_path.png" alt="Planned path through the narrow gap scenario" width="520">
</p>

See [QUICKSTART.md](QUICKSTART.md) for detailed walkthroughs.

---

## License

MIT
