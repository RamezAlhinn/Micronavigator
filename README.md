# Micro-Navigator

Path planning for a rectangular robot in a grid world: A* search guided by an artificial potential field, so the route heads for the goal and keeps its distance from walls.

<p align="center">
  <img src="docs/media/maze_navigation.gif" alt="A 3 by 3 cell robot following its planned path through the maze" width="620">
</p>
<p align="center"><em>A 3×3-cell robot in the maze scenario, planned in about 50 ms.</em></p>

## Why combine the two?

- **A potential field alone** pulls the robot towards the goal and pushes it away from obstacles, but it gets stuck in local minima, such as a dead end.
- **A\* alone** finds the shortest route, but it hugs every wall on the way.
- **Together:** the field becomes the A* heuristic. The search can back out of dead ends, and cells close to obstacles cost more, so the path keeps some clearance.

The trade-off is that the path is no longer guaranteed to be the shortest. The table shows how much that costs.

## Results

Measured with a 3×3-cell robot. "Shortest" comes from Dijkstra on the same map.

| Scenario | Grid | Path length | Shortest | Detour | Planning time |
|---|---|---|---|---|---|
| 1 Open space | 12 × 36 | 32.0 | 32.0 | 0% | 4 ms |
| 2 Corridor | 12 × 56 | 52.8 | 52.8 | 0% | 17 ms |
| 3 Complex maze | 32 × 40 | 62.5 | 61.3 | 2% | 48 ms |
| 4 Dense obstacles | 28 × 48 | 60.0 | 59.5 | 1% | 56 ms |
| 5 Narrow gap | 20 × 40 | 49.3 | 48.1 | 2% | 21 ms |
| 6 Large environment | 44 × 60 | 97.7 | 86.6 | 13% | 222 ms |

All six paths clear every obstacle. Times are from one ordinary CPU in pure Python and will vary.

## How it works

1. **Inflate obstacles** by the robot's footprint, so the robot can be planned as a single point.
2. **Compute the potential field:** attraction grows with distance to the goal, repulsion grows near obstacles.
3. **Search with A\*** on the 8-connected grid, using the field as the heuristic. If A* finds nothing, steepest descent is the fallback.
4. **Export** the path as CSV, plus a plot, an animation and a benchmark chart.

## Run it

```bash
pip install -r requirements.txt

python run_scenarios.py --list     # show all 12 scenarios
python run_scenarios.py 3          # run one
python run_scenarios.py 1 3 5      # run several
```

Results are written to `output/`. The scenarios use a 1×1 robot by default. To reproduce the numbers above, set `robot_width` and `robot_height` to 3 in `run_scenarios.py`. Scenarios 7–12 are small, fast maps meant for the 1×1 robot.

## Known limits

- The robot does not rotate, so its footprint keeps the same orientation.
- Only obstacles are inflated, not the map border, so a large robot can overhang the edge of the map.
- Use odd footprint sizes. Inflation rounds down, so a 2-cell robot is treated as 1 cell and a 4-cell robot as 3.

## Structure

```text
planner/         potential field, A* path extraction, statistics
robot/           footprint inflation, path export
map/             scenario maps and loader
visualization/   plots, animation, benchmark charts
evaluation/      metrics
```

The [quick start](QUICKSTART.md) has more examples, and the [project report](AINProjectDoc.pdf) covers the method in detail. Built for the Intelligent Robotics course at Technische Hochschule Ingolstadt.

## License

[MIT](LICENSE)
