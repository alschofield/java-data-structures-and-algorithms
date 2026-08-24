# Breadth-First Search
## How It Works
A FIFO frontier visits each distance layer before the next.
## Required API
`BreadthFirstSearch.traverse(GraphView graph, int source)` returning index visit order; distance/parent variants are keyed by vertex index.
## Contract
Mark on enqueue; visit each reachable vertex once; ignore edge weights; reject a source index outside the view; support vertices added before traversal, cycles, self-loops, and disconnected graphs without mutation; distances are minimum hops.
## Complexity Targets
O(V+E) time and O(V) space for a `GraphView` whose weighted-neighbor iteration totals O(E).
