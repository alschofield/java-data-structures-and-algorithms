# Separate-Chaining Hash Table
## How It Works
A fixed ten-bucket array resolves collisions through linked entry chains.
## Required API
`HashTable<K,V>`: constructor accepting `ToIntFunction<K>` and `BiPredicate<K,K>`; `put(K,V)`, `get(K)`, `remove(K)`, `containsKey(K)`, `size()`, `isEmpty()`.
## Contract
Keys are non-null and values may be null; put inserts or replaces and returns the previous value; equal replacement preserves the first key object; collisions remain correct; fixed capacity never rehashes.
## Complexity Targets
Expected O(1) with short chains, O(n/buckets) as chains grow, O(n) worst; size/isEmpty O(1); O(entries + 10) space.
