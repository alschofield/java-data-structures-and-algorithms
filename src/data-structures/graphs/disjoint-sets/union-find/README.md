# Union-Find

## Implementation Status

Target scaffold. Production behavior is not claimed until the learner-owned implementation and its verification are complete.

## How It Works

A parent forest combines path compression with union by rank or size.

## Required API

`UnionFind`: constructor `(int elementCount)`; `find(int)`, `union(int,int)`, `connected(int,int)`, `setCount()`.

## Contract

`elementCount` must be nonnegative; a negative count throws `IllegalArgumentException`. Elements are `[0, n)` and begin singleton. `find`, `union`, and `connected` throw `IndexOutOfBoundsException` for an invalid element before mutation. Redundant unions do not alter ranks or set count; representatives are compared for equality only, not for a particular numeric value. `find` may mutate parent links through path compression.

## Complexity Targets

Find/union/connected amortized O(alpha(n)); construction O(n); O(n) space.

## Verification

Verify singleton initialization, invalid indexes, compression, rank or size union, redundant unions, and set-count changes only for merges.
