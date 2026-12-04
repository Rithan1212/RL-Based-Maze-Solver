# MazeMind — Interactive Tabular Q-Learning Maze Application

MazeMind is a modular Python & Streamlit Reinforcement Learning laboratory for generating reproducible mazes, training a **Tabular Q-Learning** agent, inspecting genuine learning dynamics, replaying trajectories step-by-step, and benchmarking learned greedy policies against **Breadth-First Search (BFS)** and **Random Policy** baselines.

---

## Key Capabilities

- **Iterative DFS Maze Generator (`environment/maze_generator.py`):** Stack-based non-recursive maze carver with configurable dimensions, RNG seeds, optional **maze braiding** (dead-end loop creation), and structural/solvability validation.
- **Discrete RL Environment (`environment/maze_env.py`):** State `(row, col)`, actions `UP=0, RIGHT=1, DOWN=2, LEFT=3`, exact reward handling (`-1` valid step, `-5` wall collision, `+10` goal, additional `-5` on episode truncation).
- **Tabular Q-Learning Engine (`algorithms/q_learning.py`):** `(rows, cols, 4)` Q-table, configurable $\alpha, \gamma, \varepsilon_0, \varepsilon_{\text{decay}}, \varepsilon_{\min}$, strict **non-bootstrapping on both terminal and truncated transitions**, and real-time telemetry (episode reward, steps, success rate, wall hits, $\varepsilon$, moving averages, visitation heatmap, wall-clock duration).
- **Baselines & Frozen Evaluation (`algorithms/bfs.py`, `algorithms/random_policy.py`, `algorithms/evaluation.py`):** Shortest-path BFS route reconstruction, multi-episode random baseline, frozen greedy evaluation (verified zero Q-table mutation), and route efficiency computed strictly over valid goal-reaching routes.
- **Model Persistence (`algorithms/model_io.py`):** Safe `allow_pickle=False` NumPy `.npz` serialization storing `q_table`, `maze_grid`, and JSON metadata with SHA-256 layout hash compatibility checks.
- **Interactive Visualization (`visualization/`, `app.py`):** Matplotlib static maze/route/value-arrow/heatmap plots plus Plotly interactive learning curves, benchmark charts, and Play/Pause/Scrub animated trajectory replay.

---

## Project Architecture

```text
.
├── app.py                              # Complete 6-tab Streamlit frontend
├── requirements.txt                    # Python package dependencies
├── pytest.ini                          # Pytest configuration
├── README.md                           # Installation, usage, results & limitations
├── STATE.md                            # Current project status & verified artifacts
├── DEVLOG.md                           # Engineering log & design decisions
├── environment/
│   ├── __init__.py
│   ├── maze_generator.py               # Iterative DFS, braiding, solvability validation
│   └── maze_env.py                     # MazeEnv reset, step, rewards, truncation
├── algorithms/
│   ├── __init__.py
│   ├── q_learning.py                   # QLearningAgent, Bellman updates, training loop
│   ├── bfs.py                          # Shortest-path BFS & route reconstruction
│   ├── random_policy.py                # Multi-episode uniform random baseline
│   ├── evaluation.py                   # Frozen greedy evaluation & method comparison
│   └── model_io.py                     # .npz save/load & SHA-256 compatibility checks
├── visualization/
│   ├── __init__.py
│   ├── maze_plots.py                   # Matplotlib grid/policy/heatmap + Plotly replay
│   └── analytics_plots.py              # Plotly learning curves & benchmark bars
├── models/                             # Saved .npz Q-table archives with metadata
├── reports/                            # E2E verification script, JSON & PNG artifacts
├── tests/                              # 19 automated Pytest unit, E2E & UI tests
└── docs/
    └── TECHNICAL_GUIDE.md              # Formal MDP equations & architectural guide
```


