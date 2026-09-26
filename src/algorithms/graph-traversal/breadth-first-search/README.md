# Breadth-First Search

## Implementation Status

Target scaffold. Production behavior is not claimed until the learner-owned implementation and its verification are complete.

## How It Works

A FIFO frontier visits each distance layer before the next.

## Required API

`BreadthFirstSearch.traverse(GraphView graph, int source)` returning index visit order; distance/parent variants are keyed by vertex index.

## Contract

The traversal reads a `GraphView` without mutating it and returns vertex indexes, not node handles. A null graph throws `NullPointerException`; a source outside `[0, graph.vertexCount())` throws `IndexOutOfBoundsException` before traversal. Mark vertices when enqueued, visit every reachable vertex exactly once, and ignore edge weights. Vertices present when traversal starts are supported; cycles, self-loops, and disconnected vertices do not change the contract. The order follows the view's neighbor iteration order, and distance/parent variants are keyed by index with distances measured in minimum hops.

## Complexity Targets

O(V+E) time and O(V) space for a `GraphView` whose weighted-neighbor iteration totals O(E).

## Verification

Verify dynamic views, source-index validation, levels and parent distances, ignored weights, cycles, self-loops, disconnected vertices, deterministic branch order, and graph non-mutation.
