# Depth-First Search

## Implementation Status

Target scaffold. Production behavior is not claimed until the learner-owned implementation and its verification are complete.

## How It Works

A stack or recursion follows a branch fully before backtracking.

## Required API

`DepthFirstSearch.traverse(GraphView graph, int source)` returning index visit order.

## Contract

The traversal reads a `GraphView` without mutating it and returns vertex indexes, not node handles. A null graph throws `NullPointerException`; a source outside `[0, graph.vertexCount())` throws `IndexOutOfBoundsException` before traversal. Use visited state and visit every reachable vertex exactly once while ignoring edge weights. Vertices present when traversal starts are supported; cycles, self-loops, and disconnected vertices do not change the contract. The order follows the view's neighbor iteration order; an explicit-stack implementation must preserve that order if it is intended to match recursion.

## Complexity Targets

O(V+E) time and O(V) space for a `GraphView` whose weighted-neighbor iteration totals O(E).

## Verification

Verify dynamic views, source-index validation, branch order, ignored weights, cycles, self-loops, disconnected vertices, and graph non-mutation.
