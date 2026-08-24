# A-Star
## How It Works
A min-priority frontier orders vertices by `g + h` toward a specified goal.
## Required API
`AStar.findPath(GraphView graph, int source, int goal, ToLongFunction<Integer> heuristic)` returning an optional index path.
## Contract
Read edge weights and neighbor indexes from `GraphView`; require non-negative weights and source and goal indexes inside the view; admissible heuristics produce an optimal path; zero heuristic exactly degenerates to Dijkstra; resolve ties deterministically; report no path explicitly.
## Complexity Targets
Worst O((V+E) log V), O(V) auxiliary space.
