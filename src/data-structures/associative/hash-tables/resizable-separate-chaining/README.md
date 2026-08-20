# Resizable Separate-Chaining Hash Table
## How It Works
Linked collision chains are rehashed into a doubled bucket array before load exceeds 0.75.
## Required API
`ResizableHashTable<K,V>`: constructor accepting `ToIntFunction<K>` and `BiPredicate<K,K>`; `put(K,V)`, `get(K)`, `remove(K)`, `containsKey(K)`, `size()`, `capacity()`, `isEmpty()`.
## Contract
Start with ten buckets; non-null keys and nullable values; preserve the first equal key on replacement; double and rehash before insertion exceeds 0.75; failed resize preserves state; never shrink automatically.
## Complexity Targets
Operations expected amortized O(1), O(n) worst; resize O(n) amortized; metadata O(1); O(capacity + entries) space.
