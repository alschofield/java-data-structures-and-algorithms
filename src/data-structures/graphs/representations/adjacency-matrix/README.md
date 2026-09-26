# Adjacency Matrix

## Implementation Status

Target scaffold. Production behavior is not claimed until the learner-owned implementation and its verification are complete.

## How It Works

A contiguous, dynamically resized N by N grid stores weighted edge cells and makes edge membership a single indexed read.

## Required API

`AdjacencyMatrix<T>`: `create(boolean directed)`; `addNode(T value)` returns `Node<T>`; `nodeAt(int index)` and `nodeForValue(T value)` look up handles; `addEdge(Node<T>,Node<T>,long)`, `removeEdge(Node<T>,Node<T>)`, `hasEdge(Node<T>,Node<T>)`, `neighbors(Node<T>, BiConsumer<Node<T>,Long>)`, `nodeCount()`, and `edgeCount()`; exposes a dynamic index-based `GraphView` adapter.

## Contract

`create` returns an empty directed or undirected graph. `addNode` adds a uniquely valued caller-supplied value and returns a stable handle with an immutable, graph-assigned dense index. `nodeAt` throws `IndexOutOfBoundsException` outside `[0, nodeCount())`; lookup of an absent value is explicitly represented by its return contract, not a fabricated handle. Only handles owned by this graph are valid edge endpoints; foreign handles throw `IllegalArgumentException` before mutation. New rows and columns contain no edges; each present cell stores its exact `long` weight. Undirected updates are symmetric with the same weight. Duplicate adds and absent removals are no-ops. `neighbors` scans the full row and reports its present weighted edges in increasing destination-index order. Its `GraphView` adapter is live and maps handles to indexes.

## Complexity Targets

`addNode` O(N^2); add/remove/test O(1); neighbor iteration O(N); full traversal O(N^2); O(N^2) space.

## Verification

Verify empty directed and undirected creation, stable dense indexes, symmetric weights, foreign-handle rejection without mutation, no-op edge changes, row scanning, and a live `GraphView` adapter.
