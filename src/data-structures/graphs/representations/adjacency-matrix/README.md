# Adjacency Matrix
## How It Works
A contiguous, dynamically resized N by N grid stores weighted edge cells and makes edge membership a single indexed read.
## Required API
`AdjacencyMatrix<T>`: `create(boolean directed)`; `addNode(T value)` returns `Node<T>`; `nodeAt(int index)` and `nodeForValue(T value)` look up handles; `addEdge(Node<T>,Node<T>,long)`, `removeEdge(Node<T>,Node<T>)`, `hasEdge(Node<T>,Node<T>)`, `neighbors(Node<T>, BiConsumer<Node<T>,Long>)`, `nodeCount()`, and `edgeCount()`; exposes a dynamic index-based `GraphView` adapter.
## Contract
Create an empty directed or undirected graph, then add uniquely valued nodes with caller-supplied values. Each returned node handle is stable, owns an immutable graph-assigned dense index, and only handles owned by this graph are valid edge endpoints. New rows and columns contain no edges; every present cell stores its edge weight; undirected updates are symmetric with the same weight; duplicate adds and absent removals are documented no-ops; weighted-neighbor iteration scans the full row. Its `GraphView` adapter remains current as nodes and edges are added and maps handles to their indexes.
## Complexity Targets
`addNode` O(N^2); add/remove/test O(1); neighbor iteration O(N); full traversal O(N^2); O(N^2) space.
