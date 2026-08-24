# Dijkstra
## How It Works
A min-priority queue settles the smallest tentative non-negative path cost first.
## Required API
`Dijkstra.shortestPaths(GraphView graph, int source)` returning distances and parents keyed by vertex index.
## Contract
Read edge weights and neighbor indexes from `GraphView`; reject negative weights and a source index outside the view; use decrease-key or skip stale heap entries; unreachable vertices have explicit infinity; parent indexes reconstruct actual shortest paths; handle vertices added before traversal, cycles, parallel edges, and self-loops.
## Complexity Targets
O((V+E) log V) time and O(V) auxiliary space.
