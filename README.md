## Sokoban Solver

In this project, we build an AI algorithm to solve **Sokoban**, a classic puzzle game from the 1980s.

### Game Rules

* The board consists of walls and floors.
* Some floor squares have **boxes**, others are marked as **storage locations**.
* The player can move up/down/left/right onto empty squares.
* The player may **push** (not pull) a box into an empty square.
* The puzzle is solved when **all boxes are placed on storage locations**.

### Why Sokoban is Hard

* **NP-hard and PSPACE-complete**: requires exponential time in the worst case.
* High **branching factor** and **deep search trees** make it computationally challenging.
* Humans rely on heuristics and pattern recognition to prune bad moves.

### AI & Solving Approaches

* Sokoban solvers typically use **single-agent search algorithms**, e.g. **IDA\***.
* Domain-specific heuristics significantly improve performance.
* State-of-the-art solvers (e.g. *Festival*, *Rolling Stone*) combine search with optimizations to solve benchmark levels.
* Even the best solvers struggle with very complex puzzles.

### Learning Goals

* Apply **AI search algorithms** to a real-world NP-hard problem.
* Explore **heuristics and pruning techniques** to improve solver efficiency.
* Understand the computational limits of automated planning.

### Demo (provided by the University of Melbourne)
- https://www.cs.virginia.edu/~rmw7my/sokoban/Sokoban.html
