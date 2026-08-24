# Separate-Chaining Hash Table
## How It Works
A bucket array resolves collisions through linked entry chains. The table can use either a fixed-capacity or resizing set policy.
## Required API
`HashTable<K,V>`: constructors accepting a nonzero `initialCapacity`, `ToIntFunction<K>`, and `BiPredicate<K,K>` for the fixed-capacity and resizing policies; `put(K,V)`, `get(K)`, `remove(K)`, `containsKey(K)`, `size()`, `capacity()`, `isEmpty()`.
## Contract
Keys are non-null and values may be null; `put` inserts or replaces and returns the previous value; equal replacement preserves the first key object; collisions remain correct. The fixed-capacity policy never resizes. The resizing policy doubles capacity and rehashes all entries before a new insertion would make load exceed 0.75; replacement does not resize, and the table never shrinks automatically.
## Complexity Targets
Expected O(1) with short chains, O(n/capacity) as chains grow, O(n) worst; resizing `put` is amortized O(1), rehash is O(n), metadata is O(1); O(capacity + entries) space.
