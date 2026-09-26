# Adjacency List

## Implementation Status

Target scaffold. Production behavior is not claimed until the learner-owned implementation and its verification are complete.

## How It Works

Each dynamically added caller-valued node owns an outgoing weighted-edge list, making sparse graph storage proportional to nodes plus edges.

## Required API

`AdjacencyList<T>`: `create(boolean directed)`; `addNode(T value)` returns `Node<T>`; `nodeAt(int index)` and `nodeForValue(T value)` look up handles; `addEdge(Node<T>,Node<T>,long)`, `hasEdge(Node<T>,Node<T>)`, `neighbors(Node<T>, BiConsumer<Node<T>,Long>)`, `nodeCount()`, and `edgeCount()`; exposes a dynamic index-based `GraphView` adapter.

## Contract

`create` returns an empty directed or undirected graph. `addNode` adds a uniquely valued caller-supplied value and returns a stable handle with an immutable, graph-assigned dense index. `nodeAt` throws `IndexOutOfBoundsException` outside `[0, nodeCount())`; lookup of an absent value is explicitly represented by its return contract, not a fabricated handle. Only handles owned by this graph are valid edge endpoints; foreign handles throw `IllegalArgumentException` before mutation. Every edge stores its supplied `long` weight; an undirected edge is stored in both directions with that same weight. Self-loops are allowed. Duplicate-edge behavior must be deterministic and documented by the implementation. `neighbors` delivers each outgoing edge once in deterministic order. Its `GraphView` adapter is live and maps handles to indexes.

## Complexity Targets

`addNode` amortized O(1); edge test/neighbor iteration O(deg(u)); full traversal O(V+E); O(V+E) space.

## Verification

Verify empty directed and undirected creation, unique dynamic values and stable indexes, foreign-handle rejection without mutation, weighted edges, deterministic neighbors, and a live `GraphView` adapter.
