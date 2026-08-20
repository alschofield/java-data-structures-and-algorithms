# Union-Find
## How It Works
A parent forest combines path compression with union by rank or size.
## Required API
`UnionFind`: constructor `(int elementCount)`; `find(int)`, `union(int,int)`, `connected(int,int)`, `setCount()`.
## Contract
Elements are `[0,n)` and begin singleton; invalid values fail cleanly; redundant unions do not alter ranks or count; representatives are compared for equality only, not a particular value.
## Complexity Targets
Find/union/connected amortized O(alpha(n)); construction O(n); O(n) space.
