# Separate-Chaining Hash Table

## Implementation Status

Target scaffold. Production behavior is not claimed until the learner-owned implementation and its verification are complete.

## How It Works

A bucket array resolves collisions through linked entry chains. The table can use either a fixed-capacity or resizing set policy.

## Required API

`HashTable<K,V>`: constructors accepting a nonzero `initialCapacity`, `ToIntFunction<K>`, and `BiPredicate<K,K>` for the fixed-capacity and resizing policies; `put(K,V)`, `get(K)`, `remove(K)`, `containsKey(K)`, `size()`, `capacity()`, `isEmpty()`.

## Contract

Keys are non-null and values may be `null`; a null key throws `NullPointerException` before mutation. `put` inserts or replaces and returns the previous value; replacement preserves the first stored key reference and does not resize. Keys are equal only under the supplied `BiPredicate`, and bucket selection uses the supplied `ToIntFunction`; a negative hash result must be normalized without `Math.abs`, whose result overflows for `Integer.MIN_VALUE`. Collisions remain correct. The fixed-capacity policy never resizes. The resizing policy doubles capacity and rehashes all entries before a new insertion would make load exceed 0.75; if doubling cannot be represented as a positive `int`, fail before mutation. The table never shrinks automatically.

## Complexity Targets

Expected O(1) with short chains, O(n/capacity) as chains grow, O(n) worst; resizing `put` is amortized O(1), rehash is O(n), metadata is O(1); O(capacity + entries) space.

## Verification

Verify an explicit nonzero initial capacity, collisions, null values, replacement reference preservation, both resize policies, the 0.75 threshold, rehashing, and no automatic shrink.
