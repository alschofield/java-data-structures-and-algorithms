# Breadth-First Search
## How It Works
A FIFO frontier visits each distance layer before the next.
## Required API
`BreadthFirstSearch.traverse(AdjacencyList graph, int source)` returning visit order; distance/parent variants follow the same shape.
## Contract
Mark on enqueue; visit each reachable vertex once; reject invalid source; support cycles, self-loops, and disconnected graphs without mutating the graph; distances are minimum hops.
## Complexity Targets
O(V+E) time and O(V) space with an adjacency list.
