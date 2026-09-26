# Graph View

## Implementation Status

Target scaffold. Production behavior is not claimed until the learner-owned implementation and its verification are complete.

## How It Works

An abstraction exposes a dynamically growing graph's indexed vertices and outgoing weighted neighbors without exposing its storage.

## Required API

`GraphView`: `vertexCount()` and `neighbors(int vertex, BiConsumer<Integer,Long> consumer)`; each callback receives `(neighborIndex, weight)`.

## Contract

Vertices are stable dense indexes in `[0, vertexCount())`. `neighbors` throws `IndexOutOfBoundsException` for an index outside that range before invoking its consumer. Each callback receives the destination index and the exact stored `long` weight once for each outgoing edge. Implementations must state their iteration order; algorithms relying on this view must not infer node handles or storage ownership. Adapters over adjacency-list, adjacency-matrix, and imported graph formats reflect nodes added after adapter creation without copying storage. A concrete graph may expose caller-facing node handles, but its adapter maps those handles to indexes rather than exposing them here.

## Complexity Targets

`vertexCount()` is O(1); neighbor iteration is proportional to the backing representation's outgoing-neighbor scan.

## Verification

Verify dynamic vertex count, pre-callback invalid-index rejection, weighted neighbor-index delivery, and live adapters.
