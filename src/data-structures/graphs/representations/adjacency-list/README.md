# Adjacency List
## How It Works
Each vertex owns an outgoing-edge list, making sparse graph storage proportional to vertices plus edges.
## Required API
`AdjacencyList`: constructor `(int vertexCount, boolean directed)`; `addEdge(int,int)`, `hasEdge(int,int)`, `neighbors(int, IntConsumer)`, `vertexCount()`, `edgeCount()`.
## Contract
Vertices are `[0,V)`; reject invalid vertices; undirected adds both directions; make duplicate policy explicit; deterministic neighbor iteration visits each out-edge once; self-loops are allowed.
## Complexity Targets
Add amortized O(1); edge test/neighbor iteration O(deg(u)); full traversal O(V+E); O(V+E) space.
