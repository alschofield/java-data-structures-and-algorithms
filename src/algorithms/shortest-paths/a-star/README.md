# A-Star
## How It Works
A min-priority frontier orders vertices by `g + h` toward a specified goal.
## Required API
`AStar.findPath(WeightedGraph graph, int source, int goal, ToLongFunction<Integer> heuristic)` returning an optional vertex path.
## Contract
Require non-negative weights; admissible heuristics produce an optimal path; zero heuristic exactly degenerates to Dijkstra; resolve ties deterministically; report no path explicitly.
## Complexity Targets
Worst O((V+E) log V), O(V) auxiliary space.
