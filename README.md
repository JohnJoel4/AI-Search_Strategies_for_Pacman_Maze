# Pacman AI: Search Strategies for Maze Navigation

A Python project exploring how classical AI search algorithms guide Pacman through maze environments. It demonstrates the differences between uninformed search, cost-aware search, heuristic search, and greedy strategies.

## What this project explores

| Strategy | What it demonstrates |
|---|---|
| Depth-First Search (DFS) | Explores a branch deeply before backtracking. |
| Breadth-First Search (BFS) | Explores level by level and finds a shortest path when every action has equal cost. |
| Uniform-Cost Search (UCS) | Expands the frontier by accumulated path cost. |
| A* Search | Combines path cost with a heuristic estimate of the remaining cost. |
| Corners Problem | Tracks which of the maze's four corners have been visited. |
| Corners Heuristic | Uses A* with a heuristic to plan a route through the remaining corners. |
| Food Search Problem | Plans a route that collects all remaining food. |
| Closest-Dot Search | Uses a greedy, locally optimal strategy; the overall route may be suboptimal. |

The project is useful for comparing how algorithm choice, state representation, path costs, and heuristic quality affect search behavior.

## Run the project

The Pacman game and Python source files are inside the `1_search/` directory.

1. Clone this repository.
2. Open a terminal in the repository folder.
3. Enter the project directory:

```bash
cd 1_search
```

4. Check the available command-line options:

```bash
python pacman.py -h
```

Use Python 3. The project uses the standard library and its included game framework; no separate pip requirements file is provided.

## Try the algorithms

Run these commands from inside `1_search/`.

### Depth-First Search (DFS)

```bash
python pacman.py -l tinyMaze -p SearchAgent -a fn=dfs
python pacman.py -l mediumMaze -p SearchAgent -a fn=dfs
python pacman.py -l bigMaze -z 0.5 -p SearchAgent -a fn=dfs
```

### Breadth-First Search (BFS)

```bash
python pacman.py -l mediumMaze -p SearchAgent -a fn=bfs
python pacman.py -l bigMaze -p SearchAgent -a fn=bfs -z 0.5
```

### Uniform-Cost Search (UCS)

```bash
python pacman.py -l mediumMaze -p SearchAgent -a fn=ucs
python pacman.py -l mediumDottedMaze -p StayEastSearchAgent
python pacman.py -l mediumScaryMaze -p StayWestSearchAgent
```

### A* Search

```bash
python pacman.py -l bigMaze -z 0.5 -p SearchAgent -a fn=astar,heuristic=manhattanHeuristic
```

### Corners Problem and heuristic

```bash
python pacman.py -l tinyCorners -p SearchAgent -a fn=bfs,prob=CornersProblem
python pacman.py -l mediumCorners -p SearchAgent -a fn=bfs,prob=CornersProblem
python pacman.py -l mediumCorners -p AStarCornersAgent -z 0.5
```

### Food Search Problem

```bash
python pacman.py -l trickySearch -p AStarFoodSearchAgent
```

### Closest-Dot Search (greedy / suboptimal)

```bash
python pacman.py -l bigSearch -p ClosestDotSearchAgent -z 0.5
```

### Play Pacman manually

```bash
python pacman.py
```

## Project structure

```text
AI-Search_Strategies_for_Pacman_Maze/
├── README.md
└── 1_search/
    ├── pacman.py              # Game engine and command-line entry point
    ├── search.py              # Generic search algorithms
    ├── searchAgents.py        # Agents, search problems, and heuristics
    ├── util.py                # Data structures and shared utilities
    ├── layouts/               # Maze layouts
    ├── test_cases/            # Search and grading test cases
    └── ...
```

## Screenshots

The screenshots below show the Pacman environment and example search runs.

![Pacman gameplay](https://github.com/user-attachments/assets/947c8bca-eb82-43ab-887f-d62911dfacd1)

![Search example](https://github.com/user-attachments/assets/b22eecd2-63a1-4fc5-8748-7500740e6d4c)

![Additional search example](https://github.com/user-attachments/assets/8f9b6438-ac0b-43a1-a31c-ce3f63984e3b)

## Key takeaway

Different search strategies make different trade-offs. DFS can reach deep states without guaranteeing a shortest path; BFS is optimal for equal-cost actions; UCS accounts for path costs; A* uses heuristics to guide exploration; and greedy closest-dot search can be fast while producing a suboptimal overall route.

