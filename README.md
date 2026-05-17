<div align="center">
<img src="assets/banner.svg" width="100%" alt="AI LAB 05"/>
</div>

---

<div align="center"><sub>— TABLE OF CONTENTS —</sub></div>

&nbsp;[Overview](#overview) &nbsp;·&nbsp; [What Was Built](#what-was-built) &nbsp;·&nbsp; [Setup](#setup) &nbsp;·&nbsp; [How to Run](#how-to-run)

---

## Overview

**Lab 05** implements two informed search algorithms — A\* and Greedy Best-First Search — applied to classic AI problems. Unlike the BFS/DFS in Lab 04, these algorithms use heuristic functions to guide the search toward the goal, dramatically reducing the number of nodes explored.

---

## What Was Built

**Task 1 — A\*: 8-Puzzle Solver**
Solves the 3×3 sliding tile puzzle using A\* with Manhattan distance as the heuristic. The state is a 3×3 nested list; `GOAL_POSITIONS` pre-computes target coordinates for each tile. A solvability check via inversion count rejects unsolvable states before search begins. The priority queue is a `heapq` ordered by `f(n) = g(n) + h(n)` where `g` is path cost and `h` is sum of Manhattan distances for all tiles. Returns the full sequence of moves from start to goal.

**Task 2 — Greedy Best-First Search: Romania Map**
Finds the route from Arad to Bucharest on the Romania road map using Greedy Best-First Search. The graph encodes cities as nodes with weighted edges. A `heapq` orders nodes by `f(n) = h(n)` only — the straight-line distance heuristic to Bucharest. The algorithm greedily expands whichever city appears closest to the goal, printing the path taken and total route cost.

---

## Setup

```bash
pip install jupyter
```

---

## How to Run

```bash
jupyter notebook i230062_A_LAB05.ipynb
```

All data (puzzle states, Romania graph, heuristic values) is hardcoded in the notebook.

---

<div align="center">

| | Name | Roll No. |
|--|------|----------|
| `>` | **Ruhan Kamran** | 23i-0062 |

**CS3105 — Artificial Intelligence · Spring 2026 · FAST NUCES Islamabad**

</div>

---

<div align="center"><sub>github.com/ruhank-dev</sub></div>
