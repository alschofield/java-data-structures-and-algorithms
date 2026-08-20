# Dijkstra
## How It Works
A min-priority queue settles the smallest tentative non-negative path cost first.
## Required API
`Dijkstra.shortestPaths(WeightedGraph graph, int source)` returning distances and parents.
## Contract
Reject negative weights and invalid source; use decrease-key or skip stale heap entries; unreachable vertices have explicit infinity; parents reconstruct actual shortest paths; handle cycles, parallel edges, and self-loops.
## Complexity Targets
O((V+E) log V) time and O(V) auxiliary space.
