# Adjacency Matrix
## How It Works
A contiguous V by V grid makes edge membership a single indexed read.
## Required API
`AdjacencyMatrix`: constructor `(int vertexCount, boolean directed)`; `addEdge(int,int)`, `removeEdge(int,int)`, `hasEdge(int,int)`, `neighbors(int, IntConsumer)`, `vertexCount()`, `edgeCount()`.
## Contract
Vertices are `[0,V)`; fresh cells are clear; undirected updates are symmetric; duplicate adds and absent removals are documented no-ops; neighbor iteration scans the full row.
## Complexity Targets
Add/remove/test O(1); neighbor iteration O(V); full traversal O(V^2); O(V^2) space.
