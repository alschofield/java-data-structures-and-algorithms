# A-Star

## Implementation Status

Target scaffold. Production behavior is not claimed until the learner-owned implementation and its verification are complete.

## How It Works

A min-priority frontier orders vertices by `g + h` toward a specified goal.

## Required API

`AStar.findPath(GraphView graph, int source, int goal, ToLongFunction<Integer> heuristic)` returning an optional index path.

## Contract

The algorithm reads a `GraphView` without mutating it and returns an optional sequence of vertex indexes. A null graph or heuristic throws `NullPointerException`; source and goal must be in `[0, graph.vertexCount())` or `IndexOutOfBoundsException` is thrown before traversal. Reject negative edge weights with `IllegalArgumentException`. With an admissible heuristic, the returned path is optimal; a zero heuristic is equivalent to Dijkstra over the same graph. Compute `g + h` and accumulated `g` without silent `long` overflow. Resolve equal-priority ties deterministically and return an empty optional when no path exists.

## Complexity Targets

Worst O((V+E) log V), O(V) auxiliary space.

## Verification

Verify dynamic views, weighted admissible index paths, zero-heuristic equivalence, no-path output, deterministic ties, invalid endpoints, negative-weight rejection, overflow-safe costs, and graph non-mutation.
