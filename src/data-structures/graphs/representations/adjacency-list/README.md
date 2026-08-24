# Adjacency List
## How It Works
Each dynamically added caller-valued node owns an outgoing weighted-edge list, making sparse graph storage proportional to nodes plus edges.
## Required API
`AdjacencyList<T>`: `create(boolean directed)`; `addNode(T value)` returns `Node<T>`; `nodeAt(int index)` and `nodeForValue(T value)` look up handles; `addEdge(Node<T>,Node<T>,long)`, `hasEdge(Node<T>,Node<T>)`, `neighbors(Node<T>, BiConsumer<Node<T>,Long>)`, `nodeCount()`, and `edgeCount()`; exposes a dynamic index-based `GraphView` adapter.
## Contract
Create an empty directed or undirected graph, then add uniquely valued nodes with caller-supplied values. Each returned node handle is stable, owns an immutable graph-assigned dense index, and only handles owned by this graph are valid edge endpoints. Every edge stores its supplied weight; undirected adds the same weighted edge in both directions; make duplicate policy explicit; deterministic weighted-neighbor iteration visits each out-edge once; self-loops are allowed. Its `GraphView` adapter remains current as nodes and edges are added and maps handles to their indexes.
## Complexity Targets
`addNode` amortized O(1); edge test/neighbor iteration O(deg(u)); full traversal O(V+E); O(V+E) space.
