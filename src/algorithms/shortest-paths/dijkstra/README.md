# Dijkstra

## Implementation Status

Target scaffold. Production behavior is not claimed until the learner-owned implementation and its verification are complete.

## How It Works

A min-priority queue settles the smallest tentative non-negative path cost first.

## Required API

`Dijkstra.shortestPaths(GraphView graph, int source)` returning distances and parents keyed by vertex index.

## Contract

The algorithm reads a `GraphView` without mutating it and keys all results by vertex index. A null graph throws `NullPointerException`; a source outside `[0, graph.vertexCount())` throws `IndexOutOfBoundsException` before traversal. Reject a negative edge weight with `IllegalArgumentException` before returning a result. Use decrease-key or skip stale priority-queue entries. Unreachable vertices have explicit infinity, while finite path addition must detect `long` overflow rather than wrap. Parent indexes reconstruct shortest paths. Vertices present when traversal starts, cycles, parallel edges, and self-loops are supported.

## Complexity Targets

O((V+E) log V) time and O(V) auxiliary space.

## Verification

Verify dynamic views, weighted index-keyed shortest paths, infinity, stale queue entries, negative-weight rejection, invalid source rejection, overflow-safe distance addition, and graph non-mutation.
